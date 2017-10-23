https://github.com/hrherrer/inf323-utfsm-grupo08/wiki/Instalaci%C3%B3n-Percona
Excepto por la creación de usuario/db.

https://www.percona.com/doc/percona-xtrabackup/LATEST/howtos/setting_up_replication.html

```
yum install percona-xtrabackup-24
vim /etc/percona-server.conf.d/mysqld.cnf
```

Agregar al final del archivo:
```
server-id=1
log-bin
log-slave-updates
```

```
systemctl restart mysqld
innobackupex --user=root --password="PASSWORD" /root/dbackup
```

Debe recibir un mensaje al final de la forma: `completed OK!` para asegurar que completó.

Dentro de /root/dbackup busque la carpeta y copie su nombre, es un timestamp de la forma: `2017-10-22_21-01-45`

```
innobackupex --user=root --password="PASSWORD" --apply-log /root/dbackup/<timestamp>/
```

Nuevamente espere a recibir `Completed OK!`.

Instalar rsync en ambos servidores.

En Master:
```
rsync -avpP -e ssh /root/dbackup/<timestamp> 10.10.15.207:/root/datadir
```

En Slave:
```
systemctl stop mysqld
mv /var/lib/mysql /root/mysqld_bak
mv /root/datadir/<timestamp>/ /var/lib/mysql
chown mysql:mysql /var/lib/mysql -R
restorecon -Rv /var/lib/mysql
vim /etc/percona-server.conf.d/mysqld.cnf
```

Agregar: `server-id=2` al final del archivo.

En Master:

```
mysql -u root -p
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'10.10.15.207' IDENTIFIED BY 'SLAVE_PASS';

firewall-cmd --zone=private --permanent --add-port=3306/tcp
```

En Slave:
```
firewall-cmd --permanent --add-port=3306/tcp
systemctl restart mysqld
cat /var/lib/mysql/xtrabackup_binlog_info # copiar output
mysql -u root -p
```

```
mysql> CHANGE MASTER TO
       MASTER_HOST='10.10.15.250',
       MASTER_USER='repl',
       MASTER_PASSWORD='PASSWORD',
       MASTER_LOG_FILE='PRIMERA PARTE OUTPUT',
       MASTER_LOG_POS=SEGUNDA PARTE OUTPUT;

mysql> START SLAVE;
```
