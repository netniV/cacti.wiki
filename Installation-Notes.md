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