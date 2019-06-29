We discuss all of the recommended software tools, several alternatives, and many resources for learning more about these tools in great detail in the [Software Overview](https://github.com/alihanks/E11/wiki/Software-Overview), but for simplicity, we summarize the recommended installation steps here.


#### Table of Contents
* [The Bash Shell](#bash)
* [Python](#python)
* [Git](#git)
* [Jupyter](#jupyter)
* [Text Editors](#editors)
* [Trouble-shooting](#issues)
* [References](#refs)

<a name="bash"></a>
## The Bash Shell
See the [Terminal and Bash](#terminal) section for a discussion of ways of accessing the Bash Shell command prompt using various terminal applications.

### Linux
The default shell is usually Bash, but if your machine is set up differently you can run it by opening a terminal and typing `bash`. There is no need to install anything.

### macOS
The default shell in all versions of macOS is Bash, so no need to install anything.

### Windows
There are many options for how to use Bash Shell in windows, which we will discuss below, but our recommendation is to use the new official Windows Bash Shell. This does not currently come pre-installed. To [install the Bash Shell](https://www.windowscentral.com/how-install-bash-shell-command-line-windows-10):
1. Open **_Settings_**.
2. Click on **_Update & security_**.
3. Click on **_For Developers_**.
4. Under "Use developer features", select the **_Developer mode_** option to setup the environment to install Bash and click **_Yes_** on the pop-up message box to turn on developer mode.
5. After the necessary components have been installed, you'll need to restart your computer.
6. Once your computer reboots, open **_Control Panel_**.
7. Click on **_Programs_**.
8. Click on **_Turn Windows features on or off_**.
9. Check the **_Windows Subsystem for Linux (beta)_** option and click **_OK_**.
10. Once the installation is complete, click the **_Restart now_** button to complete the task.

After your computer restarts, you will notice that Bash will not appear in the "Recently added" list of apps, this is because Bash isn't actually installed yet. Now that you have setup the necessary components, use the following steps to complete the installation of Bash:

1. Open Start, do a search for _bash.exe_, and press **Enter**.
2. On the command prompt, type `y` and press **Enter** to download and install Bash from the Windows Store.
3. Then you'll need to create a default UNIX user account. This account doesn't have to be the same as your Windows account. Enter the username in the required field and press **Enter** (NOTE: you can't use the username `admin`).
4. Close the _bash.exe_ command prompt.

Now that you completed the installation and setup, you can open the Bash tool from the Start menu like you would with any other app. 



<a name="python"></a>
## Python
There may already be a python version installed on your system. For example, Linux systems use python 2 and 3 for operating system programs. However, we recommend that you install python separately for your own purposes to avoid creating conflicts with the system versions of various python packages. We recommend using [Anaconda](https://www.anaconda.com/) for this. For _Windows_, _MacOS_, and _Linux_ you can [download a stand-alone installer](https://www.anaconda.com/distribution/#download-section) for Python 3.7 or 2.7. You should use the Python 3.7 installer (you can still make a dedicated python 2.7 environment later without installing Anaconda again) and check out their [Installation instructions](https://docs.anaconda.com/anaconda/install/) for more detailed guidelines.  

**NOTE:** We will not be using Anaconda for managing Python and related packages on the Raspberry Pi computers we will be working with. For these, we rely on the Raspbian [package manager](https://github.com/alihanks/E11/wiki/Software-Overview#managers) and system level python installations with pip. 

### Windows
Download the appropriate installer for Python 3 and install Anaconda and Python 3 using all of the defaults for installation, _except_ make sure to check **Add Anaconda to my PATH environment variable**. This will ensure that you can use [`conda`](https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html) - the command line Anaconda package manager tool - from your command prompt of choice. NOTE: You will see many Anaconda related instructions for Windows point you to the Anaconda prompt for installing packages with `conda`, but this is not necessary as long as Anaconda is in your `PATH`.  

You can check this with these steps:
1. Open your bash command prompt and type `echo $PATH`
2. You should then see something like `/Users/alihanks/anaconda3/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/opt/local/bin:/usr/local/bin` with `/Users/alihanks` replaced with your HOME environment (you can see what this is with `echo $HOME`.

### macOS
Download the installer and install Anaconda and Python 3 using the defaults. Again, you can confirm that the Anaconda distribution has been added to your `PATH` following the same steps described for the Windows case.

### Linux
The Linux installer is a shell script you will need to execute from the command line. So once you have downloaded the Python 3 installer, you will need to follow these steps.
1. From your terminal, navigate to the directory where the Anaconda installation script was downloaded, eg.
```
cd ~/Downloads
```
2. Run the script by typing `bash Anaconda3-` and then press **_tab_**. The full name of the script you downloaded should now appear. Now press **_Enter_**.
3. Follow the text-only prompts. To move through the text press **_Spacebar_**. Type `yes` and press **_Enter_** to approve the license and again to approve the default locations for the files. Type `yes` and press **_Enter_** to prepend Anaconda to your `PATH`.
4. You can check that your `PATH` was updated appropriately as described for the Windows case.


<a name="git"></a>
## Git
Check out this [comprehensive installation guide](https://www.atlassian.com/git/tutorials/install-git) for all three operating systems. In all cases, once you have installed git you should open your command prompt and configure your Git username and email. These details will then be associated with any commits you make.
```
$ git config --global user.name "Your Name"
$ git config --global user.email "your@email"
```
You will also want to make sure you have a [GitHub](https://github.com/) account. This is our chosen resource for [hosting](https://en.wikipedia.org/wiki/GitHub) our git repositories. There are associated desktop applications (GUIs) that GitHub provides to help with code commits, comments, making and managing branches, and pushing and pulling to and from GitHub. We will always provide command-line methods, but such interface tools can be useful.


### Linux
If Git is not already available on your machine you can try to install it via your distribution's package manager. For Debian/Ubuntu run 
```
$ sudo apt-get install git 
```
and for Fedora run 
```
$ sudo dnf install git.
```

### macOS
There are options, but the easiest way is to download the latest stand-alone [Git for Mac](https://sourceforge.net/projects/git-osx-installer/files/) installer and follow the installation instructions.  
NOTE: Because this installer is not signed by the developer, you may have to right-click (control-click) on the .pkg file, click **_Open_**, and click **_Open_** on the pop-up window.  
NOTE: After installing Git, there will not be anything in your _`/Applications`_ folder, as Git is a command line program.

### Windows
Git can be installed on Windows using the stand-alone [Git for Windows Installer](https://gitforwindows.org/). After starting the installer you will get the **_Git Setup_** wizard. You should follow the **Next** and **Finish** prompts to complete the installation. The default options should be appropriate. Be sure to keep "Use Git from the Windows Command Prompt" checked.


<a name="jupyter"></a>
## Jupyter Notebooks
We will be using [Jupyter Notebooks](https://jupyter-notebook.readthedocs.io/en/stable/notebook.html) for many of our in-class activities. Jupyter can be an extremely useful tool for interactive code development, testing, and documentation. The Jupyter package is actively maintained through GitHub, but the stable version is automatically installed when you install Python with Anaconda. It can also be installed using pip:
```
pip install --upgrade pip
pip install jupyter
```
or if you are maintaining both python 2 and python 3, you can install jupyter for a specific version with
```
python3 -m pip install --upgrade pip
python3 -m pip install jupyter
```
or by specifying the pip installer with
```
pip3 install jupyter
```

<a name="editors"></a>
## Text Editors
We go over text editors and IDEs much more detail [here](https://github.com/alihanks/E11/wiki/Software-Overview#editors), but in many of our examples for quickly editing text from the command-line, we will use [nano](https://www.nano-editor.org/docs.php). This comes pre-installed on macOS and Linux, and should be installed on Windows when you install Git. When working on your personal computer, you can always use an alternative, but it will be helpful to comfortable with the basics of `nano`, as it will come up when working with the Raspberry Pi computers.


<a name="issues"></a>
## Trouble-shooting
These installation instructions should cover the basics of getting the standard software you will need for this course installed on your system. However, when using the stand-alone installers for Windows, and in some cases macOS, there will sometimes be issues with where and how packages get installed that mean you run into trouble trying to use this new software from your standard command-line tool (Bash in the Mac Terminal or various command prompts in Windows).

For example, often when using Anaconda to install Python on Windows, when you then go to your command prompt and try to run `conda` or `python` commands, you will still get error messages telling you `command not found`, whereas if you open the Anaconda prompt you will be able run those commands, but if you try to use the Anaconda prompt to manage your git commits that is when you will get the `command not found` error. This is all an issue with your **`PATH`**. The Git Bash terminal installed with `git` will have the location of the git executable automatically added to the `PATH` environment variable in that shell environment, and the Anaconda prompt will automaically add the location for the `conda` and `python` packages to the `PATH` environment variable in that shell environment, but they won't know about each other. And possibly the _Windows Bash_ terminal will not know where to look for either of these tools. There are a few ways to address these issues directly for the local environment in your terminal app of choice, but this issue can be resolved globally adding to the `PATH` as described [here](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/):
0. Determine the path you would like to add.
   a. Anaconda: go to the Anaconda prompt and type `where python`; Git: open Git Bash and type `which git`
   b. You should get something like `C:\Users\jsmith\Anaconda3\python.exe`
   c. The path you want to add for Anaconda is then `C:\Users\jsmith\Anaconda3\`
1. Open the **_Start_** menu and search for `env`. Choose **"Edit the system environment variables"**.
2. Click the **_Environment Variables_** button near the bottom of the _System Properties_ pop-up window.
3. Under the _System Variables_ section (the lower half), find the row with _Path_ in the first column and click **_Edit..._**.
4. The _Edit environment variable_ window will appear. You can click **_New_** and type in the new path you want to add. From this screen, you can also edit or reorder the paths. You may want to move your new path to the top of this list.
5. Dismiss all of the dialogs by choosing **OK**.
6. You will need to restart any apps you want to pick up the new `PATH`, rebooting your computer will ensure that all apps pick up the change.
7. You can now check your `PATH` in the command or Anaconda prompt with `echo %PATH%` or in Power Shell with `$env:path` or in your Bash Shell with `echo $PATH`

In macOS a similar issue can come up, though it is unlikely, with the location of the Anaconda/Python installation not getting added to your bash `PATH` environment variable. This shouldn't be an issue for Git as it gets installed in `/usr/local/git`, and places a symlink into `/usr/local/bin`, which should already be in your `PATH`. If this is somehow not the case, these instructions would apply for Git as well, adding `/usr/local/git` to your `PATH`.  

You can check your path by opening a terminal and typing `echo $PATH`. Anaconda usually gets installed in your home directory: `$HOME/anaconda3`, you can check with `ls $HOME/anaconda3`. To add this to your Bash shell environment, you need to edit your `$HOME/.bashrc` file.
```
nano ~/.bashrc
```
and add the line 
```
export PATH=$HOME/anaconda3/bin:$PATH
```

<a name="refs"></a>
## References
* [Installing Windows Bash Shell](https://www.windowscentral.com/how-install-bash-shell-command-line-windows-10)
* [Installing Anaconda](https://docs.anaconda.com/anaconda/install/)
* [Introduction to `conda`](https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html)
* [Installing Git](https://www.atlassian.com/git/tutorials/install-git)
* [GitHub](https://github.com/), [GitHub Wikipedia page](https://en.wikipedia.org/wiki/GitHub)
* [Git for Mac](https://sourceforge.net/projects/git-osx-installer/files/), [Git for Windows](https://gitforwindows.org/)
* [Jupyter Notebooks](https://jupyter-notebook.readthedocs.io/en/stable/notebook.html)
* [Nano](https://www.nano-editor.org/docs.php)
* [Editing the Windows `PATH`](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/)


