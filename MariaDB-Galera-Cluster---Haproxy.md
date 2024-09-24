# Configure MariaDB with Galera(3 nodes)
## On All nodes
```
sudo apt install mariadb mariadb
sudo systemctl start mariadb
sudo mysql_secure_installation # Make sure to use the same password, and allow remote root connections.
sudo systemctl stop mariadb
```

## Refrences
https://www.tecmint.com/install-wordpress-on-rocky-linux/

https://www.linode.com/docs/guides/how-to-set-up-mariadb-galera-clusters-on-ubuntu-2204/
```
sudo dnf install epel-release -y
sudo dnf module reset php
sudo dnf module install php:8.2 -y
sudo dnf install php-gd php-soap php-intl php-mysqlnd php-pdo php-pecl-zip php-fpm php-opcache php-curl php-zip php-xmlrpc wget
sudo systemctl restart httpd
```
```
wget https://wordpress.org/latest.tar.gz -O wordpress.tar.gz
tar -xvf wordpress.tar.gz
sudo cp -R wordpress /var/www/html/
sudo chown -R apache:apache /var/www/html/wordpress
sudo chmod -R 775 /var/www/html/wordpress
sudo semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/html/wordpress(/.*)?"
sudo setsebool -P httpd_can_network_connect=1
sudo restorecon -Rv /var/www/html/wordpress
```

```
define( 'DB_NAME', 'wordpress_db' );

/** Database username */
define( 'DB_USER', 'wordpress_user' );

/** Database password */
define( 'DB_PASSWORD', 'wordpressSEC440' );

/** Database hostname */
define( 'DB_HOST', '10.0.6.10' );

/** Database charset to use in creating database tables. */
define( 'DB_CHARSET', 'utf8' );

/** The database collate type. Don't change this if in doubt. */
define( 'DB_COLLATE', '' );
```
```
curl -sS https://downloads.mariadb.com/MariaDB/mariadb_repo_setup | sudo bash
sudo dnf install mariadb-client
sudo systemctl restart httpd
```