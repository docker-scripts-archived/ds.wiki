https://github.com/docker-scripts/bind9

### Installation

    ds pull bind9
    ds init bind9 @bind9
    cd /var/ds/bind9/
    vim settings.sh
    ds make

### Usage

    zone (add | rm | en | dis) <domain>
        Manage domain zones.
