# Levantando Jenkins
Para correr Jenkins se debe ejecutar el siguiente comando:
```
docker run -d -u root --name jenkins \
    -p 8080:8080 -p 50000:50000 \
    -v /root/jenkins:/var/jenkins_home \
    jenkins
```

Finalmente, para acceder se debe ingresar al puerto `8080` de la máquina.


# Configuración de Docker Agent

## Plugins
Instalar los siguientes plugins:
- Docker plugin
- Git plugin
## Configuración
- Seleccionar **Manage Jenkins**
- Seleccionar **Configure System**
- Al final de la página, seleccionar **Add new cloud** y elegir **Docker**
- Escribir **docker-agent** en el nombre
- Escribir **tcp://172.17.0.1:2375** en Docker Host URI

Luego hacer clic en el dropdown **Add Docker Template** y seleccionar **Docker template**. Luego:
- En **Docker Image** escribir: **benhall/dind-jenkins-agent**
- En **Labels** escribir: **docker-agent**
- Dentro de **Launch Method** añadir las credenciales de jenkins:
    - Username: **jenkins**
    - Password: **jenkins**
- Hacer clic en **Container Settings** y hacer lo siguiente:
    - En **Volumes** escribir: **/var/run/docker.sock:/var/run/docker.sock**
    - En **Port Bindings** escribir: **32770:22**
- Guardar la configuración

## Habilitar puertos
Para habilitar los puertos usados en el paso anterior, se debe ejecutar el siguiente comando:
```
firewall-cmd --add-port=32770/tcp --add-port=2375/tcp --permanent
```

Finalmente, reiniciar el servicio:
```
systemctl restart firewalld
```

# Configurar imagen de Django
- Ir al Dashboard de Jenkins y hacer clic en **Create new jobs**. Elegir un nombre y marcar la opción **Freestyle project**
- Asegurarse de que la opción **Restrict where this project can be run** esté marcada y en **Label expression** escribir: **docker-agent**
- Seleccionar el tipo de repositorio **git** y escribir la url del repo:
    ```
    https://github.com/hrherrer/inf323-utfsm-grupo08
    ```
- Hacer clic en el dropdown **Add build step** y seleccionar **Execute Shell*. En el campo de texto escribir:
    ```
    ls
    docker info
    docker build -t hernanherreros/django-inf323-utfsm-grupo08:${BUILD_NUMBER} .
    docker tag hernanherreros/django-inf323-utfsm-grupo08:${BUILD_NUMBER} hernanherreros/django-inf323-utfsm-
    grupo08:latest
    docker images
    ```
- Guardar los cambios.

Finalmente, en el dashboard de la tarea (*job*) hacer clic en **Build now**