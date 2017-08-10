### Installing SchoolTool (https://github.com/docker-scripts/schooltool)

    ds pull schooltool
    ds init schooltool @school1

    source ds cd @school1
    vim settings.sh
    ds build
    ds create
    ds config

### Add to wsproxy (https://github.com/docker-scripts/wsproxy)

    ds wsproxy add
    ds wsproxy ssl-cert --test
    ds wsproxy ssl-cert

### Other commands

    ds backup
    ds restore
