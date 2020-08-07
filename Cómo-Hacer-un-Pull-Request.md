[Also available in English](https://github.com/omegaup/omegaup/wiki/How-to-Make-a-Pull-Request-(English))

Para cada Pull Request que vayas a realizar tienes que hacer lo siguiente.

# Configuraciones previas

- La máquina virtual no trae a `en_US.UTF-8` como lenguaje por defecto. Para actualizarlo hay que hacer lo que se describe en [este enlace](https://askubuntu.com/questions/881742/locale-cannot-set-lc-ctype-to-default-locale-no-such-file-or-directory-locale/893586#893586).

- Al inicio, hay muchas dependencias sin instalar aún, por lo que es necesario ejecutar `composer install`.

- Para evitar ciertos errores que hacen que no se muestre nada en el navegador cuando accedes a `localhost:8001`, es importante ejecutar: `yarn install && yarn run dev`

# Empezar un nuevo cambio

**Antes de empezar a hacer modificaciones** ejecuta estos comandos para crear una nueva rama que esté sincronizada con `omegaUp`:

* `git checkout master` # te cambia a la rama master en caso de no estar en ella
* `git fetch upstream` # descarga el repositorio de omegaup/master
* `git checkout -b nombredelfeaturequequiereshacer upstream/master` # crea una rama nueva y la sincroniza con omegaup
* `git push pr nombredelfeaturequequiereshacer` # avienta tu cambio a GitHub

# Subir tus cambios y hacer Pull Request

Una vez que hiciste los cambios que quieres proponer, realiza los siguientes pasos:

* Añade tus cambios a un commit: 
`git add .`

* Añade tu commit: 
`git commit -m "Aquí pon una descripción de los cambios."`

* Configura tus datos de usuario (Sólo necesitas ingresar esta información la primera vez que haces un push):
    * `git config --global user.email "tu-email@gmail.com"`
    * `git config --global user.name "<tu-usuario>"`

* Haz push de tu commit a tu fork del repositorio: 
`git push -u pr`


* Ve a la página de [GitHub](https://github.com), si vas a tu fork del repositorio, haz clic en el botón _Branch_ [0] y selecciona la rama en que realizaste los cambios _nombredelfeaturequequiereshacer_[1.1]. Después presiona el botón _Pull request_[2]:

![Select Branch and Pull Request](https://i.ibb.co/0Dd1ngf/Select-Branch-Own-Repository.png)
Alternativamente, si estás en el repositorio de omegaUp o en el tuyo puedes presionar el botón [1.2] y después presiona el botón _Pull request_[2].

* Llena la información requerida y después de comentar presiona el botón "Create Pull request"
![Create Pull Request](https://i.ibb.co/KzJYC2D/Create-Pull-Request.png)

Si llegas a realizar más cambios después de hacer el Pull Request realiza los siguientes pasos:

* Añade tus cambios a un commit: 
`git add .`

* Añade tu commit: 
`git commit -m "Aquí pon una descripción de los cambios."`

* Haz push de tu commit a tu fork del repositorio: 
`git push`

# Eliminar una rama

Puedes ver qué ramas tienes en tu copia ejecutando `git branch`. Puedes cambiar entre ramas haciendo `git checkout nombredelarama`. 

Si ya hicimos merge de un Pull Request, puedes limpiar tu rama local con `git branch -D nombredelarama`, pero también tienes que ir a GitHub y eliminar la rama ahí (haciendo click en "Branches") o directamente en el Pull Request.

![Delete Branch](https://i.ibb.co/99PMQC6/Delete-Branch-Git.png)


Después de esto aún verás la rama remota ejecutando el comando `git branch -a` encontrarás una línea similar a:
```
remotes/pr/nombredelfeaturequequiereshacer
```
Puedes eliminarla de la siguiente forma:

* Ingresa el siguiente comando `git remote prune pr --dry-run`, después te pedirá que ingreses tus credenciales. Verás algo similar a esto:
```
 * [would prune] pr/nombredelfeaturequequiereshacer
```

* Ahora ingresa el comando `git remote prune pr`, vuelve a ingresar tus credenciales. Verás algo similar a esto:
```
Pruning pr
URL: git@github.com:pabo99/omegaup.git
 * [pruned] pr/nombredelfeaturequequiereshacer
```

Si vuelves a ejecutar el comando `git branch -a` notarás que ya desapareció todo lo relacionado a `nombredelfeaturequequiereshacer`.
 