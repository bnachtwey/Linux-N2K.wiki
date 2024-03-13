#
## Partitioning
different level do need separate partitions?

    | ANSII-BP-028 Level | `/home` | `/srv` | `/tmp` | `/var` | `/var/log` | `/var/log/audit` | `/var/tmp` | `/opt` |
    | :----------------: | :-----: | :----: | :----: | :----: | :--------: | :--------------: | :--------: | :----: |
    |      minimal       |   [x]   |   [x]  |   [x]  |   [x]  |     [x]    |        [x]       |     [x]    |   [x]  |
    |    intermediary    |
    |       high         |
    |     enhanced       |

but missing:
- dedicated `/usr` (ro) and ´/usr/local`


## additional / removed packagaes

    ^  package name  ^ enhanced ^ high ^ intermediary ^ minimal ^
    | :------------: | :------: | :--: | :----------: | :-----: |
    | dnf-automatic  | +        |
    | rsyslog-gnutls | +        |    
    | sudo           | +        |
    | aide           | +        |
    | chrony         | +        |
    | talk-server    | -        |
    | rsh            | -        |
    | telnet         | -        |
    | sendmail       | -        |
    | dhcp-server    | -        |
    | xinetd         | -        |
    | tftp-server    | -        |
    | talk           | -        |
    | rsh-server     | -        |
    | ypbind         | -        |
    | ypserv         | -        |
    | tftp           | -        |
    | telnet-server  | -        |