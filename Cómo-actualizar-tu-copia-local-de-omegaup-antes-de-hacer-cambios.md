Esto solo lo tienes que hacer una vez para configurar `upstream` y que puedas descargar los cambios:

`git remote add upstream https://github.com/omegaup/omegaup.git`  

Luego, cada vez que quieras ponerte a trabajar en un Pull Request, ejecuta estos comandos antes para sincronizar tu copia con la de omegaUp **antes de empezar a hacer modificaciones**.

* `git checkout master # te regresa a master, en caso de haber estado en otra rama`
* `git checkout -b nombredelfeaturequequiereshacer # crea una rama nueva`
* `git fetch upstream # descarga el repositorio de omegaup/master`
* `git reset --hard @{upstream} # sincroniza tu repositorio con el de omegaUp`
* `git push # avienta tu cambio a GitHub`

Una vez que hayas hecho esto, en Github vas a tener que seleccionar la nueva rama (`nombredelfeaturequequiereshacer`) antes de hacer el Pull Request.