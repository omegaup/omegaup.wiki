[Also available in English](https://github.com/omegaup/omegaup/wiki/How-to-Set-Up-Your-Development-Environment-(English))

# Instalación con Vagrant

* Instala [Vagrant](http://www.vagrantup.com/downloads.html) y VirtualBox en tu máquina local.
* Descarga el repositorio [omegaup/deploy](https://github.com/omegaup/deploy/archive/master.zip) y extraelo en un directorio vacío.
* Corre `vagrant up` y espera media hora en lo que instala todo. Puedes acceder a omegaUp a través de [http://127.0.0.1:8080/](http://127.0.0.1:8080/) (puedes cambiar eso si editas el Vagrantfile) y al ssh de la máquina virtual usando `vagrant ssh`.

Alternativamente, puedes ver cómo se hacen esas instrucciones en nuestros videos:
* Windows:
    * [![omegaUp dev environment installation on Windows](https://img.youtube.com/vi/-8OO_y5MaJE/1.jpg)](https://www.youtube.com/watch?v=-8OO_y5MaJE)
* Linux:
    * [![omegaUp dev environment installation on Linux](https://img.youtube.com/vi/-Tn-BMMYUIg/1.jpg)](https://www.youtube.com/watch?v=-Tn-BMMYUIg)

# Sincronizar `/opt/omegaup` con tu máquina local

Si quieres desarrollar usando un IDE y estás corriendo Linux o macOS, después de haber ejecutado `vagrant up` se debió haber creado un directorio `omegaup/` junto al `Vagrantfile`. Este directorio está sincronizado con `/opt/omegaup` dentro de la máquina virtual.

Si estás corriendo Windows, intenta usar una herramienta como https://github.com/Foreveryone-cz/win-sshfs y dinos si funciona para tí! 

# Cómo proponer cambios al código

omegaUp se encuentra en `/opt/omegaup`. La instalación de desarrollo trae dos cuentas preconfiguradas: `omegaup` (administrador) y `user` (usuario normal). Su contraseñas son `omegaup` y `user`, respectivamente.

Cuando hayas hecho tus cambios al código, para que sean incorporados al repositorio de omegaUp, sigue [estos pasos](https://github.com/omegaup/omegaup/wiki/C%C3%B3mo-Hacer-un-Pull-Request).

# Mis cambios no se ven reflejados!

Necesitas tener una sesión con `yarn run dev` corriendo desde `/opt/omegaup`. Si cambias alguno de los archivos de `frontend/templates/*.lang`, también necesitas correr `./stuff/i18n.py`.

# Vagrant no funciona :(

Abre un issue en https://github.com/omegaup/deploy/issues/new con toda la información que puedas para reproducir el problema. Copia y pega los logs y los mensajes de error que te salgan.