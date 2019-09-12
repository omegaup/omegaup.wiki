[Also available in English](https://github.com/omegaup/omegaup/wiki/How-to-Update-Your-Local-Copy-of-omegaup-Before-Making-Changes)

Una vez que [instalaste la máquina virtual](https://github.com/omegaup/omegaup/wiki/C%C3%B3mo-empezar-a-desarrollar) sigue estas instrucciones (Las configuraciones de los remotes sólo las tendrás que realizar una vez):

# Configuración del remote de omegaUp:

Ingresa al directorio donde se encuentra el código:

`cd /opt/omegaup`

Revisa si ya tienes configurado el repositorio remoto de `omegaUp`:

`git remote -v`

Deberías ver algo similar a esto:

```
upstream        https://github.com/omegaup/omegaup.git (fetch)
upstream        https://github.com/omegaup/omegaup.git (push)
```

En caso contrario, sólo tienes que realizar lo siguiente una vez para configurar `upstream` y que puedas descargar los cambios:

`git remote add upstream https://github.com/omegaup/omegaup.git`

# Configuración de tu remote

* Clona el repositorio de `https://github.com/omegaup/omegaup` a `https://github.com/<tu-usuario>/omegaup` dando clic en el botón "Fork":![](https://image.ibb.co/k3Oh9v/Screenshot_from_2017_08_06_22_10_12.png)

* Después añade tu remote a la lista de remotes: 
    * `git remote add pr https://github.com/<tu-usuario>/omegaup.git`
* Verifica que fue añadido tu remote: 
`git remote -v`

* Configura tus datos de usuario:
    * `git config --global user.email "tu-email@gmail.com"`
    * `git config --global user.name "<tu-usuario>"`


# Actualizar tu rama `master`

Se recomienda que no hagas cambios en `master`, porque es muy difícil regresarlo a un estado decente una vez que tus cambios se hayan mergeado. Aún así es buena idea que de cuando en cuando la actualices:

* `git checkout master # te regresa a master, en caso de haber estado en otra rama`
* `git fetch upstream # descarga el repositorio de omegaup/master`
* `git pull --rebase upstream master  # sincroniza tu copia de master con omegaup/master`
* `git push pr`

Si `git push` falla, es porque violaste la regla de no hacer cambios en `master` -_-. Intenta hacer `git push -f`.
