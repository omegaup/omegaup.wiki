
[También disponible en Español](https://github.com/omegaup/omegaup/wiki/C%C3%B3mo-empezar-a-desarrollar)

* [Installing Development Environment VM](https://github.com/omegaup/omegaup/wiki/How-to-Set-Up-Your-Development-Environment-(English)#installing-development-environment-vm)
*  [Installing Development Environment on a Cloud VM](https://github.com/omegaup/omegaup/wiki/How-to-Set-Up-Your-Development-Environment-(English)#installing-development-environment-on-a-cloud-vm)
* [Codebase structure](https://github.com/omegaup/omegaup/wiki/How-to-Set-Up-Your-Development-Environment-(English)#codebase-structure)
* [How To Update Your Copy of omegaUp](https://github.com/omegaup/omegaup/wiki/How-to-Set-Up-Your-Development-Environment-(English)#how-to-update-your-copy-of-omegaup)
* [How To Make Changes To The Code](https://github.com/omegaup/omegaup/wiki/How-to-Set-Up-Your-Development-Environment-(English)#how-to-make-changes-to-the-code)


# Installing Development Environment VM #

* Install [Vagrant](http://www.vagrantup.com/downloads.html) and VirtualBox in your computer.
* Download the repository [omegaup/deploy](https://github.com/omegaup/deploy/archive/master.zip) and extract it in an empty directory.
* Run `vagrant up` and wait about 15 minutes while the VM is set up. Once that's finished, you can access omegaUp via [http://127.0.0.1:8080/](http://127.0.0.1:8080/) (you can change that in Vagrantfile if you want to) and via ssh running `vagrant ssh`.

Alternatively, you can watch these instructions being done in our videos:
* Windows:
    * [![omegaUp dev environment installation on Windows](https://img.youtube.com/vi/-8OO_y5MaJE/1.jpg)](https://www.youtube.com/watch?v=-8OO_y5MaJE)
* Linux:
    * [![omegaUp dev environment installation on Linux](https://img.youtube.com/vi/-Tn-BMMYUIg/1.jpg)](https://www.youtube.com/watch?v=-Tn-BMMYUIg)

# Installing Development Environment on a Cloud VM 

You can also install the dev environment on a VM running on the cloud and connect to it through SSH.

-   Sign up for a free trial account on any cloud computing service:
    -   [Google Cloud Platform](https://cloud.google.com/free/).
    -   [Amazon Web Services](https://aws.amazon.com/free/start-your-free-trial/).
    -   [Microsoft Azure](https://azure.microsoft.com/en-us/free/).
    -   [Alibaba Cloud](https://www.alibabacloud.com/campaign/free-trial).
-   Setup a linux machine and connect to it via SSH. **Important: Let username be `vagrant`**, otherwise create a new user `vagrant` after your machine is up and running and [add it to the sudoers file](https://superuser.com/a/120342).
-   Download the repository [omegaup/deploy](https://github.com/omegaup/deploy/archive/master.zip) and extract it in an empty directory.
-   Run the [linux-install.sh](https://github.com/omegaup/deploy/blob/master/linux-install.sh) script. This will take several minutes to complete.
-   Open `frontend/server/config.php` in a text editor and replace `define('OMEGAUP_URL', 'http://localhost');` with `define('OMEGAUP_URL', 'http://IP');` where `IP` is the IP address of your VM.
-   Open `http://IP` in your browser to access your omegaUp instance.

# Codebase structure #

omegaUp code can be found at `/opt/omegaup`. The dev installation has two user accounts preconfigured by default: `omegaup` (admin) y `user` (normal user). Their passwords `omegaup` and `user`, respectively.

These are the directories that we are actively using in the development:

* [frontend/server/controllers](https://github.com/omegaup/omegaup/tree/master/frontend/server/controllers): The controllers do the business logic and expose the server API.
* [frontend/server/libs](https://github.com/omegaup/omegaup/tree/master/frontend/server/libs): Libraries and utilities.
* [frontend/server/libs/dao](https://github.com/omegaup/omegaup/tree/master/frontend/server/libs/dao): Data Access Objects [DAO] and Value Objects [VO]. Classes used to represent database schemes and facilitate their use by the controllers.
* [frontend/templates](https://github.com/omegaup/omegaup/tree/master/frontend/templates): Smarty templates used to generate the HTML that is displayed to users. Also here are the internationalization files for English, Spanish and Portuguese.
* [frontend/www](https://github.com/omegaup/omegaup/tree/master/frontend/www): The complete contents of the Internet page.

For more details, see [here](https://github.com/omegaup/omegaup/wiki/Frontend).

# How To Update Your Copy of omegaUp #

Before you start making changes to the code, you should update the code to its latest version, that can be done by following [these steps](https://github.com/omegaup/omegaup/wiki/How-to-Update-Your-Local-Copy-of-omegaup-Before-Making-Changes).

# How To Make Changes To The Code #

When you have made changes that you wish to propose to omegaUp repository, follow [these steps](https://github.com/omegaup/omegaup/wiki/How-to-Make-a-Pull-Request-(English)).

# The Web App Is Not Showing My Changes!

You need to run `cd /opt/omegaup && yarn run dev`.

# Troubleshooting

Here we list some common problems that people encounter while installing the dev environment:

-   **"The box failed to unpackage properly"** The ".box" file probably didn't download correctly. In order to verify that's the case, run `md5sum <the .box file>` and verify that it matches the value listed in [MD5SUMS](https://cloud-images.ubuntu.com/xenial/current/MD5SUMS). Try downloading the .box file again on a more stable connection.

If you encounter any problems not covered in this section, please file an issue at [https://github.com/omegaup/deploy/issues](https://github.com/omegaup/deploy/issues) with your reproduction steps and the error message you are getting.

