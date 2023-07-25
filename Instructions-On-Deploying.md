# Overview

# Deploying the application

An OpenStack virtual machine (`vocms0231.cern.ch`) is used to deploy HQDM. Both the [Production](#production) and [Test](#test) instances are deployed in the same machine. 

An nginx instance takes care of load balancing and exposing the production and test apps to ports `80` and `81`, correspondingly. Two routes are configured:

1. `/`: Serves the static site files in the `frontend` directory.
2. `/api`: Forwards requests to the `gunicorn` server which serves the `Flask` app (`api.py`).


The complete architecture of the deployment can be seen in [Architecture Overview](./Architecture-Overview).

## Prerequisites

### nginx

Setup nginx inside `vocms0231`:
1. Copy `backend/nginx/nginx.conf` to `/etc/nginx/`.
1. Copy all files under `backend/nginx/conf.d/` to `/etc/nginx/conf.d/`.

## Production

1. `sudo su cmsdqm`
1. `cd /data/hdqm2`
1. Download the `update.sh` script and the `.env_sample` files from the repository.
1. `cp .env_sample .env`. Edit the `.env` file to contain the secrets needed.
1. Update the app using `update.sh`.
1. Copy the `.service` files in `/etc/systemd/system/`
1. `sudo systemctl daemon-reload`
1. `sudo systemctl restart hdqm2.service`

### PaaS proxy

1. Go to [Topology](https://paas.cern.ch/topology/ns/cms-hdqm?view=graph).
2. Right click --> Add to Project --> Helm Charts
3. Select the `Cern Auth Proxy` and `Install Helm Chart`.
4. Leave `Upstream configuration` as is.
5. Edit `Routing Configuration` --> `Public Application Hostname` and enter the URL to serve the app to (e.g. `cms-hdqm.web.cern.ch`).
6. Under `Authentication options` --> `Extra Arguments` enter: `--upstream=http://vocms0231:80`

### `vocms0231`

Serves the application on port 80 via nginx.

## Test

Serves the application on port 81.

TODO 