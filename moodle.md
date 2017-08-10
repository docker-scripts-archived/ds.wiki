### Installing Moodle (https://github.com/docker-scripts/moodle)

    ds pull moodle
    ds init moodle @moodle1

    source ds cd @moodle1   # (or: cd /var/ds/moodle1/)
    vim settings.sh
    ds build
    ds create
    ds config


### Add to wsproxy (https://github.com/docker-scripts/wsproxy)

    ds wsproxy add
    ds wsproxy ssl-cert --test
    ds wsproxy ssl-cert
