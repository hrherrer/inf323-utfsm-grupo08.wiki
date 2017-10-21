# Configuración del Serverblock en Nginx

Se debe modificar el archivo de configuración `/etc/nginx/conf.d/default.conf` para que quede de la siguiente manera:
```
server {
    listen       80;
    server_name  grupo08.mosorio.me localhost;

    root /srv/www/opencart;

    location / {
        root   /srv/www/opencart;
        index  index.php index.html index.htm;
    }

    location ~ \.php$ {
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
        fastcgi_pass 127.0.0.1:9000;
    }
}
```

Luego se configura `PHP-fpm`. Se deben cambiar los valores del archivo `/etc/php-fpm.d/www.conf` de la siguiente forma:
```
user = nginx
group = nginx

listen.owner = nginx
listen.group = nginx

listen = 127.0.0.1:9000
listen.allowed_clients = 127.0.0.1
```