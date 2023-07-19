This is a `python3` (TODO: is it?) project to fetch and display information from the following sources:

- ("old") DQM GUI
- OMS API
- Run Registry API

It's also using a database offered by the [DBoD](dbod.web.cern.ch/) service for permanent storage.

```mermaid
flowchart TD
    user[User]
 
    subgraph PaaS
        proxyprod[SSO proxy]
        proxytest[SSO proxy]
    end 
    subgraph vocms0231
        subgraph "HDQM production"
            hdqmprod["server@80"]
        end
        
        subgraph "HDQM test"
            hdqmtest["server@81"]
        end
    end


    user-->|https://cms-hdqm.web.cern.ch|proxyprod
    proxyprod-->hdqmprod

    user-->|https://cms-hdqm-test.web.cern.ch|proxytest
    proxytest-->hdqmtest
```