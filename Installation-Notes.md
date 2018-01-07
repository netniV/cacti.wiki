This page is designed to store notes on various items used to install test platforms for cacti.

Replace the following variables

Field | Description
--- | --- 
<b>_\_ssh_user\__</b> | the ssh user that you log in with
<b>_\_ssh_host\__</b> | the hostname of the box being configured
<b>_\_website_group\__</b> | the group that apache belongs to which should be able to read the website
<b>_\_cacti_version\__</b> | the version of cacti you wish to use
<b>_\_cacti_folder\__</b> | the folder that will store cacti

***
# Operating Systems
## Linux-based
Ensure hostname is set using
```
hostname _ssh_host_
echo "_ssh_host_" > /etc/hostname
```
Also makes sure that the system resolver uses correct local domain for DNS lookups to work

## FreeBSD
### Configure network
See [rc.conf(5)](https://www.freebsd.org/cgi/man.cgi?rc.conf(5)) for more information

Edit /etc/rc.conf and insert:
```
```
### Install Screen
```
cd /usr/ports/sysutils/screen/ && make install clean
```
***
## CentOS
### Configure network
On CentOS 6
```
system-network-config
```

On CentOS 7
```
nmtui
```
### Install Screen
```
yum install -y screen
```
### Add user with sudo privs
```
useradd _ssh_user_
passwd _ssh_user_
echo "_ssh_user_     ALL=(ALL)     ALL" > /etc/sudoers.d/_ssh_user_.sudo
```
***
## openSUSE
### Enable SSH
```
systemctl enable sshd
systemctl start sshd
```
### Install screen
```
zypper install screen
```
***
# Cacti software
## Download source
```
git clone https://github.com/cacti/cacti/ --branch releases/_cacti_version_ _cacti_version_
```
Clones the version in to a version specific folder.  Leave off the last version will use 'cacti' as folder name instead of a version number.

## Permission Updates
```
chown -hR _sshuser_:_website_group_ _cacti_folder_
cd _cacti_folder_ && chmod -R g+w cache log resource rra scripts
```
Update the source folders so that the website (via the group) can write to the resources/scripts/rra/cache folders.  The scripts folder should be marked as not writable after installation to prevent script modification.
