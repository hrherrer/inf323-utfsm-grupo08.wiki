### Configurar NTP Chileno:

Ingresar al archivo */etc/ntp.conf*:
```
sudo vim /etc/ntp.conf
```

Reemplazar los servidores NTP por defecto por los siguientes:
 ```
 server 2.cl.pool.ntp.org iburst
 server 1.south-america.pool.ntp.org iburst
 server 3.south-america.pool.ntp.org iburst
 ```

Por temas de seguridad, también se deben agregar las opciones **noquery kod limited** a la linea restrict, quedando de la siguiente manera:
```
restrict default nomodify notrap nopeer noaquery kod limited
```


Una vez que se guardan los cambios, se debe reiniciar el servicio:
```
systemctl restart ntpd
```

### Cambiar Zona Horaria:

Utilizar el siguiente comando:
```
timedatectl set-timezone America/Santiago
```