[También disponible en Español](https://github.com/omegaup/omegaup/wiki/C%C3%B3mo-Hacer-un-Pull-Request)

Once you [installed your dev environment](https://github.com/omegaup/omegaup/wiki/How-to-Set-Up-Your-Development-Environment-(English)) and you made the changes you wish to propose. Follow these steps:

* Clone the repository `https://github.com/omegaup/omegaup` onto `https://github.com/<your-username>/omegaup` by clicking on the "Fork" button:![](https://image.ibb.co/k3Oh9v/Screenshot_from_2017_08_06_22_10_12.png)

* Add your remote to the list of remotes: 
    * `git remote add pr https://github.com/<your-username>/omegaup.git`
* Verify that your remote was added correctly: 
`git remote -v`
* Stage your changes for commit:
`git add .`
* Commit: 
`git commit -m "Write down a brief description for your changes."`
* Configure your user info:
    * `git config --global user.email "your-email@gmail.com"`
    * `git config --global user.name "<your-username>"`
* Push your commit to your fork of the repository:
`git push pr master`
* On the website, go to your fork and click "Pull request":
![](https://image.ibb.co/gM0ZNF/Screenshot_from_2017_08_06_22_16_08.png)