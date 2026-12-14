FreeBSD + OpenRC
================

Daemons from base:

* cron
* ctld
* ntpd
* sshd
* wlan

System mangement from base:

* random
* zfs

Daemons from ports:

* cupsd
* dbus
* dhcpcd

Installation
------------

Install build tools

    pkg install -y meson ninja

Fetch sources

    fetch https://github.com/OpenRC/openrc/archive/refs/tags/0.64.4.tar.gz -o openrc-0.64.4.tar.gz
    fetch https://github.com/eradman/freebsd-openrc/archive/refs/heads/master.tar.gz -o freebsd-openrc.tar.gz
    tar -zxf openrc-0.64.4.tar.gz
    tar -zxf freebsd-openrc.tar.gz

Build/install OpenRC

    cd ~/openrc-0.64.4
    meson setup build
    cd build
    meson compile
    meson install --destdir /

Install FreeBSD services

    cd ~/freebsd-openrc-master
    for svc in `ls init.d`; do
      install -v -m 755 init.d/$svc /etc/init.d/
    done

    rc-update delete urandom boot
    rc-update add random boot
    rc-update add cron boot
    rc-update add zfs boot
    rc-update add sshd default

    echo 'syslogd_args="-C -c -s"' > /etc/conf.d/syslogd

    reboot

If ZFS is also the root file system

    echo 'rc_need="zfs"' >> /etc/conf.d/localmount
    rc-update -u

Networking
----------

Optionally, install dhcpcd to facilitate automatic IPv4 and IPv6 network configuration

    pkg install -y dhcpcd

Add networking services

    rc-update add dhcpcd default
    rc-update add ntpd default
    openrc default

Adjustments
-----------

To reduce chatter on the console edit `/etc/syslog.conf` and remove `*.err,`

    kern.warning;auth.notice;mail.crit    /dev/console
