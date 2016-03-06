Esto solo lo tienes que hacer una vez para configurar `upstream` y que puedas descargar los cambios:

`git remote add upstream https://github.com/omegaup/omegaup.git`  

Luego, cada vez que quieras ponerte a trabajar en un Pull Request, ejecuta estos comandos antes para sincronizar tu copia con la de omegaUp **antes de empezar a hacer modificaciones**.

`git fetch upstream`  
`git pull --rebase upstream master`

Si tienes algún cambio sin commitear, el `git pull` va a fallar, es necesario que hagas `git commit -a` o `git stash` antes de `git pull --rebase upstream master`.