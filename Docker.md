[Guía general de Docker](https://docs.docker.com/kitematic/userguide/)

[Comandos útiles de Docker](https://danielcastanera.com/comandos-utiles-en-docker/)
https://www.returngis.net/2019/02/gestionar-los-datos-de-tus-contenedores-de-docker/

Reiniciar el servicio de Docker

`docker-machine restart`

Listas contenedores en Dockr

`docker ps`

Acceder a un contenedor, en el ejemplo, el nombre del contenedor es "Odoo"

docker exec -it odoo /bin/bash

Restaurar instancia de Docker contenedor "Redmine"

`docker restart redmine`

[Restaurar los servicios Apache](https://stackoverflow.com/questions/31240965/how-to-restart-redmine)

`service httpd restart`

Para abrir un archivo, por ejemplo: "appveyor.yml": 

cat -n appveyor.yml