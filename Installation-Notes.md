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
echo "_ssh_user_     ALL=(ALL)     ALL" > /etc/sudoers.d/_ssh_user_
```

_Note:_ Do *NOT* use a filename with a fullstop in it as sudo will ignore these by default

### Install Apache, SQL and PHP
Package selection may be overkill but to ensure they are definitely installed.

CentOS 7:
```
yum install -y httpd mod_ssl openssl mariadb-server mariadb php php-mysql php-xml php-mbstring php-gd php-cli php-common php-pdo
systemctl enable mariadb
systemctl start mariadb
mysql_secure_installation 
systemctl enable httpd
systemctl restart httpd
```

CentOS 6:
```
yum install -y httpd mod_sql openssl mysql mysql-server php php-mysql php-xml php-mbstring php-cli php-common php-pdo php-gd
chkconfig httpd on
chkconfig mysqld on
service mysqld start
mysql_secure_installation
service httpd restart
```

### Enable HTTPS
CentOS 6:
```
openssl genrsa -out /etc/pki/tls/private/ca.key 2048 
openssl req -new -key /etc/pki/tls/private/ca.key -out /etc/pki/tls/private/ca.csr
openssl x509 -req -days 365 -in /etc/pki/tls/private/ca.csr -signkey /etc/pki/tls/private/ca.key -out /etc/pki/tls/certs/ca.crt
```

```
echo "<VirtualHost *:443>
        SSLEngine on
        SSLCertificateFile /etc/pki/tls/certs/ca.crt
        SSLCertificateKeyFile /etc/pki/tls/private/ca.key
        <Directory /var/www/html/cacti>
        AllowOverride All
        </Directory>
        DocumentRoot /var/www/html/cacti
        ServerName _cacti_host_
</VirtualHost>" > /etc/httpd/conf.d/cacti.conf
```

### Install cacti
Run the following as `_ssh_user_`
```
sudo mkdir /var/www/html/cacti
sudo chown _ssh_user_:apache /var/www/html/cacti
cd /var/www/html/cacti
git clone https://github.com/cacti/cacti/ /var/www/html/cacti/
git checkout release/_cacti_version_ 
```

***
## FreeBSD
### Configure network
See [rc.conf(5)](https://www.freebsd.org/cgi/man.cgi?rc.conf(5)) for more information

Edit /etc/rc.conf and insert:
```
ifconfig_em0="DHCP"
ifconfig_em0_ipv6="inet6 accept_rtadv"
sshd_enable="YES"
```
This is assuming that your network interface is recorded as `em0`.  If it is different, change the above text.
### Install Screen
```
cd /usr/ports/sysutils/screen/ && make install clean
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

***
# VMWare
## List Virtual Machines
```
vim-cmd vmsvc/getallvms
```

For more information use:
```
esxcli vm process list
```

## Snapshot management
```
vim-cmd vmsvc/snapshot.get _vm_id_
```
Gets a list of the snapshots for a VM

```
vim-cmd vmsvc/snapshot.create _vm_id_ _snapshot_name_ _snapshot_description_
```
Creates a new snapshot for a VM with the given name and description

```
vim-cmd vmsvc/snapshot.remove _vm_id_ _snapshot_id_
```
Removes a snapshot from a VM

```
vim-cmd vmsvc/snapshot.removeAll _vm_id_
```
Removes all snapshots from a VM

In practice, this can be used to create a snapshot against each VM with the same name using something like:
```
~ # vim-cmd vmsvc/getallvms
Vmid        Name                               File                         Guest OS      Version   Annotation
102    testfw1           [vmstorage2] Firewall/testfw1.vmx               freebsd64Guest   vmx-08              
113    CentOS6           [vmstorage2] CentOS/CentOS6.vmx                 centos64Guest    vmx-08              
114    CentOS7           [vmstorage2] CentOS/CentOS7.vmx                 centos64Guest    vmx-08              
125    Ubuntu1710        [vmstorage2] Ubuntu/Ubuntu1710.vmx              ubuntu64Guest    vmx-08              
136    FreeBSD104        [vmstorage2] FreeBSD/FreeBSD104.vmx             freebsd64Guest   vmx-08              
137    FreeBSD111        [vmstorage2] FreeBSD/FreeBSD111.vmx             freebsd64Guest   vmx-08              
148    openSUSELeep423   [vmstorage2] openSUSELeep/openSUSELeep423.vmx   sles11_64Guest   vmx-08              

~ # for i in 113 114 125 136 137 148; do vim-cmd vmsvc/snapshot.create $i snapshot-test "This is a test of a snapshot.create"; done
Create Snapshot:
Create Snapshot:
Create Snapshot:
Create Snapshot:
Create Snapshot:
Create Snapshot:
```
