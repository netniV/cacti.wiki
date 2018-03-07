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

### Install Apache, SQL and PHP
Package selection may be overkill but to ensure they are definitely installed.

```
yum install -y httpd mod_sql openssl mysql mysql-server php php-mysql php-xml php-mbstring php-cli php-common php-pdo php-gd
chkconfig httpd on
chkconfig mysqld on
```

### Create some required directories
```
mkdir -p /var/log/cacti /var/www/html/cacti/site /var/www/html/cacti/develop /var//www/html/cacti/feature /etc/pki/tls/cacti/
sudo chown -Rv _ssh_user_:apache /var/www/html/cacti
```

### Clone Cacti
Run the following as `_ssh_user_`
```
cd /var/www/html/cacti
git clone https://github.com/cacti/cacti/ site
git clone https://github.com/cacti/cacti/ develop
git clone https://github.com/cacti/cacti/ feature
cd /var/www/html/cacti/site/ && git checkout release/_cacti_version_ 
cd /var/www/html/cacti/develop && git checkout develop
cd /var/www/html/cacti/feature && git checkout feature-1.2.x
```

### Enable HTTPS
```
cd /etc/pki/tls/cacti/

openssl req -new -sha256 -nodes -out _cacti_host_.csr -newkey rsa:2048 -keyout _cacti_host_.key -config <(
cat <<-EOF
[req]
default_bits = 2048
prompt = no
default_md = sha256
req_extensions = req_ext
distinguished_name = dn

[dn]
C = GB
ST = Alive
L = The World
O = netniV
OU = CentOS6
emailAddress = netniv@hotmail.com
CN = _cacti_host_

[req_ext]
subjectAltName = @alt_names

[alt_names]
DNS.1 = develop._cacti_host_
DNS.2 = feature._cacti_host_
EOF
)
openssl x509 -req -days 1825 -in _cacti_host_.csr -signkey _cacti_host_.key -out _cacti_host_.crt
```

```
echo "NameVirtualHost *:443
NamevirtualHost *:80
SSLStrictSNIVHostCheck on

<VirtualHost *:443>
        ErrorLog /var/log/cacti/site-error.log
        TransferLog /var/log/cacti/site-access.log
        CustomLog /var/log/cacti/site/site-request_log "%t %h %{SSL_PROTOCOL}x %{SSL_CIPHER}x \"%r\" %b"

        SSLEngine on
        SSLProtocol all -SSLv2 -SSLv3
        SSLCipherSuite DEFAULT:!EXP:!SSLv2:!DES:!IDEA:!SEED:+3DES
        SSLCertificateFile /etc/pki/tls/cacti/_cacti_host_.crt
        SSLCertificateKeyFile /etc/pki/tls/cacti/_cacti_host_.key

        <Files ~ "\.(cgi|shtml|phtml|php3?)$">
                SSLOptions +StdEnvVars
        </Files>

        <Directory /var/www/html/cacti>
                AllowOverride All
        </Directory>

        DocumentRoot /var/www/html/cacti
        ServerName _cacti_host_
</VirtualHost>
<VirtualHost *:443>
        ErrorLog /var/log/cacti/develop-error.log
        TransferLog /var/log/cacti/site/develop-access.log
        CustomLog /var/log/cacti/site/develop-request_log "%t %h %{SSL_PROTOCOL}x %{SSL_CIPHER}x \"%r\" %b"

        SSLEngine on
        SSLProtocol all -SSLv2 -SSLv3
        SSLCipherSuite DEFAULT:!EXP:!SSLv2:!DES:!IDEA:!SEED:+3DES
        SSLCertificateFile /etc/pki/tls/cacti/_cacti_host_.crt
        SSLCertificateKeyFile /etc/pki/tls/cacti/_cacti_host_.key

        <Files ~ "\.(cgi|shtml|phtml|php3?)$">
                SSLOptions +StdEnvVars
        </Files>

        <Directory /var/www/html/cacti>
                AllowOverride All
        </Directory>

        DocumentRoot /var/www/html/cacti
        ServerName _cacti_host_
</VirtualHost>
<VirtualHost *:443>
        ErrorLog /var/log/cacti/feature-error.log
        TransferLog /var/log/cacti/site/feature-access.log
        CustomLog /var/log/cacti/site/feature-request_log "%t %h %{SSL_PROTOCOL}x %{SSL_CIPHER}x \"%r\" %b"

        SSLEngine on
        SSLProtocol all -SSLv2 -SSLv3
        SSLCipherSuite DEFAULT:!EXP:!SSLv2:!DES:!IDEA:!SEED:+3DES
        SSLCertificateFile /etc/pki/tls/cacti/_cacti_host_.crt
        SSLCertificateKeyFile /etc/pki/tls/cacti/_cacti_host_.key

        <Files ~ "\.(cgi|shtml|phtml|php3?)$">
                SSLOptions +StdEnvVars
        </Files>

        <Directory /var/www/html/cacti>
                AllowOverride All
        </Directory>

        DocumentRoot /var/www/html/cacti
        ServerName _cacti_host_
</VirtualHost>
" > /etc/httpd/conf.d/cacti.conf
```
### Enable through firewall
```
iptables -I INPUT 1 -p tcp -m tcp --dport 80 -j ACCEPT
iptables -I INPUT 1 -p tcp -m tcp --dport 443 -j ACCEPT
service iptables save
```

### Enable MySQL to handle custom configurations
```
(echo "" && echo "# Include custom SQL configurations" && echo "includedir /etc/mysql/conf.d/") >> my.cnf
mkdir -p /etc/mysql/conf.d/
echo "[mysqld]
max_heap_table_size=98M
tmp_table_size=64M
join_buffer_size=64M
innodb_buffer_pool_size=488M
innodb_doublewrite=OFF
innodb_flush_log_at_timeout=3
innodb_read_io_threads=32
innodb_write_io_threads=16
" > /etc/mysql/conf.d/cacti.cnf

/etc/init.d/mysqld restart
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

### Enable HTTPS
openssl req -new -sha256 -nodes -out _cacti_host_.csr -newkey rsa:2048 -keyout _cacti_host_.key -config <(
cat <<-EOF
[req]
default_bits = 2048
prompt = no
default_md = sha256
req_extensions = req_ext
distinguished_name = dn

[dn]
C = GB
ST = Alive
L = The World
O = netniV
OU = CentOS6
emailAddress = netniv@hotmail.com
CN = centos6.netniv.com

[req_ext]
subjectAltName = @alt_names

[alt_names]
DNS.1 = develop._cacti_host_
DNS.2 = feature._cacti_host_
EOF
)
openssl x509 -req -days 1825 -in _cacti_host_.csr -signkey _cacti_host_.key -out _cacti_host_.crt
```

```
echo "NameVirtualHost *:443
NamevirtualHost *:80
SSLStrictSNIVHostCheck on

<VirtualHost *:443>
        ErrorLog /var/log/cacti/_cacti_host_-error.log
        TransferLog /var/log/cacti/_cacti_host_-access.log
        CustomLog /var/log/cacti/_cacti_host_-request_log "%t %h %{SSL_PROTOCOL}x %{SSL_CIPHER}x \"%r\" %b"

        SSLEngine on
        SSLProtocol all -SSLv2 -SSLv3
        SSLCipherSuite DEFAULT:!EXP:!SSLv2:!DES:!IDEA:!SEED:+3DES
        SSLCertificateFile /etc/pki/tls/cacti/_cacti_host_.crt
        SSLCertificateKeyFile /etc/pki/tls/cacti/_cacti_host_.key

        <Files ~ "\.(cgi|shtml|phtml|php3?)$">
                SSLOptions +StdEnvVars
        </Files>

        <Directory /var/www/html/cacti>
                AllowOverride All
        </Directory>

        DocumentRoot /var/www/html/cacti
        ServerName _cacti_host_
</VirtualHost>" > /etc/httpd/conf.d/cacti.conf
```
