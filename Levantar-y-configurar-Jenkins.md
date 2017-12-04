# Levantando Jenkins
Para correr Jenkins se debe ejecutar el siguiente comando:
```
docker run -d -u root --name jenkins \
    -p 8080:8080 -p 50000:50000 \
    -v /root/jenkins:/var/jenkins_home \
    jenkins:1.651.1-alpine
```

Finalmente, para acceder se debe ingresar al puerto `8080` de la máquina.