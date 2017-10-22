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

Luego, se configura el nombre de usuario con el cual se accederá a los hosts del grupo _servers_. Se crea el siguiente directorio:
```
sudo mkdir /etc/ansible/group_vars
```
Y luego se crea el archivo `servers`:
```
vim /etc/ansible/group_vars/servers
```
Y se rellena con lo siguiente:
```
---
ansible_ssh_user: root
```

Para comprobar la conexión, se puede ejecutar el siguiente comando:
```
ansible -m ping all
```

# configuración del Playbook
Para realizar al configuración se debe utilizar la estructura definida en el siguiente enlace:

- [Playbooks Best Practices](http://docs.ansible.com/ansible/latest/playbooks_best_practices.html)