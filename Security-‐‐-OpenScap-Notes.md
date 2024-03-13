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
    | aide           | (++++)      |
    | dnf-automatic  | (++++)      |
    | chrony         | (++)        |
    | rsyslog-gnutls | (++)        |    
    | sudo           | (++)        |
    | dhcp-server    | (--)        |
    | rsh            | (--)        |
    | rsh-server     | (--)        |
    | sendmail       | (--)        |
    | talk           | (--)        |
    | talk-server    | (--)        |
    | telnet         | (--)        |
    | telnet-server  | (--)        |
    | tftp           | (--)        |
    | tftp-server    | (--)        |
    | xinetd         | (--)        |
    | ypbind         | (--)        |
    | ypserv         | (--)        |
    |
    | openscap            | !!! |
    | openscap-scanner    | !!! |
    | scap-security-guide | !!! |
    | python3-dasbus      | --- |
    | setroubleshoot-plugins | --- |
    | setroubleshoot-server  | --- |