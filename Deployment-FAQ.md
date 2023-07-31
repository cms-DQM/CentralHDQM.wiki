# Deployment FAQ and Quick reference



## `vocms0231`

- Where is the code stored?
    - Production: `/data/hdmq`
    - Test: `/data/hdqm-test`
- `sudo` is only available with your personal account, not the `cmsdqm` one. This means services can only be installed/restarted with your own user.
- The `/data/hdqm` and `/data/hdqm-test` directories should be owned by the `cmsdqm` user.

## Services

- How do I list services?
    - `systemctl list-units --type=service`
- How do I restart a service?
    - `sudo systemctl restart <service name>`
- How do I "install" a service?
    1. Copy the `<service name>.service` file in `/etc/systemd/system`.
    2. `sudo systemctl enable <service name>`
    3. `sudo systemctl start <service name>`
- How do I see logs for a service?
    - `sudo journalctl -u <service name>`. Add `-f` to follow the logs.

## Python

- A virtual environment is created for each deployment, in the `venv` directory inside the root of the project.

## nginx

- If nginx complains that it can't bind to port:
    - Make sure to request the ports to be opened in puppet:  
https://gitlab.cern.ch/ai/it-puppet-hostgroup-vocms/merge_requests/72. 
    - And open the ports using SELinux: `sudo semanage port -m -t http_port_t -p tcp 8081`  
    - Also important:  
        `sudo firewall-cmd --zone=public --add-port=81/tcp --permanent`  
        `sudo firewall-cmd --reload`   
- If you get `403 forbidden` when loading the web page:
    - Make sure to make root directory accessible in SELinux:  
        `chcon -Rt httpd_sys_content_t /data/hdqm-test/CentralHDQM/frontend/`  
        `sudo chcon -Rt httpd_sys_content_t /data/hdqm/`
- Which configs are you using for nginx?
    - A main config (`/etc/nginx/nginx.conf`) and one for each instance (Prod: `/etc/nginx/conf.d/hdqm.conf`, Test: `/etc/nginx/conf.d/hdqm-test.conf`)
