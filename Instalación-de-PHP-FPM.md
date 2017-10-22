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
- **pm.max_children**: 
    - Cuando pm es estático: Corresponde al número de procesos a ser creados.
    - Cuando pm es dinámico: Corresponde al número máximo de procesos a ser creados
    
  Puede ser calculada en base a la memoria RAM que posee el sistema. Si por ejemplo cada proceso hijo ocupa 85MB de RAM y nuestro sistema posee 8 gb, podriamos tener hasta un máximo de 72 procesos (6144MB/85MB = 72), entonces un valor adecuado podría ser pm.max_children = 70
- **pm.start_servers**: Corresponde al número de procesos a ser creados al inicio.
  
- **pm.min_spare_servers**: Corresponde al número mínimo de procesos libres en el servidor. (Válido solo cuando pm es dinámico)
- **pm.max_spare_servers**: Corresponde al número máximo de procesos libres en el servidor. (Válido solo cuando pm es dinámico)
  Se recomienda definir los últimos 3 valores como 1/3 del valor de pm.max_children.
- **pm.max_requests**: El número de solicitudes que debe ejecutar cada proceso antes de reaparecer.
  Se recomienda definir números altos. Por ejemplo, 200.

##### Explicar definición y en que casos se usaría _Slowlog_
- Es un archivo que registra las peticiones que se ejecutan lentamente. Es de utilidad para identificar scripts de ejecución lenta y/o detectar cuellos de botella. Va acompañado del valor _request_slowlog_timeout_, el cual define el tiempo que debe demorar una solicitud para ser registrada en el _slowlog_.