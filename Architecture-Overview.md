A rough overview of the architecture can be seen below:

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