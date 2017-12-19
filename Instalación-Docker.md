### Pasos previos

Antes de instalar Docker, es necesario instalar los siguientes paquetes:
```
sudo yum install -y yum-utils device-mapper-persistent-data lvm2
```

El siguiente paso es seleccionar el repositorio con la versión estable de Docker:
```
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
```

### Instalación

Ejecutar el siguiente comando para instalar Docker:
```
sudo yum install docker-ce
```

Luego, por razones de rendimiento, se debe definir el *storage driver* a overlay. Para hacer esto se debe crear el archivo `daemon.json` en el directorio `/etc/docker/`, el cual debe contener lo siguiente:
```
{
  "storage-driver": "overlay2",
  "storage-opts": [
    "overlay2.override_kernel_check=true"
  ]
}
```