[También disponible en Español](https://github.com/omegaup/omegaup/wiki/C%C3%B3mo-actualizar-y-configurar-tu-copia-local-de-omegaup-antes-de-hacer-cambios)

You only have to execute this once to configure `upstream` and that you can download the changes:

`git remote add upstream https://github.com/omegaup/omegaup.git`

# Update your `master` branch 

It is recommended that you do not make changes in `master`, because it is very difficult to return it to a decent state once your changes have been merged. However, it's a good idea that from time to time you update:
-   `git checkout master # returns you to master, if you have been in another branch`
-   `git fetch upstream # download the repository omegaup/master`
-   `git pull --rebase upstream master # synchronize your master copy with omegaup/master`
-   `git push`

If `git push` fails, it is because you violated the rule of not making changes to` master`. Try doing `git push -f`.