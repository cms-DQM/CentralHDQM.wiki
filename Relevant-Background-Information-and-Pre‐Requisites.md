This is a `python3` project that fetches information from the following sources:

- A DQM EOS directory (`/eos/cms/store/group/comm_dqm/DQMGUI_data`) to get root files to extract data from.
- ~~("old") [DQM GUI](https://cmsweb.cern.ch/dqm/online/) (TODO: What kind of data is fetched from there? Possibly never accessed)~~
- [OMS API](https://cmsoms.cern.ch) (For Run information) 
- [Run Registry API](https://cmsrunregistry.web.cern.ch) (For Run Information)

It then creates plots to show the historic evolution of specific Monitoring Elements (TODO: verify). 

Finally, it uses `Flask` to serve an API.

The results can be fetched from the static index page, which fetches data via the API.

It's also using a database offered by the [DBoD](https://dbod.web.cern.ch/) service for permanent storage.

User authentication is handled via an SSO proxy which is deployed on [OpenShift](https://paas.cern.ch).

Access to CVMFS is required to setup CMSSW so that [`PyROOT`](https://root.cern/manual/python/) is available.