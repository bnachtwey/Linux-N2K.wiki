# OpenSCAP 
## Run through the example guide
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
- local user `ost`, who's added to the "wheel" group
    ```
    sudo useradd -c "Testuser 4 OpenScap" -U -m -G wheel -s /bin/bash ost 
    echo "ost:<PASSWORD>" | sudo /sbin/chpasswd
    ```
