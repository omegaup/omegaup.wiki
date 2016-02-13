Para arreglar un PR al que hayas hecho algún commit erróneo, ya que hayas hecho push de los commits no-erróneos, en consola haz:
```
git rebase HEAD~2 -i
```
Esto te muestra los commits como:
```
pick commit-1
pick commit-2
.
.
.
```
Para quitar el commit chafa, solamente cambia `pick` por `fixup`, guarda el archivo. Haz `git push -f` y en el PR ya no se van a mostrar los commits que marcaste como `fixup`.