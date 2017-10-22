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
- Usuario (user): Corresponde al usuario UNIX de los procesos FPM.
- Grupo (group): Corresponde al grupo UNIX de los procesos FPM

##### Definición y aspectos para calcular valores de las siguientes variables:
- pm.max_children: 
    - Cuando pm es estático: Corresponde al número de procesos a ser creados.
    - Cuando pm es dinámico: Corresponde al número máximo de procesos a ser creados
- pm.start_servers: Corresponde al número de procesos a ser creados al inicio.
- pm.min_spare_servers: Corresponde al número mínimo de procesos libres en el servidor. (Válido solo cuando pm es dinámico)
- pm.max_spare_servers: Corresponde al número máximo de procesos libres en el servidor. (Válido solo cuando pm es dinámico)
- pm.max_requests: 

##### Explicar definición y en que casos se usaría _Slowlog_
Respuesta: <Completar>