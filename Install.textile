-----------------------------------------------------------------------------------
Basic package install
-----------------------------------------------------------------------------------
# yum install net-tools
# yum install wget

-----------------------------------------------------------------------------------
ntp install
-----------------------------------------------------------------------------------
# yum install ntp

# vi /etc/ntp.conf
server 0.asia.pool.ntp.org iburst
server 1.asia.pool.ntp.org iburst
server 2.asia.pool.ntp.org iburst
server 3.asia.pool.ntp.org iburst

# systemctl enable ntpd
# systemctl start ntpd

# ntpq -p

-----------------------------------------------------------------------------------
PostgreSQL install
-----------------------------------------------------------------------------------
# yum install epel-release.noarch
# yum install https://download.postgresql.org/pub/repos/yum/9.6/redhat/rhel-7-x86_64/pgdg-centos96-9.6-3.noarch.rpm

# yum repolist
# yum install postgresql96-server
# yum install postgresql96-devel
# yum install postgresql96-contrib

# cd /
# mkdir pgsql
# cp /etc/skel/\.b* /pgsql
# chown -R postgres:postgres /pgsql
# usermod postgres -d /pgsql

# su - postgres
# mkdir data log
# vi .bash_profile
PATH=$PATH:$HOME/.local/bin:$HOME/bin:/usr/pgsql-9.6/bin
PGDATA=/pgsql/data
export PGDATA
# . ./.bash_profile

# initdb -D /pgsql/data
# pg_ctl start
# psql -U postgres
# create role zabbix login encrypted password ‘zabbix’ noinherit valid until ‘infinity’;
# \dg
# create database zabbix owner zabbix;
# \l
# \q

# vi /pgsql/data/pg_hba.conf
local postgres postgres trust
local zabbix zabbix md5
# pg_ctl stop
# pg_ctl start

-----------------------------------------------------------------------------------
Zabbix install
-----------------------------------------------------------------------------------
# su -
# yum install OpenIPMI
# yum install fping
# yum install libcurl
# yum install net-snmp
# rpm -ivh http://repo.zabbix.com/zabbix/3.2/rhel/7/x86_64/zabbix-release-3.2-1.el7.noarch.rpm
# yum install zabbix-server-pgsql
# yum install zabbix-get
# yum install zabbix-agent
# yum install zabbix-sender

# zcat /usr/share/doc/zabbix-server-pgsql-3.2.*/create.sql.gz | psql -U zabbix zabbix
# yum list installed | grep zabbix

# vi /etc/zabbix/zabbix_server.conf
DBHost=localhost
DBName=zabbix
DBUser=zabbix
DBPassword=zabbix
User=zabbix

# sestatus
# setenforce 0
# vi /etc/sysconfig/selinux
SELINUX=permissive
# sestatus

# systemctl stop firewalld
# systemctl disable firewalld

# systemctl start zabbix-server
# tail -100f /var/log/zabbix/zabbix_server.log
# netstat -antp | grep zabbix

# yum install httpd
# rpm -ivh http://rpms.famillecollet.com/enterprise/remi-release-7.rpm
# yum install php php-pgsql php-devel
# yum install php-gd php-imap php-ldap php-mbstring
# yum install php-odbc php-pear php-xml php-xmlrpc
# yum install php-pecl-apc php-bcmath
# yum install libjpeg* libpng* freetype* gd-*

# cd /etc/httpd/conf
# vi httpd.conf
ServerName localhost
# systemctl start httpd
# rpm -ivh http://repo.zabbix.com/zabbix/3.2/rhel/7/x86_64/zabbix-release-3.2-1.el7.noarch.rpm
# yum install zabbix-web-pgsql
# vi /etc/httpd/conf.d/zabbix.conf
php_value date.timezone Asia/Seoul

# cd ~conuser
# wget https://github.com/engyjoon/zabbix-basic/raw/master/NanumGothic.ttf -O /usr/share/fonts/NanumGothic.ttf
# mv /usr/share/fonts/dejavu/DejaVuSans.ttf /usr/share/fonts/dejavu/DejaVuSans.ttf.org
# cp NanumGothic.ttf /usr/share/fonts/dejavu/DejaVuSans.ttf
# mv /usr/share/zabbix/fonts/graphfont.ttf /usr/share/zabbix/fonts/graphfont.ttf.org
# cp NanumGothic.ttf /usr/share/zabbix/fonts/graphfont.ttf
# systemctl restart httpd

-----------------------------------------------------------------------------------
Zabbix agent install (host-01)
-----------------------------------------------------------------------------------
# vi /etc/zabbix/zabbix_agentd.conf
Server=127.0.0.1
ServerActive=127.0.0.1
Hostname=host-01
# systemctl restart zabbix-agent

-----------------------------------------------------------------------------------
Zabbix agent install (host-02)
-----------------------------------------------------------------------------------
# rpm -ivh http://repo.zabbix.com/zabbix/3.2/rhel/7/x86_64/zabbix-release-3.2-1.el7.noarch.rpm
# yum install zabbix-agent
# vi /etc/zabbix/zabbix_agentd.conf
Server=192.168.56.11
ServerActive=192.168.56.11
Hostname=host-02
# firewall-cmd --permanent --zone=public --add-port=10050/tcp
# firewall-cmd --permanent --zone=public --add-port=161/udp
# firewall-cmd --reload
# firewall-cmd --list-all

-----------------------------------------------------------------------------------
Zabbix web setting
-----------------------------------------------------------------------------------
http://192.168.56.11/zabbix
① Check of pre-requisites
② Configure DB connection
Password : zabbix
③ Zabbix server details
Name : Zabbix
④ Pre-installation summary
⑤ Login
Username : Admin
Password : zabbix
