# Vagrant (recomendado)

* Instala [Vagrant](http://www.vagrantup.com/downloads.html) y VirtualBox en tu máquina local.
* Descarga el [Vagrantfile](https://raw.github.com/omegaup/omegaup/master/stuff/Vagrantfile) para omegaUp y ponlo en un directorio vacío.
* Corre `vagrant up` y espera media hora en lo que instala todo. Puedes acceder a omegaUp a través de [http://localhost:8080/](http://localhost:8080/) (puedes cambiar eso si editas el Vagrantfile) y al ssh de la máquina virtual usando `vagrant ssh`.

# Script mágico de instalación (solo si ya tienes Linux)

Si te sientes osado y te niegas a usa Vagrant, en [Debian](http://www.debian.org/distrib/netinst#verysmall) instala `sudo` ejecutando

    su
    apt-get install sudo
    visudo # Copien el renglón donde está root ALL=(ALL) ALL y pongan su nombre de usuario.
           # Guardan con Ctrl+O y salen con Ctrl+X.
    exit

[Ubuntu](http://www.ubuntu.com/download/desktop) ya lo tiene instalado.
    
Finalmente ejecuta el script de instalación:

    wget --no-check-certificate https://raw.github.com/omegaup/omegaup/master/stuff/install.sh
    bash install.sh -u usuario_git -m correo_git -h hostname

El script tardará media hora en ejecutarse. Ten paciencia.

Advertencia: el script de instalación puede fallar al tratar de ejecutar las pruebas en Ubuntu 12.04 LTS. 
    Para arreglarlo, es necesario instalar la version correcta de phpunit usando pear (ejecutar lo siguiente cuando falle el script de instalación):

    sudo apt-get remove phpunit
    sudo pear upgrade pear
    sudo pear channel-discover pear.phpunit.de
    sudo pear channel-discover pear.symfony-project.com
    sudo pear channel-discover components.ez.no
    sudo pear channel-discover pear.symfony.com
    sudo pear update-channels
    sudo pear upgrade-all
    sudo pear install pear.symfony.com/Yaml
    sudo pear install --alldeps phpunit/PHPUnit
    sudo pear install phpunit/PHPUnit_Selenium
    sudo pear uninstall phpunit/PHPUnit
    sudo pear uninstall phpunit/PHPUnit_Selenium
    sudo pear install phpunit/PHPUnit
    sudo pear install phpunit/PHPUnit_Selenium

(si, por alguna razón hay que desinstalar y re-instalar PHPUnit y Selenium con pear... ten en cuenta que esta es una solución temporal al problema, en cuanto encontremos una mejor solución actualizaremos la página). Después hay que ejecutar nuevamente el script de instalación.

Para más información, ver los siguientes reportes:

[phpunit requires PHP_CodeCoverage](https://bugs.launchpad.net/ubuntu/+source/phpunit/+bug/701544)

[How do I solve this error: “Class PHPUnit_Extensions_SeleniumTestCase could not be found”](http://stackoverflow.com/questions/77835/how-do-i-solve-this-error-class-phpunit-extensions-seleniumtestcase-could-not)


# Instalación manual del ambiente de desarrollo (si necesitas más control)

## Frontend

### Requisitos

Para poder correr y desarrollar código para el frontend de omegaup (PHP) se requiere

* Ambiente linux. Aunque la mayoría del código funciona también en Windows, hay algunas dependencias de linux que no tenemos planeado modificar (por razones de performance). 
* Instalar los paquetes necesarios (en Debian necesitas agregar dotdeb http://www.dotdeb.org/instructions/, y luego correr `sudo apt-get install php5-mysql php5-mcrypt php5-curl mysql-server-5.5 php5-fpm nginx phpunit`) y después [[Configurar NGINX]].
    * Alternativamente, pueden instalar XAMPP (incluye PHP, mySQL, Apache) http://www.apachefriends.org/en/xampp.html
    * phpunit: Usamos phpunit para correr nuestras pruebas automatizadas y asegurarnos de que nada se rompa. Aquí hay instrucciones para instalar phpunit: http://www.phpunit.de/manual/current/en/installation.html
* Obtén el código de omegaup en algún lugar de tu filesystem (nosotros lo tenemos en /opt/omegaup) y luego enlaza el directorio omegaup/frontend/www a /var/www (usando `ln -s /opt/omegaup/frontend/www /var/www`).

### Instalación de la base de datos
El script de la base de datos que crea las tablas necesarias para el funcionamiento de omegaup se encuentra en `omegaup/frontend/private/bd.sql`

El nombre default que usamos para la base de datos es *omegaup*. Si deseas usar otro nombre, necesitas modificar la opción `OMEGAUP_DB_NAME` en el config.php (siguiente sección).

Omegaup requiere que la base de datos tenga UTC como zona horaria. Para hacerlo, hay que agregar en el my.conf 

`[mysqld]`

`default-time-zone='utc'`

### Configuración PHP (config.php)

Omegaup necesita que el archivo `frontend/server/config.php` este propiamente configurado. Estas son las instrucciones para configurarlo: 

* El archivo de ejemplo de configuración del entorno PHP se encuentra en: 
`frontend/server/config.php.sample`
El config.php se encuentra dentro de los archivos los cuales git ignora los cambios. De todas formas, *evita hacer commit de este archivo* para no romper el entorno de los demás.
* Asegúrate de que los datos de acceso a la DB correspondan a los de tu entorno `OMEGAUP_DB_USER`, `OMEGAUP_DB_PASS` y `OMEGAUP_DB_NAME`
* Asegúrate que el archivo de log apuntado en las variables `OMEGAUP_LOG_ACCESS_FILE` y `OMEGAUP_LOG_ERROR_FILE` existan. Puedes apuntar esos archivos a donde desees.

### Frontend Tests

Tenemos una serie de casos de prueba que se ejecutan de forma automática para verificar que los cambios no rompan el sistema de forma grave. Aunque no probamos todos y cada uno de los rincones de Omegaup *es requerido correr los tests antes de hacer nuevos check-ins*. 

También es requerido agregar tests nuevos para probar nuevos features o bug fixes.

Al igual que omegaup, los tests requieren el archivo `test_config.php` presente en `frontend/server/api/tests`. Puedes copiar el `config.php` de la sección anterior. 
Es altamente recomendado apuntar los logs `OMEGAUP_LOG_ACCESS_FILE` y `OMEGAUP_LOG_ERROR_FILE` en `test_config.php` a otro archivo dentro de `frontend/server/api/tests`. Si algún test falla, puedes iniciar la investigación en el log.

Los tests de la API se encuentran en `frontend/server/api/tests`. Corren en PHP Unit.

Para ejecutar todos los tests hay que ir a la carpeta `frontend/server/api/tests` y ejecutar:
`phpunit ./`

Para correr un test en particular:
`phpunit NombreDelTest.php`

Tips para investigar alguna falla:
* Identificar el archivo que contiene el test que falló (por ejemplo: `NombreDelTest.php`)
* Identificar las variaciones (casos de prueba) que están fallando en ese test y entender a grandes rasgos cuál es el escenario que se está probando. 
* Los tests limpian el log que está referenciado en `OMEGAUP_LOG_ACCESS_FILE` y `OMEGAUP_LOG_ERROR_FILE`. Si identificaste el archivo de test que está fallando, puedes correr solamente ese archivo y analizar el log.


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