Cambio de Permisos de forma recursiva

[Cambiar permisos chwn](https://www.hostinger.es/tutoriales/cambiar-permisos-y-propietarios-linux-linea-de-comandos/)

(Usuario)
`chown odoo sale_manager_own_clients -R`

(Grupo)
`chown :odoo sale_manager_own_clients -R`

Más info aquí: https://www.hostinger.es/tutoriales/cambiar-permisos-y-propietarios-linux-linea-de-comandos/
https://webinoly.com/tutorial/ubuntu-user-port-ssh/

## Buscar palabras en directorio

`grep -r "Creado por"`

Si no estás seguro del nombre del archivo o quieres buscar por un resultado parcial del nombre, puedes utilizar el siguiente patrón comodín:

`find . -name "myFile*"`

Esto mostrará los archivos que contengan la palabra "database", pero no mostrará la lista de la línea que lo contiene.

`grep -l "database" *`

[Más comandos SSH](https://fortinux.gitbooks.io/humble_tips/content/usando_la_linea_de_comandos/tutorial_usar_grep_para_buscar_texto_dentro_de_archivos_en_gnulinux.html)
[Buscar dentro de los archivos](https://www.siteground.es/tutoriales/ssh/buscar-archivos-carpetas/)

## Comprobar puertos por Telnet

`telnet 192.168.0.10 25`

service ssh restart

Si usan Arch sería:

`systemctl restart sshd`

**Saber tamaño de directorios**

`du -sh *`

Si quisiéramos ver los archivos desde el más pesado al más liviano (ordenados):

`$  du -cs * | sort -nr`

Si por ejemplo, quisiéramos ver los 3 archivos y carpetas más pesados:

`$ du -csh * | sort -nr | head -3`

Cuando deseen conectarse por un puerto diferente al 22 recuerden, deben agregar -p $PUERTO en la línea de conexión, algo así:

`ssh usuario@servidor -p 9122`

[Comprobar online puertos de un servidor](https://hidemyna.me/es/ports/)

`ssh -ppuerto root@ip `

[Más información para comprobar puertos](https://donwebayuda.com/como-me-conecto-por-acceso-remoto-via-ssh-desde-mi-pc-windows/)

[Conexión remota por SSH](https://humitos.wordpress.com/2007/10/01/conexion-remota-por-ssh/)

## Configurar SSH por otro puerto y NO por el 22
> Todo esto tienen que hacerlo con privilegios administrativos… bien sea como root, o usando sudo.

### 1. Debemos obviamente tener SSH instalado en nuestro servidor (paquete openssh-server)

### 2. Editemos el archivo /etc/ssh/sshd_config

Para esto en una terminal (como root) ponemos:
 
`nano /etc/ssh/sshd_config`

Ahí entre las primeras líneas vemos una que dice:

`Port 22`

Le cambiamos el 22 por otro número, que sería el nuevo puerto, en este ejemplo dijimos que usaríamos el 9122, por lo que la línea nos quedaría:

`Port 9122`

### 3. Ahora reiniciamos SSH para que lea la nueva configuración

`/etc/init.d/ssh restart`

Esto en caso que usen Debian, Ubuntu, SolusOS, Mint. Si usan Arch sería:

`/etc/rc.d/ssh restart`

Y listo, ya tendrán SSH por otro puerto (9122 según el ejemplo que hemos usado acá)

# ssh
Cambiar permisos de usuario a través de SSH

Reiniciar el servidor

service ssh restart


Como saber la versión de Python

´/usr/bin/python -V´

https://linuxconfig.org/check-python-version

`sudo systemctl restart `

[Abrir archivo desde terminal](https://computernewage.com/2013/05/14/como-leer-archivos-de-texto-desde-la-terminal-de-linux/)

`/etc/init.d/httpd start`


Los servicios más comunes son: Apache, MySQL, correo, FTP y DNS.

Para interactuar con ellos, podemos hacerlo a través del argumento service:

`service httpd start`

o directamente con su archivo init.d en el servidor

`/etc/init.d/httpd start`

Ambas opciones se utilizan de la misma forma y devuelven el mismo resultado. Por lo que se reduce a una cuestión de preferencia elegir cual utilizar.

https://principiantedelinux.wordpress.com/2011/06/29/como-se-que-version-de-python-estoy-usando/

El comando du nos da la posibilidad de saber lo que pesan nuestras carpetas y ficheros.

`du`

El comando du, Disk Usage, nos muestra el espacio que ocupan todos los directorios a partir del directorio actual. El numero de la primera columna es el espacio ocupado por el directorio y esta expresado en kb.

du archivo nos dice cuanto ocupa el archivo.
du -s nos muestra únicamente el total.
du -a muestra lo que ocupan los archivos, ademas de los directorios.
du -h hace el listado, indicando la unidad (human readable).
du -sh /home/linux Cuanto pesa el directorio /home/linux
Otro comando muy recomendado es df para saber el espacio en disco.

Para ver el espacio disponible de disco se usa el comando df

`df -h`

Para saber mas:

`man df`
`man du`

Ver tamaño de carpetas:

`$ du -hs * | sort -nr | head -5`

[Cambiar la clave SSH root de linux](https://www.neoguias.com/cambiar-la-contrasena-en-linux-por-medio-de-ssh/)

`passwd`

Escuchar puertos de un servidor

`netstat –tulpn | grep LISTEN`

`lsof -i -P -n`

[Más información](https://maslinux.es/3-maneras-de-comprobar-los-puertos-abiertos-en-gnulinux-con-los-respectivos-procesos-de-servicio/)

Actualizar centOS

sh <(curl https://autoinstall.plesk.com/plesk-installer || wget -O - https://autoinstall.plesk.com/plesk-installer)

## Copia recursiva

`‘cp’ -rf  /mnt/extra-addons/  /usr/lib/python2.7/dist-packages/odoo/addons/`

`plesk repair all domain.com`

`plesk repair all domain.com -verbose -y`

`plesk repair all domain.com -verbose -n`

Cambiar permisos en archivos

`find . -type d -exec chmod -R 0755 {} \;`

Cambiar permisos en archivos

`find . -type f -exec chmod -R 0644 {} \;`

[Crear carpeta](rmdir NombreDelFichero/)

`mkdir myDirectory`

Copiar archivo en carpeta

`wget`

Ejemplo: wget https://github.com/akabekobeko/redmine-theme-minimalflat2/releases/download/v1.6.1/minimalflat2-1.6.1.zip

Ver permisos de carpetas

`ls -l`

Cambiar permisos en archivos

`chown usuario:grupo archivo.txt`

unzip 
Descomprimir archivos: https://latincloud.com/ayuda/como-descomprimir-archivos-o-directorios-usando-ssh/
https://cosasdeprovecho.es/2018/10/13/comandos-para-comprimir-y-descomprimir-archivos-via-terminal-ssh-con-servidor-linux/

unzip archivo.zip -d

Mover archivos
https://www.juliocesarpena.com/tutoriales-web/79-web/144-como-mover-y-copiar-archivos-via-ssh
https://ed.team/blog/mover-copiar-y-renombrar-directorios-en-linux

[Eliminar archivos](https://www.infomaniak.com/es/asistencia/faq/2032/borrar-un-directorioarchivo-mediante-ssh-que-no-se-puede-eliminar-a-traves-de-ftp) 

Copiar archivos o directorio
https://chitoraspberrypi.blogspot.com/2018/01/copiar-un-archivo-o-directorio-con-ssh.html

`rm NombreDelFichero.php NombreDelFichero.txt`

[Comandos CURL](https://maslinux.es/como-usar-el-comando-curl-para-subir-y-descargar-archivos-sin-interaccion-del-usuario/)

Más info: 
http://www.alcancelibre.org/staticpages/index.php/como-chown-chgrp
[Descomprimir archivos](https://www.elcodigofuente.com/comandos-comprimir-descomprimir-archivos-via-ssh-250/)

[Acceder Base de Datos SQLite](https://www.linuxito.com/gnu-linux/nivel-medio/90-como-acceder-a-bases-de-datos-sqlite)

Editar archivos [Instalar VIM](https://www.vicolinker.net/docker-instalar-un-editor-en-el-contenedor-vim/amp/)

`vim`

Para insertar/modificar el archivo, marcamos "i" y para salir, pulsamos ":wq" [Más comandos aquí](https://help.dreamhost.com/hc/en-us/articles/115006413028-Creating-and-editing-a-file-via-SSH)

`:q! : Forces the editor to exit without saving.`

`:w : Saves the changes that have been made to the file.`

`:wq : Saves the changes that have been made to the file and then exits.`

`:# : Where # is a number - Brings you to line number #`

`:$ : Brings you to the last line of the file`

`:0 : Brings you to the first line of the file`

`:/word : This will search for the string "word" in the file. By pressing "n" you can view the other search result.`

[Editar con NANO](https://www.aemilius.net/ayuda/articulos/comandos-ssh-shell-telnet-frecuentes.html#3)

##Usar las funciones de composer: 

Se hace directamente desde terminal SSH

https://getcomposer.org/doc/articles/troubleshooting.md#proc-open-fork-failed-error

Modificar la SWAP