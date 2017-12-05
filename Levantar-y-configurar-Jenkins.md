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