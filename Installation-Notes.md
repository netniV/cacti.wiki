This page is designed to store notes on various items used to install test platforms for cacti.

***
# Operating Systems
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
# Cacti software
## Download source
```
git clone https://github.com/cacti/cacti/ --branch <version> <version>
```
Clones the version in to a version specific folder.  Leave off the last version will use 'cacti' as folder name instead of a version number.

## Permission Updates
```
chown -hR <user>:<website group> <cacti folder or '.'>
chmod -R g+w cache log resource rra scripts
```
Update the source folders so that the website (via the group) can write to the resources/scripts/rra/cache folders.  The scripts folder should be marked as not writable after installation to prevent script modification.
