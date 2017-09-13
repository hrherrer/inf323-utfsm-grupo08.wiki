Chequear discos actuales:

```
lsblk
```

Este este caso el disco es `/dev/sdb`.

Formatear disco con XFS:

```
mkfs.xfs /dev/sdb
```
Si se requiere chequear formato de discos, usar:

```
fsck -N /dev/sdb
```

Ahora podemos montar el disco en la partición `/srv`

```
mount /dev/sdb /srv
```

Para resistir reboot, usamos `/etc/fstab`, donde agregamos una linea:

```
/dev/sdb /srv xfs defaults 0 0
```

Montando el disco en `/srv`, con formato xfs, opciones default.