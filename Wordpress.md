Configuración carpeta de imágenes

define( ‘UPLOADS’, ‘wp-content/’.’media’ );

define( ‘UPLOADS’, ”.’media’ );

require_once(ABSPATH.’wp-settings.php’);

[Más información](http://www.wprecipes.com/change-the-default-media-upload-location-in-wordpress/)


Configurar Plesk para evitar errores al subir imágenes desde la zona de galerías de Wordpress

![](https://www.evernote.com/shard/s234/sh/59e789a4-e6cf-4daf-a1bd-11509179aed6/9582178bdbbeeb36/res/d667ded4-2659-4690-a65e-c53a5d90efa2/skitch.jpg)

## Configurar la visualización de errores desde PHP

Localizamos el archivo: / httpdocs / wp-config.php

Está línea de código `define('WP_DEBUG', true);` la cambiamos a define('WP_DEBUG', false);

[Más información aquí](http://www.oscarabadfolgueira.com/ocultar-los-errores-avisos-php-wordpress/) 

[Deshabilitar Plugin sin acceso a Backend](https://kinsta.com/es/base-de-conocimiento/deshabilitar-los-plugins-de-wordpress/) - [A través de FTP](https://kinsta.com/es/base-de-conocimiento/deshabilitar-los-plugins-de-wordpress/#ftp)
