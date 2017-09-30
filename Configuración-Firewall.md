### Instalación de FirewallD

En primer lugar, si no está instalado *firewalld*, ejecutar el siguiente comando:

```
yum install firewalld
```

### Creación y configuración de zonas

Para crear una zona, se ejecuta el siguiente comando:

```
sudo firewall-cmd --permanent --new-zone=<Nombre_de_la_nueva_zona>
```

Y para asignar servicios a una zona especifica:

```
sudo firewall-cmd --zone=<Nombre_de_la_zona> --permanent --add-service=<ssh/http/https/...>
```

Luego, para asignar puertos, ya sea TCP o UDP:

```
sudo firewall-cmd --zone=public --permanent --add-port=<Numero_puerto>/<tcp/udp>
```

### Asignación de zonas

Para finalizar, se deben configurar las interfaces de red para que automáticamente seleccionen las zonas correctas. Para esto se modifican los archivos del directorio `/etc/sysconfig/network-scripts/`.

Al archivo de configuración de la interfaz deseada se le debe agregar el parámetro `zone=`, indicando el nombre de la zona. Por ejemplo:

```
...
zone=public
```
