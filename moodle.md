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

### Other commands

    backup [-d | --data]
        Backup the Moodle database and config file.
        With option -d, the data directory is included in the backup as well.

    restore <backup-file.tgz>
        Restore Moodle from the given backup file.

    upgrade
        Upgrade to the latest version of Moodle.

