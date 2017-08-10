### Installing Web Server Proxy

    ds pull wsproxy
    ds init wsproxy @wsproxy
    source ds cd @wsproxy   # (or: cd /var/ds/wsproxy/)
    vim settings.sh
    ds build
    ds create
    ds config

https://github.com/docker-scripts/wsproxy