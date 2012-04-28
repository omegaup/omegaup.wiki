# Frontend PHP
PHP 5.3.1 al menos es requerido. Hemos usado XAMPP + Netbeans para el entorno de desarrollo. Alternativamente, `sudo apt-get install apache2-mpm-prefork mysql-server php5-mysql libapache2-mod-php5 php-pear`.

Para el Facebook API hay que instalar cURL: `sudo apt-get install php5-curl`.

Para Memcache hay que instalar:

* memcached: `sudo apt-get install memcached libmemcached-dev`
* PHP Memcache: `sudo pecl install memcache` (*Sin d al final*)

Recuerda hacer `/etc/init.d/apache restart` después de instalar todo.

## Bootstrap

Para inicializar el ambiente del frontend, haz un enlace simbólico de `omegaup/frontend/www` a `/var/www` y visita `http://localhost/install/`. Eso debe configurar correctamente tu ambiente.

## Configuración
Si no quieres ejecutar el script de instalación, puedes editarlo a mano. El archivo de configuración del entorno PHP se encuentra en: 
https://github.com/omegaup/omegaup/blob/master/frontend/server/config.php

Puntos a tomar en cuenta si editas el archivo:

* El config.php se encuentra dentro de los archivos los cuales git ignora los cambios. De todas formas, *evita hacer commit de este archivo* para no romper el entorno de los demás.
* Asegúrate de que los datos de acceso a la DB correspondan a los de tu entorno.
* Es importante que agregues a include_path a donde sea que tengas ...omegaup/frontend/server/ usando:
ini_set('include_path', ini_get('include_path') . PATH_SEPARATOR . "(tu path a)../omegaup/frontend/server");	
* Asegúrate que el archivo de log (OMEGAUP_LOG_ACCESS_FILE) exista.

## API Testing (phpunit)
Los tests de la API se encuentran en omegaup/frontend/server/api/tests . Corren en PHP Unit.
Para correrlos todos:
phpunit ./

Para correr un test en particular:
phpunit NombreDelTest.php

### Configuración
Por el momento, los tests no comparten el mismo bootstrap que el entorno de producción. El archivo de configuración de los tests se encuentra en ../api/tests/config.php

Hay dos bases de datos que se utilizan para correr las pruebas. Una base de datos fuente, que puede ser la base de datos de produccion, y una base de datos de pruebas. Todas las tablas de la base de datos fuente se copian hacia la base de datos de pruebas y las pruebas se realizan sobre ésta última.

En `config.php` se configuran las opciones:

    define('OMEGAUP_TEST_DB_NAME',    'omegaup_test');	
    define('OMEGAUP_DB_SOURCE',       'omegaup');

Puntos a tomar en cuenta:

* Correr pruebas borra la información en la DB de pruebas, por lo tanto *no se deben correr contra la DB de producción*.
* Actualmente los tests apuntan a la db "omegaup2" la cual debe tener un esquema idéntico a la BD de producción.
* Toma en cuenta los puntos sobre los logs y el include_path del config.php de producción.


# Database
El script de la DB se encuentra en omegaup/frontend/private/bd.sql
El nombre default de la DB es *omegaup*. Puede ser configurable en el config.php
Cambiar la DB implica una cascada de cambios en otros lugares (DAO, API). Si vas a hacer algún cambio, asegurate de correr los tests de la API.

# Backend
Para empezar hay que ejecutar bin/build.sh y bin/gencerts.sh . Otra buena idea es instalar `sbt` ( https://github.com/harrah/xsbt/wiki/Getting-Started-Setup ). Para los paquetes en scala, para correr el suite de pruebas, simplemente ejecuta `sbt test`.

## Sandbox
Nada más necesitas hacer `make` cada vez que hagas un cambio.

## Common
`sbt update`
`sbt package`

## Runner
`sbt update`
`sbt package`

## Grader
`sbt update`
`sbt package`