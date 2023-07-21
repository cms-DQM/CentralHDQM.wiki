# Deploying the application

An OpenStack virtual machine (`vocms0231.cern.ch`) is used to deploy HQDM. Both the [Production](#production) and [Test](#test) instances are deployed in the same machine. 

An nginx instance takes care of load balancing and exposing the production and test apps to ports `80` and `81`, correspondingly. 

The complete architecture of the deployment can be seen in [Architecture Overview](./Architecture-Overview).

## Prerequisites

Setup nginx inside `vocms0231`:
1. Copy `backend/nginx/nginx.conf` to `/etc/nginx/`.
2. Copy all files under `backend/nginx/conf.d/` to /etc/nginx/conf.d/`.

## Production

0. `sudo su cmsdqm && cd /data`
1. Update the app using `update.sh`.
2. `sudo systemctl restart hdqm2.service`

### PaaS proxy

TODO

### `vocms0231`

Serves the application on port 80 via nginx.

## Test

Serves the application on port 81.

TODO 