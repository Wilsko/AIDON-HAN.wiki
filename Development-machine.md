Example ssh configuration (Linux)
file: ~/.ssh/config

```
Host han
    HostName mmk5.dyndns.org
    User ville
    Port 58218
    LocalForward 5080 localhost:80
    LocalForward 5002 localhost:5002
    GatewayPorts yes

```