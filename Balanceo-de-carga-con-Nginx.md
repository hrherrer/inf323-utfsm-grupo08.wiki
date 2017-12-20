# Métodos de balanceo
- **Round-robin**: Distribuye las peticiones de manera equitativa (con la configuración por defecto de pesos igual a 1), es decir, uno a uno. Va rotando los hosts a los que se les hace la consulta. No permite persistencia de sesiones.
- **Least Connections**: La solicitud es enviada al servidor con la menor cantidad de conexiones activas. No permite persistencia de sesiones.
- **Hash**: El servidor al cual enviar la solicitud está determinado por una llave definida por el cliente.
- **Ip hash**: El servidor al cual enviar la solicitud está determinado por la ip del cliente. Para calcular el Hash se utilizan los primeros 3 octetos de Ipv4 o la Ipv6 completa. Se garantiza que un cliente siempre acceda al mismo servidor, por lo que la sesión es persistente.

fuente: [https://www.nginx.com/resources/admin-guide/load-balancer/](https://www.nginx.com/resources/admin-guide/load-balancer/)

Configurar de la siguiente forma el upstream anteriormente diseñado para Django local:

```
upstream django {
  ip_hash;
  server 127.0.0.1:8000    max_fails=3 fail_timeout=5;
  server 10.10.15.207:8000 max_fails=5 fail_timeout=10;
}
```

Lo cual seleccionará uno de los dos servidores basado en el algoritmo ip_hash. Para el servidor interno se requieren menos fails y menos tiempo esperado de comunicación que para el externo. No se configura slow_start ya que es incompatible con slow_start.