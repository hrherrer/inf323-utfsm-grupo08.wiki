# Configuración de Ansible

En primer lugar, se instala el repositorio EPEL de CentOS 7:
```
sudo yum install epel-release
```

Luego, se procede a instalar _Ansible_:
```
sudo yum install ansible
```

Una vez instalado, configuramos los servidores que se quieren configurar modificando el archivo `/etc/ansible/hosts`. Se deben agregar las siguientes lineas:
```
[servers]
host1 ansible_ssh_host=10.10.15.207
```