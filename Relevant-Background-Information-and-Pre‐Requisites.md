# Architecture overview

This is a `python3` (TODO: is it?) project that fetches information from the following sources:

- A DQM EOS directory (`/eos/cms/store/group/comm_dqm/DQMGUI_data`),
- OMS API
- Run Registry API

It then creates plots to show the historic evolution of specific Monitoring Elements (TODO: verify). 

Finally, it uses `Flask` to display the results.

It's also using a database offered by the [DBoD](https://dbod.web.cern.ch/) service for permanent storage.

User authentication is handled via an SSO proxy which is deployed on [OpenShift](https://paas.cern.ch).

A rough overview of the architecture can be seen below:

```mermaid
flowchart TD
    user[User]
 
    subgraph PaaS
        proxyprod[SSO proxy]
        proxytest[SSO proxy]
    end 
    subgraph vocms0231
        hdqmtest["HDQM test"]
        hdqmprod["HDQM production"]
    end


    user-->|https://cms-hdqm.web.cern.ch|proxyprod
    proxyprod-->hdqmprod

    user-->|https://cms-hdqm-test.web.cern.ch|proxytest
    proxytest-->hdqmtest

    hdqmprod-->dbod[DBoD]
    hdqmtest-->dbod

    hdqmprod-->rr[Run Registry]
    hdqmtest-->rr
    hdqmprod-->oms[OMS API]
    hdqmtest-->oms
    hdqmprod-->eos["EOS"]
    hdqmtest-->eos    
```