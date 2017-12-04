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
- Escribir **unix:///var/run/docker.sock** en Docker Host URI

