[Also available in English](https://github.com/omegaup/omegaup/wiki/How-to-Make-a-Pull-Request-(English))

Una vez que [instalaste la máquina virtual](https://github.com/omegaup/omegaup/wiki/C%C3%B3mo-empezar-a-desarrollar) e hiciste los cambios que quieres proponer en ella. Haz los siguientes pasos:
* Clona el repositorio de `https://github.com/omegaup/omegaup` a `https://github.com/<tu-usuario>/omegaup` dando clic en el botón "Fork":![](https://image.ibb.co/k3Oh9v/Screenshot_from_2017_08_06_22_10_12.png)

* Después añade tu remote a la lista de remotes: 
    * `git remote add pr https://github.com/<tu-usuario>/omegaup.git`
* Verifica que fue añadido tu remote: 
`git remote -v`
* Añade tus cambios a un commit: 
`git add .`
* Añade tu commit: 
`git commit -m "Aquí pon una descripción de los cambios."`
* Configura tus datos de usuario:
    * `git config --global user.email "tu-email@gmail.com"`
    * `git config --global user.name "<tu-usuario>"`
* Haz push de tu commit a tu fork del repositorio: `git push pr master`
* En la pagina web, en tu fork del repositorio, haz clic en "Pull request":
![](https://image.ibb.co/gM0ZNF/Screenshot_from_2017_08_06_22_16_08.png)
* Clic en el botón "Create Pull request" y después de comentar nuevamente en el botón "Create Pull request"