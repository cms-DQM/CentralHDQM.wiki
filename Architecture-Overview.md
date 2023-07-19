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
    hdqmprod-->dqmgui["DQM GUI"]
    hdqmtest-->dqmgui  
```