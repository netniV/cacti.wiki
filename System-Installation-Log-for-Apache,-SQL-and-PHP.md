# CentOS 6
```
yum install -y httpd mysql mysql-server php php-mysql php-xml php-mbstring php-cli php-common php-pdo php-
gd
Loaded plugins: fastestmirror, security
Setting up Install Process
Loading mirror speeds from cached hostfile
 * base: mirror.netw.io
 * extras: mirror.netw.io
 * updates: mirror.vorboss.net
Resolving Dependencies
--> Running transaction check
---> Package httpd.x86_64 0:2.2.15-60.el6.centos.6 will be installed
--> Processing Dependency: httpd-tools = 2.2.15-60.el6.centos.6 for package: httpd-2.2.15-60.el6.centos.6.x86_64
---> Package mysql.x86_64 0:5.1.73-8.el6_8 will be installed
---> Package mysql-server.x86_64 0:5.1.73-8.el6_8 will be installed
--> Processing Dependency: perl-DBD-MySQL for package: mysql-server-5.1.73-8.el6_8.x86_64
---> Package php.x86_64 0:5.3.3-49.el6 will be installed
---> Package php-cli.x86_64 0:5.3.3-49.el6 will be installed
---> Package php-common.x86_64 0:5.3.3-49.el6 will be installed
---> Package php-gd.x86_64 0:5.3.3-49.el6 will be installed
---> Package php-mbstring.x86_64 0:5.3.3-49.el6 will be installed
---> Package php-mysql.x86_64 0:5.3.3-49.el6 will be installed
---> Package php-pdo.x86_64 0:5.3.3-49.el6 will be installed
---> Package php-xml.x86_64 0:5.3.3-49.el6 will be installed
--> Running transaction check
---> Package httpd-tools.x86_64 0:2.2.15-59.el6.centos will be updated
---> Package httpd-tools.x86_64 0:2.2.15-60.el6.centos.6 will be an update
---> Package perl-DBD-MySQL.x86_64 0:4.013-3.el6 will be installed
--> Finished Dependency Resolution

Dependencies Resolved 

================================================================================================================================
 Package                         Arch                    Version                                 Repository                Size
================================================================================================================================
Installing:
 httpd                           x86_64                  2.2.15-60.el6.centos.6                  updates                  836 k
 mysql                           x86_64                  5.1.73-8.el6_8                          base                     895 k
 mysql-server                    x86_64                  5.1.73-8.el6_8                          base                     8.6 M
 php                             x86_64                  5.3.3-49.el6                            base                     1.1 M
 php-cli                         x86_64                  5.3.3-49.el6                            base                     2.2 M
 php-common                      x86_64                  5.3.3-49.el6                            base                     530 k
 php-gd                          x86_64                  5.3.3-49.el6                            base                     111 k
 php-mbstring                    x86_64                  5.3.3-49.el6                            base                     460 k
 php-mysql                       x86_64                  5.3.3-49.el6                            base                      86 k
 php-pdo                         x86_64                  5.3.3-49.el6                            base                      80 k
 php-xml                         x86_64                  5.3.3-49.el6                            base                     108 k
Installing for dependencies:
 perl-DBD-MySQL                  x86_64                  4.013-3.el6                             base                     134 k
Updating for dependencies:
 httpd-tools                     x86_64                  2.2.15-60.el6.centos.6                  updates                   80 k

Transaction Summary   
================================================================================================================================
Install      12 Package(s)
Upgrade       1 Package(s)

Total download size: 15 M
Downloading Packages: 
(1/13): httpd-2.2.15-60.el6.centos.6.x86_64.rpm                                                          | 836 kB     00:00
(2/13): httpd-tools-2.2.15-60.el6.centos.6.x86_64.rpm                                                    |  80 kB     00:00
(3/13): mysql-5.1.73-8.el6_8.x86_64.rpm                                                                  | 895 kB     00:00
(4/13): mysql-server-5.1.73-8.el6_8.x86_64.rpm                                                           | 8.6 MB     00:00
(5/13): perl-DBD-MySQL-4.013-3.el6.x86_64.rpm                                                            | 134 kB     00:00
(6/13): php-5.3.3-49.el6.x86_64.rpm                                                                      | 1.1 MB     00:00
(7/13): php-cli-5.3.3-49.el6.x86_64.rpm                                                                  | 2.2 MB     00:00
(8/13): php-common-5.3.3-49.el6.x86_64.rpm                                                               | 530 kB     00:00
(9/13): php-gd-5.3.3-49.el6.x86_64.rpm                                                                   | 111 kB     00:00
(10/13): php-mbstring-5.3.3-49.el6.x86_64.rpm                                                            | 460 kB     00:00
(11/13): php-mysql-5.3.3-49.el6.x86_64.rpm                                                               |  86 kB     00:00
(12/13): php-pdo-5.3.3-49.el6.x86_64.rpm                                                                 |  80 kB     00:00
(13/13): php-xml-5.3.3-49.el6.x86_64.rpm                                                                 | 108 kB     00:00
--------------------------------------------------------------------------------------------------------------------------------
Total                                                                                           8.1 MB/s |  15 MB     00:01
Running rpm_check_debug
Running Transaction Test
Transaction Test Succeeded
Running Transaction   
  Installing : php-common-5.3.3-49.el6.x86_64                                                                              1/14
  Installing : php-pdo-5.3.3-49.el6.x86_64                                                                                 2/14
  Installing : php-cli-5.3.3-49.el6.x86_64                                                                                 3/14
  Installing : mysql-5.1.73-8.el6_8.x86_64                                                                                 4/14
  Installing : perl-DBD-MySQL-4.013-3.el6.x86_64                                                                           5/14
  Updating   : httpd-tools-2.2.15-60.el6.centos.6.x86_64                                                                   6/14
  Installing : httpd-2.2.15-60.el6.centos.6.x86_64                                                                         7/14
  Installing : php-5.3.3-49.el6.x86_64                                                                                     8/14
  Installing : mysql-server-5.1.73-8.el6_8.x86_64                                                                          9/14
  Installing : php-mysql-5.3.3-49.el6.x86_64                                                                              10/14
  Installing : php-mbstring-5.3.3-49.el6.x86_64                                                                           11/14
  Installing : php-xml-5.3.3-49.el6.x86_64                                                                                12/14
  Installing : php-gd-5.3.3-49.el6.x86_64                                                                                 13/14
  Cleanup    : httpd-tools-2.2.15-59.el6.centos.x86_64                                                                    14/14
  Verifying  : php-mbstring-5.3.3-49.el6.x86_64                                                                            1/14
  Verifying  : php-pdo-5.3.3-49.el6.x86_64                                                                                 2/14
  Verifying  : httpd-tools-2.2.15-60.el6.centos.6.x86_64                                                                   3/14
  Verifying  : perl-DBD-MySQL-4.013-3.el6.x86_64                                                                           4/14
  Verifying  : php-mysql-5.3.3-49.el6.x86_64                                                                               5/14
  Verifying  : mysql-server-5.1.73-8.el6_8.x86_64                                                                          6/14
  Verifying  : php-xml-5.3.3-49.el6.x86_64                                                                                 7/14
  Verifying  : php-5.3.3-49.el6.x86_64                                                                                     8/14
  Verifying  : php-cli-5.3.3-49.el6.x86_64                                                                                 9/14
  Verifying  : httpd-2.2.15-60.el6.centos.6.x86_64                                                                        10/14
  Verifying  : php-gd-5.3.3-49.el6.x86_64                                                                                 11/14
  Verifying  : mysql-5.1.73-8.el6_8.x86_64                                                                                12/14
  Verifying  : php-common-5.3.3-49.el6.x86_64                                                                             13/14
  Verifying  : httpd-tools-2.2.15-59.el6.centos.x86_64                                                                    14/14

Installed:
  httpd.x86_64 0:2.2.15-60.el6.centos.6      mysql.x86_64 0:5.1.73-8.el6_8           mysql-server.x86_64 0:5.1.73-8.el6_8
  php.x86_64 0:5.3.3-49.el6                  php-cli.x86_64 0:5.3.3-49.el6           php-common.x86_64 0:5.3.3-49.el6
  php-gd.x86_64 0:5.3.3-49.el6               php-mbstring.x86_64 0:5.3.3-49.el6      php-mysql.x86_64 0:5.3.3-49.el6
  php-pdo.x86_64 0:5.3.3-49.el6              php-xml.x86_64 0:5.3.3-49.el6

Dependency Installed: 
  perl-DBD-MySQL.x86_64 0:4.013-3.el6

Dependency Updated:   
  httpd-tools.x86_64 0:2.2.15-60.el6.centos.6

Complete!
```
# CentOS 7
```
# yum install -y httpd mariadb-server mariadb php php-mysql php-xml php-mbstring php-gd php-cli php-common php-pdo
Loaded plugins: fastestmirror
Loading mirror speeds from cached hostfile
 * base: mirror.sov.uk.goscomb.net
 * extras: mirrors.clouvider.net
 * updates: www.mirrorservice.org
Resolving Dependencies
--> Running transaction check
---> Package httpd.x86_64 0:2.4.6-67.el7.centos.6 will be installed
--> Processing Dependency: httpd-tools = 2.4.6-67.el7.centos.6 for package: httpd-2.4.6-67.el7.centos.6.x86_64
--> Processing Dependency: libaprutil-1.so.0()(64bit) for package: httpd-2.4.6-67.el7.centos.6.x86_64
--> Processing Dependency: libapr-1.so.0()(64bit) for package: httpd-2.4.6-67.el7.centos.6.x86_64
---> Package mariadb.x86_64 1:5.5.56-2.el7 will be installed
---> Package mariadb-server.x86_64 1:5.5.56-2.el7 will be installed
--> Processing Dependency: perl-DBI for package: 1:mariadb-server-5.5.56-2.el7.x86_64
--> Processing Dependency: perl-DBD-MySQL for package: 1:mariadb-server-5.5.56-2.el7.x86_64
--> Processing Dependency: perl(Data::Dumper) for package: 1:mariadb-server-5.5.56-2.el7.x86_64
--> Processing Dependency: perl(DBI) for package: 1:mariadb-server-5.5.56-2.el7.x86_64
---> Package php.x86_64 0:5.4.16-43.el7_4 will be installed
---> Package php-cli.x86_64 0:5.4.16-43.el7_4 will be installed
---> Package php-common.x86_64 0:5.4.16-43.el7_4 will be installed
--> Processing Dependency: libzip.so.2()(64bit) for package: php-common-5.4.16-43.el7_4.x86_64
---> Package php-gd.x86_64 0:5.4.16-43.el7_4 will be installed
--> Processing Dependency: libpng15.so.15(PNG15_0)(64bit) for package: php-gd-5.4.16-43.el7_4.x86_64
--> Processing Dependency: libjpeg.so.62(LIBJPEG_6.2)(64bit) for package: php-gd-5.4.16-43.el7_4.x86_64
--> Processing Dependency: libt1.so.5()(64bit) for package: php-gd-5.4.16-43.el7_4.x86_64
--> Processing Dependency: libpng15.so.15()(64bit) for package: php-gd-5.4.16-43.el7_4.x86_64
--> Processing Dependency: libjpeg.so.62()(64bit) for package: php-gd-5.4.16-43.el7_4.x86_64
--> Processing Dependency: libXpm.so.4()(64bit) for package: php-gd-5.4.16-43.el7_4.x86_64
--> Processing Dependency: libX11.so.6()(64bit) for package: php-gd-5.4.16-43.el7_4.x86_64
---> Package php-mbstring.x86_64 0:5.4.16-43.el7_4 will be installed
---> Package php-mysql.x86_64 0:5.4.16-43.el7_4 will be installed
---> Package php-pdo.x86_64 0:5.4.16-43.el7_4 will be installed
---> Package php-xml.x86_64 0:5.4.16-43.el7_4 will be installed
--> Running transaction check
---> Package apr.x86_64 0:1.4.8-3.el7_4.1 will be installed
---> Package apr-util.x86_64 0:1.5.2-6.el7 will be installed
---> Package httpd-tools.x86_64 0:2.4.6-67.el7.centos.6 will be installed
---> Package libX11.x86_64 0:1.6.5-1.el7 will be installed
--> Processing Dependency: libX11-common >= 1.6.5-1.el7 for package: libX11-1.6.5-1.el7.x86_64
--> Processing Dependency: libxcb.so.1()(64bit) for package: libX11-1.6.5-1.el7.x86_64
---> Package libXpm.x86_64 0:3.5.12-1.el7 will be installed
---> Package libjpeg-turbo.x86_64 0:1.2.90-5.el7 will be installed
---> Package libpng.x86_64 2:1.5.13-7.el7_2 will be installed
---> Package libzip.x86_64 0:0.10.1-8.el7 will be installed
---> Package perl-DBD-MySQL.x86_64 0:4.023-5.el7 will be installed
---> Package perl-DBI.x86_64 0:1.627-4.el7 will be installed
--> Processing Dependency: perl(RPC::PlServer) >= 0.2001 for package: perl-DBI-1.627-4.el7.x86_64
--> Processing Dependency: perl(RPC::PlClient) >= 0.2000 for package: perl-DBI-1.627-4.el7.x86_64
---> Package perl-Data-Dumper.x86_64 0:2.145-3.el7 will be installed
---> Package t1lib.x86_64 0:5.1.2-14.el7 will be installed
--> Running transaction check
---> Package libX11-common.noarch 0:1.6.5-1.el7 will be installed
---> Package libxcb.x86_64 0:1.12-1.el7 will be installed
--> Processing Dependency: libXau.so.6()(64bit) for package: libxcb-1.12-1.el7.x86_64
---> Package perl-PlRPC.noarch 0:0.2020-14.el7 will be installed
--> Processing Dependency: perl(Net::Daemon) >= 0.13 for package: perl-PlRPC-0.2020-14.el7.noarch
--> Processing Dependency: perl(Net::Daemon::Test) for package: perl-PlRPC-0.2020-14.el7.noarch
--> Processing Dependency: perl(Net::Daemon::Log) for package: perl-PlRPC-0.2020-14.el7.noarch
--> Processing Dependency: perl(Compress::Zlib) for package: perl-PlRPC-0.2020-14.el7.noarch
--> Running transaction check
---> Package libXau.x86_64 0:1.0.8-2.1.el7 will be installed
---> Package perl-IO-Compress.noarch 0:2.061-2.el7 will be installed
--> Processing Dependency: perl(Compress::Raw::Zlib) >= 2.061 for package: perl-IO-Compress-2.061-2.el7.noarch
--> Processing Dependency: perl(Compress::Raw::Bzip2) >= 2.061 for package: perl-IO-Compress-2.061-2.el7.noarch
---> Package perl-Net-Daemon.noarch 0:0.48-5.el7 will be installed
--> Running transaction check
---> Package perl-Compress-Raw-Bzip2.x86_64 0:2.061-3.el7 will be installed
---> Package perl-Compress-Raw-Zlib.x86_64 1:2.061-4.el7 will be installed
--> Finished Dependency Resolution

Dependencies Resolved 

================================================================================================================================
 Package                                Arch                  Version                              Repository              Size
================================================================================================================================
Installing:
 httpd                                  x86_64                2.4.6-67.el7.centos.6                updates                2.7 M
 mariadb                                x86_64                1:5.5.56-2.el7                       base                   8.7 M
 mariadb-server                         x86_64                1:5.5.56-2.el7                       base                    11 M
 php                                    x86_64                5.4.16-43.el7_4                      updates                1.4 M
 php-cli                                x86_64                5.4.16-43.el7_4                      updates                2.7 M
 php-common                             x86_64                5.4.16-43.el7_4                      updates                565 k
 php-gd                                 x86_64                5.4.16-43.el7_4                      updates                127 k
 php-mbstring                           x86_64                5.4.16-43.el7_4                      updates                505 k
 php-mysql                              x86_64                5.4.16-43.el7_4                      updates                101 k
 php-pdo                                x86_64                5.4.16-43.el7_4                      updates                 98 k
 php-xml                                x86_64                5.4.16-43.el7_4                      updates                125 k
Installing for dependencies:
 apr                                    x86_64                1.4.8-3.el7_4.1                      updates                103 k
 apr-util                               x86_64                1.5.2-6.el7                          base                    92 k
 httpd-tools                            x86_64                2.4.6-67.el7.centos.6                updates                 88 k
 libX11                                 x86_64                1.6.5-1.el7                          base                   606 k
 libX11-common                          noarch                1.6.5-1.el7                          base                   164 k
 libXau                                 x86_64                1.0.8-2.1.el7                        base                    29 k
 libXpm                                 x86_64                3.5.12-1.el7                         base                    55 k
 libjpeg-turbo                          x86_64                1.2.90-5.el7                         base                   134 k
 libpng                                 x86_64                2:1.5.13-7.el7_2                     base                   213 k
 libxcb                                 x86_64                1.12-1.el7                           base                   211 k
 libzip                                 x86_64                0.10.1-8.el7                         base                    48 k
 perl-Compress-Raw-Bzip2                x86_64                2.061-3.el7                          base                    32 k
 perl-Compress-Raw-Zlib                 x86_64                1:2.061-4.el7                        base                    57 k
 perl-DBD-MySQL                         x86_64                4.023-5.el7                          base                   140 k
 perl-DBI                               x86_64                1.627-4.el7                          base                   802 k
 perl-Data-Dumper                       x86_64                2.145-3.el7                          base                    47 k
 perl-IO-Compress                       noarch                2.061-2.el7                          base                   260 k
 perl-Net-Daemon                        noarch                0.48-5.el7                           base                    51 k
 perl-PlRPC                             noarch                0.2020-14.el7                        base                    36 k
 t1lib                                  x86_64                5.1.2-14.el7                         base                   166 k

Transaction Summary   
================================================================================================================================
Install  11 Packages (+20 Dependent packages)

Total download size: 31 M
Installed size: 145 M 
Downloading packages: 
(1/31): httpd-tools-2.4.6-67.el7.centos.6.x86_64.rpm                                                     |  88 kB  00:00:00
(2/31): apr-1.4.8-3.el7_4.1.x86_64.rpm                                                                   | 103 kB  00:00:00
(3/31): apr-util-1.5.2-6.el7.x86_64.rpm                                                                  |  92 kB  00:00:00
(4/31): libX11-common-1.6.5-1.el7.noarch.rpm                                                             | 164 kB  00:00:00
(5/31): libXau-1.0.8-2.1.el7.x86_64.rpm                                                                  |  29 kB  00:00:00
(6/31): libX11-1.6.5-1.el7.x86_64.rpm                                                                    | 606 kB  00:00:00
(7/31): libXpm-3.5.12-1.el7.x86_64.rpm                                                                   |  55 kB  00:00:00
(8/31): libjpeg-turbo-1.2.90-5.el7.x86_64.rpm                                                            | 134 kB  00:00:00
(9/31): libpng-1.5.13-7.el7_2.x86_64.rpm                                                                 | 213 kB  00:00:00
(10/31): libxcb-1.12-1.el7.x86_64.rpm                                                                    | 211 kB  00:00:00
(11/31): libzip-0.10.1-8.el7.x86_64.rpm                                                                  |  48 kB  00:00:00
(12/31): httpd-2.4.6-67.el7.centos.6.x86_64.rpm                                                          | 2.7 MB  00:00:00
(13/31): mariadb-5.5.56-2.el7.x86_64.rpm                                                                 | 8.7 MB  00:00:01
(14/31): perl-Compress-Raw-Bzip2-2.061-3.el7.x86_64.rpm                                                  |  32 kB  00:00:00
(15/31): perl-Compress-Raw-Zlib-2.061-4.el7.x86_64.rpm                                                   |  57 kB  00:00:00
(16/31): perl-DBD-MySQL-4.023-5.el7.x86_64.rpm                                                           | 140 kB  00:00:00
(17/31): perl-DBI-1.627-4.el7.x86_64.rpm                                                                 | 802 kB  00:00:00
(18/31): perl-Data-Dumper-2.145-3.el7.x86_64.rpm                                                         |  47 kB  00:00:00
(19/31): perl-IO-Compress-2.061-2.el7.noarch.rpm                                                         | 260 kB  00:00:00
(20/31): perl-Net-Daemon-0.48-5.el7.noarch.rpm                                                           |  51 kB  00:00:00
(21/31): perl-PlRPC-0.2020-14.el7.noarch.rpm                                                             |  36 kB  00:00:00
(22/31): php-common-5.4.16-43.el7_4.x86_64.rpm                                                           | 565 kB  00:00:00
(23/31): php-gd-5.4.16-43.el7_4.x86_64.rpm                                                               | 127 kB  00:00:00
(24/31): php-5.4.16-43.el7_4.x86_64.rpm                                                                  | 1.4 MB  00:00:00
(25/31): php-mysql-5.4.16-43.el7_4.x86_64.rpm                                                            | 101 kB  00:00:00
(26/31): php-pdo-5.4.16-43.el7_4.x86_64.rpm                                                              |  98 kB  00:00:00
(27/31): php-xml-5.4.16-43.el7_4.x86_64.rpm                                                              | 125 kB  00:00:00
(28/31): php-mbstring-5.4.16-43.el7_4.x86_64.rpm                                                         | 505 kB  00:00:00
(29/31): t1lib-5.1.2-14.el7.x86_64.rpm                                                                   | 166 kB  00:00:00
(30/31): php-cli-5.4.16-43.el7_4.x86_64.rpm                                                              | 2.7 MB  00:00:01
(31/31): mariadb-server-5.5.56-2.el7.x86_64.rpm                                                          |  11 MB  00:00:03
--------------------------------------------------------------------------------------------------------------------------------
Total                                                                                           8.4 MB/s |  31 MB  00:00:03
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction   
  Installing : apr-1.4.8-3.el7_4.1.x86_64                                                                                  1/31
  Installing : apr-util-1.5.2-6.el7.x86_64                                                                                 2/31
  Installing : perl-Data-Dumper-2.145-3.el7.x86_64                                                                         3/31
  Installing : httpd-tools-2.4.6-67.el7.centos.6.x86_64                                                                    4/31
  Installing : httpd-2.4.6-67.el7.centos.6.x86_64                                                                          5/31
  Installing : 1:mariadb-5.5.56-2.el7.x86_64                                                                               6/31
  Installing : libzip-0.10.1-8.el7.x86_64                                                                                  7/31
  Installing : php-common-5.4.16-43.el7_4.x86_64                                                                           8/31
  Installing : php-pdo-5.4.16-43.el7_4.x86_64                                                                              9/31
  Installing : php-cli-5.4.16-43.el7_4.x86_64                                                                             10/31
  Installing : libXau-1.0.8-2.1.el7.x86_64                                                                                11/31
  Installing : libxcb-1.12-1.el7.x86_64                                                                                   12/31
  Installing : libX11-common-1.6.5-1.el7.noarch                                                                           13/31
  Installing : libX11-1.6.5-1.el7.x86_64                                                                                  14/31
  Installing : t1lib-5.1.2-14.el7.x86_64                                                                                  15/31
  Installing : libXpm-3.5.12-1.el7.x86_64                                                                                 16/31
  Installing : 1:perl-Compress-Raw-Zlib-2.061-4.el7.x86_64                                                                17/31
  Installing : perl-Net-Daemon-0.48-5.el7.noarch                                                                          18/31
  Installing : perl-Compress-Raw-Bzip2-2.061-3.el7.x86_64                                                                 19/31
  Installing : perl-IO-Compress-2.061-2.el7.noarch                                                                        20/31
  Installing : perl-PlRPC-0.2020-14.el7.noarch                                                                            21/31
  Installing : perl-DBI-1.627-4.el7.x86_64                                                                                22/31
  Installing : perl-DBD-MySQL-4.023-5.el7.x86_64                                                                          23/31
  Installing : 2:libpng-1.5.13-7.el7_2.x86_64                                                                             24/31
  Installing : libjpeg-turbo-1.2.90-5.el7.x86_64                                                                          25/31
  Installing : php-gd-5.4.16-43.el7_4.x86_64                                                                              26/31
  Installing : 1:mariadb-server-5.5.56-2.el7.x86_64                                                                       27/31
  Installing : php-5.4.16-43.el7_4.x86_64                                                                                 28/31
  Installing : php-mysql-5.4.16-43.el7_4.x86_64                                                                           29/31
  Installing : php-xml-5.4.16-43.el7_4.x86_64                                                                             30/31
  Installing : php-mbstring-5.4.16-43.el7_4.x86_64                                                                        31/31
  Verifying  : libX11-1.6.5-1.el7.x86_64                                                                                   1/31
  Verifying  : libjpeg-turbo-1.2.90-5.el7.x86_64                                                                           2/31
  Verifying  : php-common-5.4.16-43.el7_4.x86_64                                                                           3/31
  Verifying  : php-xml-5.4.16-43.el7_4.x86_64                                                                              4/31
  Verifying  : perl-IO-Compress-2.061-2.el7.noarch                                                                         5/31
  Verifying  : 2:libpng-1.5.13-7.el7_2.x86_64                                                                              6/31
  Verifying  : 1:mariadb-server-5.5.56-2.el7.x86_64                                                                        7/31
  Verifying  : perl-Compress-Raw-Bzip2-2.061-3.el7.x86_64                                                                  8/31
  Verifying  : php-mysql-5.4.16-43.el7_4.x86_64                                                                            9/31
  Verifying  : perl-Net-Daemon-0.48-5.el7.noarch                                                                          10/31
  Verifying  : httpd-tools-2.4.6-67.el7.centos.6.x86_64                                                                   11/31
  Verifying  : t1lib-5.1.2-14.el7.x86_64                                                                                  12/31
  Verifying  : perl-DBD-MySQL-4.023-5.el7.x86_64                                                                          13/31
  Verifying  : php-pdo-5.4.16-43.el7_4.x86_64                                                                             14/31
  Verifying  : php-gd-5.4.16-43.el7_4.x86_64                                                                              15/31
  Verifying  : libXpm-3.5.12-1.el7.x86_64                                                                                 16/31
  Verifying  : libxcb-1.12-1.el7.x86_64                                                                                   17/31
  Verifying  : perl-Data-Dumper-2.145-3.el7.x86_64                                                                        18/31
  Verifying  : apr-util-1.5.2-6.el7.x86_64                                                                                19/31
  Verifying  : 1:perl-Compress-Raw-Zlib-2.061-4.el7.x86_64                                                                20/31
  Verifying  : perl-PlRPC-0.2020-14.el7.noarch                                                                            21/31
  Verifying  : apr-1.4.8-3.el7_4.1.x86_64                                                                                 22/31
  Verifying  : libX11-common-1.6.5-1.el7.noarch                                                                           23/31
  Verifying  : php-cli-5.4.16-43.el7_4.x86_64                                                                             24/31
  Verifying  : perl-DBI-1.627-4.el7.x86_64                                                                                25/31
  Verifying  : php-5.4.16-43.el7_4.x86_64                                                                                 26/31
  Verifying  : libXau-1.0.8-2.1.el7.x86_64                                                                                27/31
  Verifying  : php-mbstring-5.4.16-43.el7_4.x86_64                                                                        28/31
  Verifying  : httpd-2.4.6-67.el7.centos.6.x86_64                                                                         29/31
  Verifying  : libzip-0.10.1-8.el7.x86_64                                                                                 30/31
  Verifying  : 1:mariadb-5.5.56-2.el7.x86_64                                                                              31/31

Installed:
  httpd.x86_64 0:2.4.6-67.el7.centos.6      mariadb.x86_64 1:5.5.56-2.el7              mariadb-server.x86_64 1:5.5.56-2.el7
  php.x86_64 0:5.4.16-43.el7_4              php-cli.x86_64 0:5.4.16-43.el7_4           php-common.x86_64 0:5.4.16-43.el7_4
  php-gd.x86_64 0:5.4.16-43.el7_4           php-mbstring.x86_64 0:5.4.16-43.el7_4      php-mysql.x86_64 0:5.4.16-43.el7_4
  php-pdo.x86_64 0:5.4.16-43.el7_4          php-xml.x86_64 0:5.4.16-43.el7_4

Dependency Installed: 
  apr.x86_64 0:1.4.8-3.el7_4.1                                   apr-util.x86_64 0:1.5.2-6.el7
  httpd-tools.x86_64 0:2.4.6-67.el7.centos.6                     libX11.x86_64 0:1.6.5-1.el7
  libX11-common.noarch 0:1.6.5-1.el7                             libXau.x86_64 0:1.0.8-2.1.el7
  libXpm.x86_64 0:3.5.12-1.el7                                   libjpeg-turbo.x86_64 0:1.2.90-5.el7
  libpng.x86_64 2:1.5.13-7.el7_2                                 libxcb.x86_64 0:1.12-1.el7
  libzip.x86_64 0:0.10.1-8.el7                                   perl-Compress-Raw-Bzip2.x86_64 0:2.061-3.el7
  perl-Compress-Raw-Zlib.x86_64 1:2.061-4.el7                    perl-DBD-MySQL.x86_64 0:4.023-5.el7
  perl-DBI.x86_64 0:1.627-4.el7                                  perl-Data-Dumper.x86_64 0:2.145-3.el7
  perl-IO-Compress.noarch 0:2.061-2.el7                          perl-Net-Daemon.noarch 0:0.48-5.el7
  perl-PlRPC.noarch 0:0.2020-14.el7                              t1lib.x86_64 0:5.1.2-14.el7

Complete!
```