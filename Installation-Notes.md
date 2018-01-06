# Installation Notes 
This page is designed to store notes on various items used to install test platforms for cacti.


***
## FreeBSD
### Configure network
https://www.freebsd.org/cgi/man.cgi?rc.conf(5)
Edit /etc/rc.conf and insert:
### Install Screen
cd /usr/ports/sysutils/screen/ && make install clean

***
## CentOS
### Configure network
system-network-config-tui
### Install Screen
yum install -y screen

***
## openSUSE
### Install screen
zypper install screen

***
# Cacti
## Permission Updates
Update the source folders so that the website can write to the resources/scripts/rra/cache folders.  The scripts folder should be marked as not readable after installation to prevent script modification.

```
chown -hR <user>:<website group> <cacti folder or '.'>
chmod -R g+w cache log resource rra scripts
```
