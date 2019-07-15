Instalar Plesk desde SSH centOS

`sh <(curl https://autoinstall.plesk.com/plesk-installer || wget -O - https://autoinstall.plesk.com/plesk-installer)`

Abrir puertos: 

`wget https://support.plesk.com/hc/en-us/article_attachments/360017905094/remotemysql.zip`

`unzip remotemysql.zip`

`chmod +x remotemysql.sh`

`./remotemysql.sh`

Comprobar si el puerto está abierto a través de telnet: 

`$ telnet XX.XXX.XX.XX 3306 (Puerto)`

Más info: https://support.plesk.com/hc/en-us/articles/213904365-How-to-enable-remote-access-to-MySQL-service-on-Plesk-server

![Plesk](https://www.enriqueruiz.es/wp-content/mceclip0.png)

Directivas Apache: Apache Mod_RewriteColocaremos la siguiente línea en la casilla:rewrite ^/$ https://midominio.com:8443/ permanent;Fuente: Plesk

![Directiva Apache](https://www.enriqueruiz.es/wp-content/mceclip2.png)

Fuente: [Plesk](https://support.plesk.com/hc/en-us/articles/115000522834-How-to-enable-Apache-or-Nginx-rewrite-rules-in-Plesk)

[Reparar Plesk](https://docs.plesk.com/en-US/12.5/administrator-guide/plesk-administration/plesk-repair-utility.74649/)

Repositorio para tener listado de aplicaciones en Plesk o Cpanel => [Installatron](https://installatron.com/plugin)

[Cron de Plesk](https://talk.plesk.com/threads/set-default-php-version-for-command-line.345940/)