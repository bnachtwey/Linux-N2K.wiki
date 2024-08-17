# Force apt using IPv4 only
Sometimes  `apt` fails due to IPv6 issues, then warnings like this are issued:
```
echo 'Acquire::ForceIPv4 "true";' | sudo tee /etc/apt/apt.conf.d/99force-ipv4
```
Workaround: Force apt to use _IPv4_ only:
```
echo 'Acquire::ForceIPv4 "true";' | sudo tee /etc/apt/apt.conf.d/99force-ipv4
```

***

# Unattended Debian upgrades
Installing upgrades should be part of the daily housekeeping of a Linux system.

Although, the `-y` option implies every confirmation is answered _yes_, there are still some questions to be answered.

(Nam Nguyen @ stackoverflow](https://stackoverflow.com/questions/24926985/force-no-prompt-in-apt-get-upgrade-or-apt-get-dist-upgrade) found a solution I'd like to share:
1. there some additional options `apt-get` can use
2. at least one environmental setting also controls it

in detail:
1. use `-o Dpkg::Options::='--force-confdef'` and `-o Dpkg::Options::='--force-confold'` to keep definitly the old configurations and conf files
2. setting `DEBIAN_FRONTEND='noninteractive'` before calling `apt-get` to suppress any frontend activity

so doing really silent upgrades look like:
 
    DEBIAN_FRONTEND='noninteractive' apt-get -y -o Dpkg::Options::='--force-confdef' -o Dpkg::Options::='--force-confold' upgrade`

or 

    DEBIAN_FRONTEND='noninteractive' apt-get -y -o Dpkg::Options::='--force-confdef' -o Dpkg::Options::='--force-confold' dist-upgrade`
      
## extending bash with simple upgrade commands
unfortunately using an `alias` does not work. BUT defining functions inside the `.bashrc` does :-)

    sudo tee -a /root/.bashrc > /dev/null <<EOT
    # adding silent / unattened upgrade functions
    silent_upgrade()
    {
      apt-get update
      DEBIAN_FRONTEND='noninteractive' apt-get -y -o Dpkg::Options::='--force-confdef' -o Dpkg::Options::='--force-confold' upgrade
    }
    silent_distupgrade()
    {
      apt-get update
      DEBIAN_FRONTEND='noninteractive' apt-get -y -o Dpkg::Options::='--force-confdef' -o Dpkg::Options::='--force-confold' dist-upgrade
    }
    EOT

***

# do dist-upgrades to new versions
Debian does not provide a whole script like `do-release-upgrade` on ubuntu. Upgrading means therefore some manual steps

1. install all updates and upgrades of the current version and cleanup the deprectated and the cache

    sudo su    
    apt-get update

* for _Debian 12 (bookwork) => Debian 13 (trixie)_

    `sed -i 's/bookworm/trixie/' /etc/apt/sources.list`
