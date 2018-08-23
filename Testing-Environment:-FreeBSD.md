## FreeBSD

### Configure network

See [rc.conf(5)](https://www.freebsd.org/cgi/man.cgi?rc.conf(5)) for more information

Edit /etc/rc.conf and insert:

```console
ifconfig_em0="DHCP"
ifconfig_em0_ipv6="inet6 accept_rtadv"
sshd_enable="YES"
```

This is assuming that your network interface is recorded as `em0`.  If it is different, change the above text.

### Install Screen

```console
cd /usr/ports/sysutils/screen/ && make install clean
```

### Install Nano

```console
cd /usr/ports/editors/nano/ && make install clean
ln -s /usr/local/bin/nano /usr/bin/nano
```

### Install Sudo

```console
cd /usr/ports/security/sudo/ && make install clean
echo "%operator ALL=(ALL) ALL" > /usr/local/etc/sudoers.d/operator
```
