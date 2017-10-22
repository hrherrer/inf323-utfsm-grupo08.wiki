```
yum install git -y
git clone https://github.com/opencart/opencart.git
cd opencart

# https://github.com/opencart/opencart/blob/master/install.txt
cp -r upload /srv/www/opencart
mv config-dist.php config.php
cd admin
mv config-dist.php config.php

yum install yum install php71u-json php71u-mysqlnd php71u-gd -y
systemctl restart php-fpm
http://grupo08.mosorio.me/install/index.php

# Seguir el instalador
rm -rf /srv/www/opencart/install/

setsebool -P httpd_unified 1
cd /srv/www/opencart
find . -type f -exec chmod 640 {} \;
find . -type d -exec chmod 750 {} \;
```
