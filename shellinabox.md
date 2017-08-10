### Installing ShellInABox (https://github.com/docker-scripts/shellinabox)

    ds pull shellinabox
    ds init shellinabox @shell1

    source ds cd @shell1
    vim settings.sh
    ds build
    ds create
    ds config

### Add to wsproxy (https://github.com/docker-scripts/wsproxy)

    ds wsproxy add
    ds wsproxy ssl-cert --test
    ds wsproxy ssl-cert
