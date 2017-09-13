Crearemos el repositorio de nginx oficial, creamos el archivo `/etc/yum.repos.d/nginx.repo`, con el contenido:

```
[nginx]
name=nginx repo
baseurl=http://nginx.org/packages/centos/$releasever/$basearch/
gpgcheck=0
enabled=1
```

En caso de tener epel instalado, deshabilitarlo para asegurar la instalación del repo oficial de NGINX.

Para instalar NGINX:

```
yum install nginx
```

Iniciar y activar NGINX:

```
systemctl start nginx
systemctl enable nginx
```