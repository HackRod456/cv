# Arquitectura General

![image (3).png](.attachments.575/image%20%283%29.png)

Portainer gestiona los contenedores de Nextcloud, Code Server y n8n.

Coolify redirige sus puertos al 443 (https), permitiendo el acceso por [https://ejemplo.server.arpa](https://servicio.server.arpa), nombre asignado por el propio servidor que también es un servidor DNS.

Decidí crear el servidor como DNS para poder empezar, configurando los equipos de la red local para que tuvieran este servidor como DNS para poder acceder a los enlaces.