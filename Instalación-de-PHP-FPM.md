# Instalación de PHP-FPM

En primer lugar, se debe agregar el repositorio de IUS ejecutando el siguiente comando:
```
sudo yum install https://centos7.iuscommunity.org/ius-release.rpm
```

Luego, para instalar PHP-FPM utilizando el repositorio IUS, se ejecuta el siguiente comando:
```
sudo yum install --disablerepo=* --enablerepo=ius install php-fpm
```