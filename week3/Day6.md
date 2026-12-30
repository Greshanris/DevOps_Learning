# Week 3 Day 6 Learning

## Install and configure wordpress

1. we can go to this site for installation and configuration of Wordpress [install_and_configure_wordpress](https://ubuntu.com/tutorials/install-and-configure-wordpress) and also could from official ebsite my extracting and unziping wordpress package.
2. Install dependencies such as php and apache2:
```
sudo apt update
sudo apt install apache2 \
                 ghostscript \
                 libapache2-mod-php \
                 mysql-server \
                 php \
                 php-bcmath \
                 php-curl \
                 php-imagick \
                 php-intl \
                 php-json \
                 php-mbstring \
                 php-mysql \
                 php-xml \
                 php-zip
```

![day6_0](Images/day6_0.png)

3. Install Wordpress from the release of WordPress.org rather than APT package in Ubuntu Archive. We will create installation directory and download file from WordPress.org.
   1. `ls /srv/` lists the content of hosted service data

```
sudo mkdir -p /srv/www
sudo chown www-data: /srv/www
curl https://wordpress.org/latest.tar.gz | sudo -u www-data tar zx -C /srv/www
ls /srv/www/wordpress/
```

![day7_5](Images/day7_5.png)

![day7_6](Images/day7_6.png)

4. Create `/etc/apache2/sites-available/wordpress.conf` using `vim /etc/apache2/sites-available/wordpress.conf`.
```
<VirtualHost *:80>
    DocumentRoot /srv/www/wordpress
    <Directory /srv/www/wordpress>
        Options FollowSymLinks
        AllowOverride Limit Options FileInfo
        DirectoryIndex index.php
        Require all granted
    </Directory>
    <Directory /srv/www/wordpress/wp-content>
        Options FollowSymLinks
        Require all granted
    </Directory>
</VirtualHost>
```

5. We could enable the site with the help of
```
sudo a2ensite wordpress
```

6. We could enable URL rewriting with:
```
sudo a2enmod rewrite
```
7. But, still the same website is hosted using `curl localhost`.
8. We could disable the default "It Works" site with:
`sudo a2dissite 000-default`

![day7_8](Images/day7_8.png)
9. Now, another default site does not get displayed.

10. Now, if we go to the vm ip, we should see.

![day7_9](Images/day7_9.png)

11. Now, since the database is not configured. we should not go with it. so to configure database.



### What is wordpress?

WordPress is the most popular open-source blogging system and CMS on the Web. It is based on PHP, and MySQL. Its features can be extended with thousands of free plugins and themes.

