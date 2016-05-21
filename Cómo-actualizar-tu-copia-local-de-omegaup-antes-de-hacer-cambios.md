Esto solo lo tienes que hacer una vez para configurar `upstream` y que puedas descargar los cambios:

`git remote add upstream https://github.com/omegaup/omegaup.git`

# Actualizar tu rama `master`

Se recomienda que no hagas cambios en `master`, porque es muy difícil regresarlo a un estado decente una vez que tus cambios se hayan mergeado. Aún así es buena idea que de cuando en cuando la actualices:

* `git checkout master # te regresa a master, en caso de haber estado en otra rama`
* `git fetch upstream # descarga el repositorio de omegaup/master`
* `git pull --rebase upstream master  # sincroniza tu copia de master con omegaup/master`
* `git push`

Si `git push` falla, es porque violaste la regla de no hacer cambios en `master` -_-. Intenta hacer `git push -f`.

# Empezar un nuevo Pull Request

**antes de empezar a hacer modificaciones** ejecuta estos comandos para crear una nueva rama que esté sincronizada con omegaUp:

* `git checkout master # te regresa a master, en caso de haber estado en otra rama`
* `git fetch upstream # descarga el repositorio de omegaup/master`
* `git checkout -b nombredelfeaturequequiereshacer upstream/master # crea una rama nueva y la sincroniza con omegaup`
* `git push origin nombredelfeaturequequiereshacer # avienta tu cambio a GitHub`

Una vez que hayas hecho esto, en Github vas a tener que seleccionar la nueva rama (`nombredelfeaturequequiereshacer`) antes de hacer el Pull Request.