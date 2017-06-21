Install Apache, mysql and php:

```
$ yum install httpd mysql-server php php-mysql
$ service httpd start
$ service mysql start
```

Make sure services are started on boot:

```
$ sudo chkconfig mysqld on
$ sudo chkconfig httpd on
$ sudo chkconfig --list | grep "mysqld\|httpd"
```

Create database:

```
$ mysqladmin -uroot create blog
$ mysql_secure_installation
Enter current password for root: Press return for none
Change Root Password: Y
New Password: Enter your new password
Remove anonymous user: Y
Disallow root login remotely: Y
Remove test database and access to it: Y
Reload privilege tables now: Y
```

Install wordpress:

```
$ cd /var/www/html
$ sudo wget http://wordpress.org/latest.tar.gz
$ sudo tar -xzvf latest.tar.gz
$ sudo mv wordpress blog
$ cd blog
$ sudo mv wp-config-sample.php wp-config.php
$ sudo vi wp-config.php
```

Edit `wp-config.php` with the credentials:

```
define('DB_NAME', 'blog');
define('DB_USER', 'root');
define('DB_PASSWORD', 'PASSWORD');
define('DB_HOST', 'localhost');
```

Reload apache (` $ sudo service httpd reload`) and the blog should be now accesible at `http://ec2-host/blog`.