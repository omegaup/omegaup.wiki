[Also available in English](https://github.com/omegaup/omegaup/wiki/How-to-Set-Up-Your-Development-Environment-(English))

- [Instalación con Docker](#instalaci%C3%B3n-con-docker)
- [Instalación con Vagrant](#instalaci%C3%B3n-con-vagrant)
- [Instalación en Cloud VM](#instalaci%C3%B3n-en-cloud-vm)
- [Autenticación](#autenticaci%C3%B3n)
- [Estructura del código](#estructura-del-c%C3%B3digo)
- [Cómo actualizar el código en la copia local](#c%C3%B3mo-actualizar-el-c%C3%B3digo-en-la-copia-local)
- [Cómo proponer cambios al código](#c%C3%B3mo-proponer-cambios-al-c%C3%B3digo)
- [Sincronización con Windows](#Sincronizaci%C3%B3n-con-Windows)

# Instalación con Docker

Este es posiblemente el método más fácil. Después de instalar [`docker-compose`](https://docs.docker.com/compose/install/) para tu Sistema Operativo. Si acabas de instalar Docker y estás usando Linux, hay que ejecutar `sudo usermod -a -G docker $USER` y cerrar sesión / volver a iniciar sesión para que puedas ejecutar los comandos de docker.

Una vez instalado Docker, crea un fork del repositorio [omegaup/omegaup](https://github.com/omegaup/omegaup) y clónalo a un directorio:

```shell
git clone --recurse-submodules https://github.com/TUUSUARIODEGITHUB/omegaup
cd omegaup
```

Si ya tienes el repositorio clonado, en la raíz del repositorio corre:
```shell
git submodule update --init --recursive
```

y dentro de ese directorio ejecuta

```shell
docker-compose pull  # necesario la primera vez, o cuando el siguiente comando falla.
docker-compose up --no-build
```

después de un poco de tiempo (2-10 minutos), deberías poder acceder a la instancia local de omegaUp en [http://localhost:8001](http://localhost:8001). Normalmente lo que indica que el contenedor está listo es que el comando anterior muestra algo similar a:

```
frontend_1     | Child frontend:
frontend_1     |        1550 modules
frontend_1     |     Child HtmlWebpackCompiler:
frontend_1     |            1 module
frontend_1     | Child style:
frontend_1     |        1 module
frontend_1     |     Child extract-text-webpack-plugin node_modules/extract-text-webpack-plugin/dist node_modules/css-loader/dist/cjs.js!node_modules/sass-loader/dist/cjs.js!frontend/www/sass/main.scss:
frontend_1     |            2 modules
frontend_1     | Child grader:
frontend_1     |        1131 modules
frontend_1     |     Child vs/editor/editor:
frontend_1     |            36 modules
frontend_1     |     Child vs/language/css/cssWorker:
frontend_1     |            67 modules
frontend_1     |     Child vs/language/html/htmlWorker:
frontend_1     |            61 modules
frontend_1     |     Child vs/language/json/jsonWorker:
frontend_1     |            60 modules
frontend_1     |     Child vs/language/typescript/tsWorker:
frontend_1     |            41 modules
```

Para correr comandos dentro del contenedor, hay que ejecutar

```shell
docker exec -it omegaup_frontend_1 /bin/bash
```

para abrir una consola.

# Instalación con Vagrant #

* Instala [Vagrant](http://www.vagrantup.com/downloads.html) y VirtualBox en tu máquina local.
* Descarga el repositorio [omegaup/deploy](https://github.com/omegaup/deploy/archive/master.zip) y extraelo en un directorio vacío.
* Corre `vagrant up` y espera media hora en lo que se instala todo. Puedes acceder a la interfaz de omegaUp.com a través de [http://localhost:8001/](http://localhost:8001/) (puedes cambiar eso si editas el Vagrantfile) y para acceder al ssh de la máquina virtual usa `vagrant ssh`.

Alternativamente, puedes ver cómo se hacen esas instrucciones en nuestros videos:
* Windows:
    * [![omegaUp dev environment installation on Windows](https://img.youtube.com/vi/-8OO_y5MaJE/1.jpg)](https://www.youtube.com/watch?v=-8OO_y5MaJE)
* Linux:
    * [![omegaUp dev environment installation on Linux](https://img.youtube.com/vi/-Tn-BMMYUIg/1.jpg)](https://www.youtube.com/watch?v=-Tn-BMMYUIg)

# Instalación en Cloud VM

También puedes instalar el entorno de desarrollo en una máquina virtual que corra en la nube y conectarte a ella vía SSH.

* Crea una cuenta de prueba gratis en cualquier servicio de cloud computing:
    -   [Google Cloud Platform](https://cloud.google.com/free/).
    -   [Amazon Web Services](https://aws.amazon.com/free).
    -   [Microsoft Azure](https://azure.microsoft.com/en-us/free/).
    -   [Alibaba Cloud](https://www.alibabacloud.com/campaign/free-trial).
* Configura una máquina con Linux y conéctate a ella vía SSH. **Es importante que pongas como username `vagrant`**, o agrega un nuevo usuario `vagrant` después de que tu máquina este lista y corriendo y [agregalo al archivo sudoers](https://superuser.com/a/120342)..
* Descarga el repositorio [omegaup/deploy](https://github.com/omegaup/deploy/archive/master.zip) y extraelo en un directorio vacío.
* Corre el script [linux-install.sh](https://github.com/omegaup/deploy/blob/master/linux-install.sh). Espera unos minutos mientras termina.
* Abre el archivo `frontend/server/config.php` en un editor de texto y reemplaza `define('OMEGAUP_URL', 'http://localhost');` por `define('OMEGAUP_URL', 'http://IP');` donde `IP` es la dirección IP de tu VM.
* Abre `http://IP` en tu navegador web para acceder a tu instancia de omegaUp.

# Autenticación

Ya que está corriendo omegaup en tu máquina local, puedes acceder a http://localhost:8001/ para ver el sitio. Si haces login con

* `omegaup` (password `omegaup`): Usuario con privilegios administrativos.
* `user` (password `user`): Usuario normal.

También puedes crear más usuarios. No se pedirá confirmación de correo electrónico, así que puedes usar cualquier correo.

# Estructura del código #

El código se encuentra en `/opt/omegaup`. La instalación de desarrollo trae dos cuentas preconfiguradas: `omegaup` (administrador) y `user` (usuario normal). Su contraseñas son `omegaup` y `user`, respectivamente.

Estos son los directorios que estamos usando activamente en el desarrollo:

* [frontend/server/src/Controllers](https://github.com/omegaup/omegaup/tree/master/frontend/server/src/Controllers): La lógica de negocio que implementa el API de omegaUp.
* [frontend/server/src](https://github.com/omegaup/omegaup/tree/master/frontend/server/src): Bibliotecas y utilerías.
* [frontend/server/src/DAO](https://github.com/omegaup/omegaup/tree/master/frontend/server/src/DAO): Los Data Access Objects [DAO] y Value Objects [VO]. Clases utilizadas para representar los esquemas de la base de datos y facilitar su consumo por los controladores.
* [frontend/templates](https://github.com/omegaup/omegaup/tree/master/frontend/templates): plantillas de Smarty utilizadas para generar el HTML que se despliega a los usuarios. También aquí están los archivos de internacionalización para inglés, español y portugués.
* [frontend/www](https://github.com/omegaup/omegaup/tree/master/frontend/www): Los contenidos completos de la página de Internet.
* [frontend/www/js/omegaup/components](https://github.com/omegaup/omegaup/tree/master/frontend/www/js/omegaup/components): Aquí se encuentran todos los componentes de Vue que se han estado migrando.

Para más detalles, ver [aquí](https://github.com/omegaup/omegaup/wiki/Frontend).

# Cómo actualizar el código en la copia local #

Antes de comenzar a hacer cambios en el código, es recomendable actualizar el código a su versión más reciente, eso se puede hacer siguiendo estos pasos: [Actualizar copia local](https://github.com/omegaup/omegaup/wiki/C%C3%B3mo-actualizar-y-configurar-tu-copia-local-de-omegaup-antes-de-hacer-cambios).

# Cómo proponer cambios al código #

Cuando hayas hecho tus cambios al código, para que sean incorporados al repositorio de omegaUp, sigue [estos pasos](https://github.com/omegaup/omegaup/wiki/C%C3%B3mo-Hacer-un-Pull-Request).

# Sincronización con Windows #

Si utilizas un equipo con cualquier versión de Windows, te puede interesar como hacer la [sincronización con Windows](https://github.com/omegaup/omegaup/wiki/Sincronizaci%C3%B3n-con-Windows).

# Mis cambios no se ven reflejados!

Necesitas tener una sesión con `yarn run dev` corriendo desde `/opt/omegaup`.

# Vagrant no funciona :(

Abre un issue en https://github.com/omegaup/deploy/issues/new con toda la información que puedas para reproducir el problema. Copia y pega los logs y los mensajes de error que te salgan.
