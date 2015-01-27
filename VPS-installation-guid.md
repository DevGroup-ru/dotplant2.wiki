Here I assume that we have ubuntu 14.04 box with 512Mb RAM

```bash
# generate locales
locale-gen ru_RU.UTF-8
locale-gen en_US.UTF-8

# update system and install required packages
apt-get update ; apt-get safe-upgrade
apt-get install nginx php5-fpm php5-gd php5-mcrypt php5-json mysql-server php5-mysql mc htop iotop bmon php5-cli git php5-memcached memcached php5-curl php5-intl
php5enmod mcrypt

# edit /etc/memcached.conf for memory
nano /etc/memcached.conf
# add user
adduser user
# edit cron
su - user -c 'crontab -e'
# add here that line w/o hash sign (#)
# * * * * * /home/user/dotplant2/appliaction/yii background/tasks

# let's grab our cms
su - user -c 'git clone https://github.com/DevGroup-ru/dotplant2.git /home/user/dotplant2'
# place oauth credentials from github in ~user/.composer/auth.json

# configure nginx vhost like this
server {
    listen 80;

    root /home/user/dotplant2/application/web;
    index index.php;

    server_name example.ru;

    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
    location ~ \.php$ {
        try_files $uri =404;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        # NOTE: You should have "cgi.fix_pathinfo = 0;" in php.ini
        fastcgi_pass unix:/var/run/php5-fpm.sock;
        fastcgi_index index.php;
        include fastcgi_params;
    }

    # deny access to .htaccess files, if Apache's document root
    # concurs with nginx's one
    location ~ /\.ht {
       deny all;
    }
}

# configure php5-fpm
echo -e "[www]\nphp_admin_value[cgi.fix_pathinfo]=0" > /etc/php5/fpm/pool.d/www_nginx.conf

# launch installer
su - user -c 'cd ~/dotplant2/application && php install.php'
```