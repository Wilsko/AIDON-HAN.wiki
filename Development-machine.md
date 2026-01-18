Example ssh configuration (Linux)
file: ~/.ssh/config

```
Host han
    HostName mmk5.dyndns.org
    User ville
    Port 58218
    LocalForward 5080 localhost:80
    GatewayPorts yes

```