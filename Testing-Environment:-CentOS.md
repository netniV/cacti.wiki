This page documents the process for installation of Cacti 1.x on CentOS Versions 6.9 and 7.1

It follows the conventions documented in the [Test Environments: Before You Start](https://github.com/netniV/cacti/wiki/Testing-Environment:-Before-You-start)
# CentOS 6
## System setup
### Configure the network
```
hostname _ssh_host_
echo "_ssh_host_" > /etc/hostname
system-network-config
yum install -y screen git
useradd _ssh_user_
passwd _ssh_user_
echo "_ssh_user_     ALL=(ALL)     ALL" > /etc/sudoers.d/_ssh_user_
```
_Note:_ Do *NOT* use a filename with a fullstop in it as sudo will ignore these by default

### Enable SSH login via keys
Create the `authorized_keys` file with the appropriate SSH keys

```
mkdir -p ~/.ssh
touch ~/.ssh/authorized_keys
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

If you have predefined keys you wish to insert, simply edit the `~/.ssh/authorized_keys` file

### Install Cerbot for LetsEncrypt
This will enable the automatic renewal of SSL certificates

```
wget https://dl.eff.org/certbot-auto
chmod a+x certbot-auto
./certbot-auto certonly
```

### Install Apache, SQL and PHP
Package selection may be overkill but to ensure they are definitely installed.

```
yum install -y httpd mod_sql openssl mysql mysql-server php php-mysql php-xml php-mbstring php-cli php-common php-pdo php-gd
chkconfig httpd on
chkconfig mysqld on
service mysqld start
mysql_secure_installation
service httpd restart
```

### Enable HTTPS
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
### Enable through firewall
```
iptables -I INPUT 1 -p tcp -m tcp --dport 80 -j ACCEPT
iptables -I INPUT 1 -p tcp -m tcp --dport 443 -j ACCEPT
service iptables save
```
## Install Cacti
### Download Cacti
Run the following as `_ssh_user_`
```
sudo mkdir /var/www/html/cacti
sudo chown _ssh_user_:apache /var/www/html/cacti
cd /var/www/html/cacti
git clone https://github.com/cacti/cacti/ /var/www/html/cacti/
git checkout release/_cacti_version_ 
```

***
# CentOS 7
## System setup
### Configure the network
```
hostname _ssh_host_
echo "_ssh_host_" > /etc/hostname
nmtui
yum install -y screen git
useradd _ssh_user_
passwd _ssh_user_
echo "_ssh_user_     ALL=(ALL)     ALL" > /etc/sudoers.d/_ssh_user_
```

_Note:_ Do *NOT* use a filename with a fullstop in it as sudo will ignore these by default

### Enable SSH login via keys
Create the `authorized_keys` file with the appropriate SSH keys

```
mkdir -p ~/.ssh
touch ~/.ssh/authorized_keys
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

If you have predefined keys you wish to insert, simply edit the `~/.ssh/authorized_keys` file

### Insert CertBot (Lets Encrypt)

```
yum install -y certbot
```

### Install Apache, SQL and PHP
Package selection may be overkill but to ensure they are definitely installed.

```
yum install -y httpd mod_ssl openssl mariadb-server mariadb php php-mysql php-xml php-mbstring php-gd php-cli php-common php-pdo
systemctl enable mariadb
systemctl start mariadb
mysql_secure_installation 
systemctl enable httpd
systemctl restart httpd
```
