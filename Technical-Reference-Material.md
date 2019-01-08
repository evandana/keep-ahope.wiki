## Overview

- Run locally, pointing to GCP Cloud data
- Deploy and access a number of different deployed versions using GCP Cloud

## Material UI (v0.20.0)

*Do NOT use Material UI Next*

- Icons: http://www.material-ui.com/#/components/font-icon
- Components: http://www.material-ui.com/#/components/drawer


## Reference Repo

https://github.com/evandana/pmc-auction

- Fully functional 
- Contains most advanced features we may want to use here


## React/Redux References

- React/Redux/ES6 Interactive Primer: https://slides.com/evandana/tech-playground-1/


## Running Behind a Corporate Proxy

- Test with: `echo $http_proxy`
- Unset proxies using a method below
- Reset proxies by reloading .bashrc `source ~/.bashrc`, assuming default proxies are set there

### bash

```bash
# Method 1: Manual Reset
unset ALL_PROXY
unset FTP_PROXY
unset RSYNC_PROXY
unset HTTP_PROXY
unset HTTPS_PROXY
unset http_proxy
unset https_proxy
unset ftp_proxy
unset rsync_proxy
unset NO_PROXY
npm config delete https-proxy
npm config delete http-proxy
npm config delete proxy

# Method 2: Function Reset
function setproxy() {
    export {http,https,ftp}_proxy="http://proxy-server:port"
    export {HTTP,HTTPS,FTP}_PROXY="http://proxy-server:port"
}
function unsetproxy() {
    unset {http,https,ftp}_proxy
    unset {HTTP,HTTPS,FTP}_PROXY
}
```