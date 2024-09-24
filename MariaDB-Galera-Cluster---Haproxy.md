```
sudo cp -R wordpress /var/www/html/
sudo chown -R apache:apache /var/www/html/wordpress
sudo chmod -R 775 /var/www/html/wordpress
sudo semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/html/wordpress(/.*)?"
sudo restorecon -Rv /var/www/html/wordpress
sudo setsebool -P httpd_can_network_connect=1
```
```
sudo dnf install epel-release -y
sudo dnf module reset php
sudo dnf module install php:8.2 -y
sudo dnf install php-gd php-soap php-intl php-mysqlnd php-pdo php-pecl-zip php-fpm php-opcache php-curl php-zip php-xmlrpc wget
sudo systemctl restart httpd
```