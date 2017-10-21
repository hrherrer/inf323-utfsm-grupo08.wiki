# Instalación de PHP-FPM

En primer lugar, se debe agregar el repositorio de IUS ejecutando el siguiente comando:
```
sudo yum install https://centos7.iuscommunity.org/ius-release.rpm
```

Luego, para instalar PHP-FPM utilizando el repositorio IUS, se ejecuta el siguiente comando:
```
sudo yum install --disablerepo=* --enablerepo=ius install php-fpm
```

# Conceptos

##### Definición de _listen_ y diferencia entre user _Unix socket_ o _TCP socket_
Respuesta: <Completar>

##### Definición de _Usuario_ y _Grupo_
- Usuario (user): <Completar>
- Grupo (group): <Completar>

##### Definición y aspectos para calcular valores de las siguientes variables:
- pm.max_children:
- pm.start_servers
- pm.min_spare_servers
- pm.max_spare_servers
- pm.max_requests

##### Explicar definición y en que casos se usaría _Slowlog_
Respuesta: <Completar>