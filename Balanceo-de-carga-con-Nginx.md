# Métodos de balanceo
- **Round-robin**: Distribuye las peticiones de manera equitativa (con la configuración por defecto, es decir pesos igual a 1), es decir, uno a uno. Va rotando los hosts a los que se les hace la consulta. No permite persistencia de sesiones.
- **Least Connections**: La solicitud es enviada al servidor con la menor cantidad de conexiones activas. No permite persistencia de sesiones.
- **Hash**: El servidor al cual enviar la solicitud está determinado por una llave definida por el cliente.
- **Ip hash**: El servidor al cual enviar la solicitud está determinado por la ip del cliente. Para calcular el Hash se utilizan los primeros 3 octetos de Ipv4 o la Ipv6 completa. Se garantiza que un cliente siempre acceda al mismo servidor, por lo que la sesión es persistente.

fuente: [https://www.nginx.com/resources/admin-guide/load-balancer/](https://www.nginx.com/resources/admin-guide/load-balancer/)