starting with some notes on podman :-)

# Coping with Error messages
### "WARN[0000] The cgroupv2 manager is set to systemd but there is no systemd user session available"
assume the podman use has `UID=2002`, do as suggested:<br> _Alternatively, you can enable lingering with:_ `loginctl enable-linger 2002` _(possibly as root)_

### Error: short-name "linuxserver/wireguard:latest" did not resolve to an alias and no unqualified-search registries are defined in "/etc/containers/registries.conf"
- There's no shortname for linuxserver available :-(
- just add it, put 
  ```
  [aliases]
  # LinuxServer
  "linuxserver/wireguard" = "lscr.io/linuxserver/wireguard"
  ```
  to (e.g.) `/etc/containers/registries.conf.d/linuxserver.conf` and try again