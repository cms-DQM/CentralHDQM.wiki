# Frontend

The frontend is composed of a minimal static site (`index.html`) which includes all the JavaScript files which take care of all the dynamic functionality via API calls to the backend.

Currently, it's served via `nginx` on production. During development, it can be served with `frontend/server.py`

# Backend 

The backend consists of:
- The `Flask` API server (`backend/api.py`)
- Scripts for background tasks:
    - `dqm_extractor.py` which calls the following scripts:
        - `oms_extractor.py`
        - `rr_extractory.py`

The scripts are managed by services. More info can be found [here](#services).

## Scripts

### `dqm_extractor.py`
- Read Configs, get Monitoring elements, setup config metrics
- Add new configs or update old config. We are not removing old configs (but they are not updated with new run information). Even if we update the metric or reference in config used for calculation, we do not change the existed Trends in DB.
- Finds all the GUI ROOT files on EOS. Filtering ROOT files based on version number. Ignore file if it is already in DB.
- Extracts MEs from files and updates Trends
- If run is not known: updates Run, OMS and RR data.

### `oms_extractor.py`

Fetches OMS run attributes. Requires the following env variables:

- `CLIENT_ID`
- `CLIENT_SECRET`

to access OMS.

Those can be acquired by registering the application to the [Application Portal](https://application-portal.web.cern.ch/), but the client has to be authorized to access OMS. 

You can find the existing registration in the Application Portal under the identifier `hdqm-api-client` (you should have been granted access through the [`cms-dqm-coreteam`](https://groups-portal.web.cern.ch/group/08d779a9-d479-c5a1-a295-1dde3fae15ec/details) DQM e-group).

If you need to re-create a registration, follow [this](https://gitlab.cern.ch/cmsoms/oms-api-client/-/wikis/uploads/01fe5b10560e76849ce636cf53e59e20/OMS_CERN_OpenID_API__2022_.pdf) procedure to whitelist the client to the OMS API. 

### `rr_extractor.py`

Fetches run information from Run Registry (class and whether the run is significant or not).
Requires the following env variables:

- `CLIENT_ID`
- `CLIENT_SECRET`

to access Run Registry. Reuses the client id and secret used for accessing OMS.

## Services

### `hdqm.service`

Takes care of starting the API server. It's running the `run.sh` script with the `api` argument.

### `hdqm-extract.service`

Starts the `dqm_extractor.py` script. It is triggered by `hdqm-extract.timer`.

### `hdqm-extract.timer`

Takes care of triggering the `hdqm-extract` service every night, in order to get updated data.

# Complete picture

## Software-oriented view

```mermaid
flowchart TD
    rr[Run Registry]
    oms[OMS API]

    subgraph HDQM
        subgraph Frontend
            feserver["HTML/JS\nserved by nginx"]
        end
        subgraph Backend
            apiserver["API (gunicorn+Flask)\n\n/api/..."]
        end

        subgraph dqmextractor["dqm_extractor.py"]
            rr_extractor
            oms_extractor
        end    
        feserver<-->apiserver
    end
    EOS-->dqmextractor
    apiserver<-->db[Database]
    dqmextractor-->db
    rr-->rr_extractor
    oms-->oms_extractor
```

## Deployment-oriented view

```mermaid
flowchart TD
    user[User]
 
    subgraph PaaS
        proxyprod[SSO proxy]
        proxytest[SSO proxy]
    end 
    subgraph vocms0231
        nginx
        hdqmtest["HDQM test API"]
        hdqmprod["HDQM production API"]
    end


    user-->|https://cms-hdqm.web.cern.ch|proxyprod
    proxyprod-->|port 80|nginx

    user-->|https://cms-hdqm-test.web.cern.ch|proxytest
    proxytest-->|port 81|nginx
    
    nginx-->|port 5000|hdqmprod
    nginx-->|port 5001|hdqmtest 
   
    hdqmprod-->dbod[DBoD]
    hdqmtest-->dbod

    hdqmprod-->rr[Run Registry]
    hdqmtest-->rr
    hdqmprod-->oms[OMS API]
    hdqmtest-->oms
    hdqmprod-->eos["EOS"]
    hdqmtest-->eos

    %% Not sure if DQMGUI is even used    
    %% hdqmprod-->dqmgui["DQM GUI"]
    %% hdqmtest-->dqmgui  
```