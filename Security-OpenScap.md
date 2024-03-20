# OpenSCAP 
## Run through the [example Guide](https://www.open-scap.org/getting-started/)
### Assumptions / Setup
- Plain RockyLinux 9.3
    ```
    cat /etc/os-release 
    NAME="Rocky Linux"
    VERSION="9.3 (Blue Onyx)"
    ID="rocky"
    ID_LIKE="rhel centos fedora"
    VERSION_ID="9.3"
    PLATFORM_ID="platform:el9"
    PRETTY_NAME="Rocky Linux 9.3 (Blue Onyx)"
    ANSI_COLOR="0;32"
    LOGO="fedora-logo-icon"
    CPE_NAME="cpe:/o:rocky:rocky:9::baseos"
    HOME_URL="https://rockylinux.org/"
    BUG_REPORT_URL="https://bugs.rockylinux.org/"
    SUPPORT_END="2032-05-31"
    ROCKY_SUPPORT_PRODUCT="Rocky-Linux-9"
    ROCKY_SUPPORT_PRODUCT_VERSION="9.3"
    REDHAT_SUPPORT_PRODUCT="Rocky Linux"
    REDHAT_SUPPORT_PRODUCT_VERSION="9.3"
    ```
- local user `ost`, who's added to the _wheel_ group
    ```
    sudo useradd -c "Testuser 4 OpenScap" -U -m -G wheel -s /bin/bash ost 
    echo "ost:<PASSWORD>" | sudo /sbin/chpasswd
    ```
- standard _single filesystem_ approach:
   ```
   $ df -h
   Filesystem           Size  Used Avail Use% Mounted on
   devtmpfs             4.0M     0  4.0M   0% /dev
   tmpfs                888M     0  888M   0% /dev/shm
   tmpfs                356M  5.5M  350M   2% /run
   /dev/mapper/rl-root   17G  4.6G   13G  27% /
   /dev/sda1            960M  512M  449M  54% /boot
   tmpfs                178M   52K  178M   1% /run/user/42
   tmpfs                178M   36K  178M   1% /run/user/1000
   ```

### Walkthrough
1. Install openscap <br>
   `dnf install scap-workbench`<br>
   .. adds [43 further packages](https://github.com/bnachtwey/Linux-N2K/blob/main/Security/OpenSCAP/add-packages.txt) :-)<br>
   .. and offers some tools, e.g.:
   - `/usr/bin/oscap`
   - `/usr/bin/oscap-chroot`
   - `/usr/bin/oscap-podman`
   - `/usr/bin/oscap-ssh`
   - `/usr/bin/oscap-vm`
   - `/usr/bin/scap-as-rpm`
   - **`/usr/bin/scap-workbench` => GUI for scanning!**

2. 