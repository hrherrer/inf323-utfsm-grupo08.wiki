```
#/etc/nginx/conf.d/default.conf
server {
    listen       80;
    server_name  grupo08.mosorio.me localhost;

    location / {
        root   /srv/www/test;
        index  index.html;
    }
}
```

```
mkdir -p /srv/www/test
cd /srv/www/test
echo "<h1>Hello, world</h1>" > index.html
cd /srv
chown nginx:nginx /srv/www -R
semanage fcontext -a -t httpd_sys_content_t "/srv/www(/.*)?"
restorecon -Rv /srv/www
cd /srv
chmod o-rwx www/ -R
```

Probar con:
```
curl -H "Host: grupo08.mosorio.me" localhost
```