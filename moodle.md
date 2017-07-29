### Installing Moodle

    ds pull moodle
    ds init moodle @moodle1

    source ds cd @moodle1   # (or: cd /var/ds/moodle1/)
    vim settings.sh
    ds build
    ds create
    ds config

    ds @wsproxy domains-add moodle1-example-org moodle1.example.org
    ds @wsproxy get-ssl-cert user@example.org moodle1.example.org --test
    ds @wsproxy get-ssl-cert user@example.org moodle1.example.org
