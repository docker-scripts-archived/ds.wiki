### Installing SchoolTool

    ds pull schooltool
    ds init schooltool @school1

    source ds cd @school1
    vim settings.sh
    ds build
    ds create
    ds config

    source ds cd @wsproxy
    ds domains-add school1-example-org school1.example.org
    ds get-ssl-cert user@example.org school1.example.org --test
    ds get-ssl-cert user@example.org school1.example.org
