https://www.percona.com/doc/percona-server/LATEST/installation/yum_repo.html

```
yum install http://www.percona.com/downloads/percona-release/redhat/0.1-4/percona-release-0.1-4.noarch.rpm
```

```
yum install Percona-Server-server-57
```

```
systemctl start mysqld
systemctl enable mysqld
```

Buscar en `/var/log/mysqld.log` una linea como:

```
2017-10-11T15:26:28.863574Z 1 [Note] A temporary password is generated for root@localhost: Et+Dsmw;2Lny
```

Para obtener la contraseña temporal de root, luego ejecutar:

```
mysql_secure_installation
```

Y seguir los pasos.

Finalmente ejecutar:

```
mysql -u root -p
create user 'opencart'@'localhost' identified by 'password';
create user 'opencart'@'127.0.0.1' identified by 'password';
create database opencart;
grant all on opencart.* to 'opencart' identified by 'password';
```

