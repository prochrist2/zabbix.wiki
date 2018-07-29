1. yum install -y yhttp://repo.zabbix.com/zabbix/3.5/rhel/7/x86_64/zabbix-release-3.5-1.el7.noarch.rpm

2. yum install -y zabbix-server-mysql zabbix-web-mysql mysql mariadb-server httpd php

3. systemctl start mariadb
   systemctl enable mariadb
   ps -ef | grep mysql

4. mysql_secure_installation

[root@localhost ~]# mysql_secure_installation

NOTE: RUNNING ALL PARTS OF THIS SCRIPT IS RECOMMENDED FOR ALL MariaDB
      SERVERS IN PRODUCTION USE!  PLEASE READ EACH STEP CAREFULLY!

In order to log into MariaDB to secure it, we'll need the current
password for the root user.  If you've just installed MariaDB, and
you haven't set the root password yet, the password will be blank,
so you should just press enter here.

Enter current password for root (enter for none): 패스워드가 없기때문에 엔터

OK, successfully used password, moving on...

Setting the root password ensures that nobody can log into the MariaDB
root user without the proper authorisation.

Set root password? [Y/n] Y   (DB ROOT 패스워드 설정)
New password: 패스워드입력
Re-enter new password: 재확인 패스워드입력
Password updated successfully!
Reloading privilege tables..
 ... Success!



By default, a MariaDB installation has an anonymous user, allowing anyone
to log into MariaDB without having to have a user account created for
them.  This is intended only for testing, and to make the installation
go a bit smoother.  You should remove them before moving into a
production environment.

Remove anonymous users? [Y/n] Y  (익명의 접근을 막을것인지? 보안을 위해 Y 엔터)
 ... Success!

Normally, root should only be allowed to connect from 'localhost'.  This
ensures that someone cannot guess at the root password from the network.

Disallow root login remotely? [Y/n] n (DB ROOT 원격을 막을것인지? n 엔터)

 ... Success!

By default, MariaDB comes with a database named 'test' that anyone can
access.  This is also intended only for testing, and should be removed
before moving into a production environment.

Remove test database and access to it? [Y/n] Y (Test 용으로 생성된 데이터베이스를 삭제할것인가? Y 엔터)

 - Dropping test database...
 ... Success!
 - Removing privileges on test database...
 ... Success!

Reloading the privilege tables will ensure that all changes made so far
will take effect immediately.



Reload privilege tables now? [Y/n] Y (현재 설정한 값을 적용할것인지? 당연히 Y 엔터)

 ... Success!

Cleaning up...

All done!  If you've completed all of the above steps, your MariaDB
installation should now be secure.

Thanks for using MariaDB! (끝)

5. DB접속

[root@localhost ~]# mysql -u root -p
Enter password: 패스워드 입력  



Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 10
Server version: 5.5.52-MariaDB MariaDB Server

Copyright (c) 2000, 2016, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]> create database ZABBIXDB; (데이터베이스 생성)
Query OK, 1 row affected (0.01 sec)

MariaDB [(none)]> grant all privileges on ZABBIXDB.* to zabbix@localhost identified by 'test123';
Query OK, 0 rows affected (0.00 sec)
( grant all privileges on (데이터베이스이름).* to (DB유저)@localhost identified by '(패스워드)'; )


MariaDB [(none)]> flush privileges; (적용)
Query OK, 0 rows affected (0.00 sec)

MariaDB [(none)]> exit
Bye


6. 
[root@localhost ~]# cd /usr/share/doc/zabbix-server-mysql-3.2.4/ (경로이동)



[root@zabbix zabbix-server-mysql-3.2.4]# gunzip create.sql.gz (압축해제)



[root@zabbix zabbix-server-mysql-3.2.4]# ls

AUTHORS  COPYING  ChangeLog  NEWS  README  create.sql (해당파일)



[root@zabbix zabbix-server-mysql-3.2.4]# mysql -u root -p ZABBIXDB < create.sql (ZABBIXDB 데이터베이스에 복원)
Enter password: DB ROOT 패스워드 입력 


7. 
[root@localhost ~]# vi /etc/zabbix/zabbix_server.conf

.

.

#Mandatory: no
#Default:
#TLSKeyFile=
(맨 아래 라인에 추가)


DBHost=localhost
DBName=ZABBIXDB
DBUser=zabbix
DBPassword=test123



:wq (저장)


8. 
[root@localhost ~]# vi /etc/php.ini

(라인위치는 다를수 있습니다.)



    384 max_execution_time = 600  (30 → 600)



    394 max_input_time = 600  (60 → 600)



    405 memory_limit = 256M  (128M → 256M)



    672 post_max_size = 32M  (8M → 32M)



    800 upload_max_filesize = 16M  (2M → 16M)



    878 date.timezone = Asia/Seoul  (앞에 ; 주석제거후 한국시간으로 설정)



:wq (저장)


9. 

[root@localhost ~]#systemctl start zabbix-server

[root@localhost ~]#systemctl enable zabbix-server

Created symlink from /etc/systemd/system/multi-user.target.wants/zabbix-server.service to /usr/lib/systemd/system/zabbix-server.service.



[root@localhost ~]#systemctl start httpd

[root@localhost ~]#systemctl enable httpd

Created symlink from /etc/systemd/system/multi-user.target.wants/httpd.service to /usr/lib/systemd/system/httpd.service.





[root@localhost ~]#ps -ef |grep zabbix (Zabbix 프로세스 확인)
zabbix    13279      1  0 14:13 ?        00:00:00 /usr/sbin/zabbix_server -c /etc/zabbix/zabbix_server.conf
zabbix    13284  13279  0 14:13 ?        00:00:00 /usr/sbin/zabbix_server: configuration syncer [synced configuration in 0.012066 sec, idle 60 sec]
zabbix    13285  13279  0 14:13 ?        00:00:00 /usr/sbin/zabbix_server: db watchdog [synced alerts config in 0.001636 sec, idle 60 sec]
zabbix    13286  13279  0 14:13 ?        00:00:00 /usr/sbin/zabbix_server: poller #1 [got 0 values in 0.000004 sec, idle 5 sec]
zabbix    13287  13279  0 14:13 ?        00:00:00 /usr/sbin/zabbix_server: poller #2 [got 0 values in 0.000005 sec, idle 5 sec]
zabbix    13288  13279  0 14:13 ?        00:00:00 /usr/sbin/zabbix_server: poller #3 [got 0 values in 0.000004 sec, idle 5 sec]
zabbix    13289  13279  0 14:13 ?        00:00:00 /usr/sbin/zabbix_server: poller #4 [got 0 values in 0.000005 sec, idle 5 sec]
zabbix    13293  13279  0 14:13 ?        00:00:00 /usr/sbin/zabbix_server: poller #5 [got 0 values in 0.000004 sec, idle 5 sec]

.

.


[root@localhost ~]#ps -ef |grep httpd (WEB 프로세스 확인)
root      13358      1  0 14:13 ?        00:00:00 /usr/sbin/httpd -DFOREGROUND
apache    13360  13358  0 14:14 ?        00:00:00 /usr/sbin/httpd -DFOREGROUND
apache    13361  13358  0 14:14 ?        00:00:00 /usr/sbin/httpd -DFOREGROUND
apache    13362  13358  0 14:14 ?        00:00:00 /usr/sbin/httpd -DFOREGROUND
apache    13363  13358  0 14:14 ?        00:00:00 /usr/sbin/httpd -DFOREGROUND
apache    13364  13358  0 14:14 ?        00:00:00 /usr/sbin/httpd -DFOREGROUND

10. 
Configure DB Connection

Database port 0
Database name : ZABBIXDB
User : zabbix
Password : test123



Zabbix server details

Host : localhost
Port : 10051
Name : Zabbix monitoring



Zabbix Dashboard
Username : admin
Password : zabbix




grant all privileges on *.* to 'root'@'%' identified by '비밀번호';
flush privileges;
