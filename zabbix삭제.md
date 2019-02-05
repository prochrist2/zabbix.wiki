1. zabbix 삭제 
# yum remove zabbix zabbix-release zabbix-server zabbix-server-mysql zabbix-web zabbix-web-mysql onapp-zabbix

2. 
# mv /etc/httpd/conf.d/onapp-zabbix.conf /etc/httpd/conf.d/onapp-zabbix.conf.rpmsave
# systemctl restart httpd

3. 
# mysql -u root -h <MYSQL_HOST> -e "drop database zabbix;"
# mysql -u root -h <MYSQL_HOST> -e "drop user 'zabbix'@'<HOST>';"

4.
# mv /etc/zabbix/web/zabbix.conf.php /etc/zabbix/web/zabbix.conf.php.rpmsave