You will need access to several software tools for this course, as well as an up-to-date web browser. You will have the option to use the Raspberry Pi computer we supply you with for this if you chose not to use a personal computer. In that case, any operating system specific instructions we provide for _Linux_ will apply for the Raspberry Pi as well, as it runs a lightweight (low computational cost) Linux distribution, [Raspbian](https://www.raspberrypi.org/documentation/raspbian/).  


In modern computing, we interface with the computers either through a [Graphical User Interface (GUI)](https://en.wikipedia.org/wiki/Graphical_user_interface) or a [Command-line user Interface (CLI)](https://en.wikipedia.org/wiki/Command-line_interface). We are all familiar with GUIs, this is how everybody interacts with computers and phones - apps on your phone, web browsers, and your computer file manager are all examples of GUIs, as is your computer Desktop. Less common, but extremely powerful in computing is the command-line interface used for accessing [command-line tools](https://github.com/alihanks/E11/wiki/Command-line-tools). We will focus on command-line methods for installing and running all of the software we discuss here, but in many cases, there will be a GUI alternative.

#### Table of Contents
* [Installation Guide](#install)
* [Terminal and Bash](#terminal)
* [Python](#python)
* [Git](#git)
* [Jupyter](#jupyter)
* [Text Editors and IDEs](#editors)
* [Configuring your environment](#environment)
* [Package Managers](#managers)

<a name="install"></a>
## Installation Guide
We will discuss all of the recommended software tools, several alternatives, and many resources for learning more about these tools in great detail in the following sections, but for simplicity, we summarize the general installation steps here.
### The Bash Shell
See the [Terminal and Bash](#terminal) section for a discussion of ways of accessing the Bash Shell command prompt using various terminal applications.
#### Linux
The default shell is usually Bash, but if your machine is set up differently you can run it by opening a terminal and typing `bash`. There is no need to install anything.
#### Mac OS
The default shell in all versions of macOS is Bash, so no need to install anything.
#### Windows
There are many options for how to use Bash Shell in windows, which we will discuss below, but our recommendation is to use the new official Windows Bash Shell. This does not currently come pre-installed. To install the Bash Shell:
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

### Python
There may already be a python version installed on your system. For example, Linux systems use python 2 and 3 for operating system programs. However, we recommend that you install python separately for your own purposes to avoid creating conflicts with the system versions of various python packages. We recommend using [Anaconda](https://www.anaconda.com/) for this. For _Windows_, _MacOS_, and _Linux_ you can [download a stand-alone installer](https://www.anaconda.com/distribution/#download-section) for Python 3.7 or 2.7. You should use the Python 3.7 installer (you can still make a dedicated python 2.7 environment later without installing Anaconda again).

#### Windows
Download the appropriate installer for Python 3 and install Anaconda and Python 3 using all of the defaults for installation, _except_ make sure to check **Add Anaconda to my PATH environment variable**. This will ensure that you can use [`conda`](https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html) - the command line Anaconda package manager tool - from your command prompt of choice. NOTE: You will see many Anaconda related instructions for Windows point you to the Anaconda prompt for installing packages with `conda`, but this is not necessary as long as Anaconda is in your `PATH`.  

You can check this with these steps:
1. Open your bash command prompt and type `echo $PATH`
2. You should then see something like `/Users/alihanks/anaconda3/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/opt/local/bin:/usr/local/bin` with `/Users/alihanks` replaced with your HOME environment (you can see what this is with `echo $HOME`.

#### Mac OS
Download the installer and install Anaconda and Python 3 using the defaults. Again, you can confirm that the Anaconda distribution has been added to your `PATH` following the same steps described for the Windows case.

#### Linux
The Linux installer is a shell script you will need to execute from the command line. So once you have downloaded the Python 3 installer, you will need to follow these steps.
1. From your terminal, navigate to the directory where the Anaconda installation script was downloaded, eg.
```
cd ~/Downloads
```
2. Run the script by typing `bash Anaconda3-` and then press **_tab_**. The full name of the script you downloaded should now appear. Now press **_Enter_**.
3. Follow the text-only prompts. To move through the text press **_Spacebar_**. Type `yes` and press **_Enter_** to approve the license and again to approve the default locations for the files. Type `yes` and press **_Enter_** to prepend Anaconda to your `PATH`.
4. You can check that your `PATH` was updated appropriately as described for the Windows case.

### Git
Check out this [comprehensive installation guide](https://www.atlassian.com/git/tutorials/install-git) for all three operating systems. In all cases, once you have installed git you should open your command prompt and configure your Git username and email. These details will then be associated with any commits you make.
```
$ git config --global user.name "Your Name"
$ git config --global user.email "your@email"
```

#### Linux
If Git is not already available on your machine you can try to install it via your distribution's package manager. For Debian/Ubuntu run 
```
$ sudo apt-get install git 
```
and for Fedora run 
```
$ sudo dnf install git.
```

#### Mac OS
There are options, but the easiest way is to download the latest stand-alone [Git for Mac](https://sourceforge.net/projects/git-osx-installer/files/) installer and follow the installation instructions.  
NOTE: Because this installer is not signed by the developer, you may have to right-click (control-click) on the .pkg file, click **_Open_**, and click **_Open_** on the pop-up window.  
NOTE: After installing Git, there will not be anything in your _`/Applications`_ folder, as Git is a command line program.

#### Windows
Git can be installed on Windows using the stand-alone [Git for Windows Installer](https://gitforwindows.org/). After starting the installer you will get the **_Git Setup_** wizard. You should follow the **Next** and **Finish** prompts to complete the installation. The default options should be appropriate. Be sure to keep "Use Git from the Windows Command Prompt" checked.



<a name="terminal"></a>
## Terminal and Bash

### Linux
All Linux distributions will come with a default terminal emulator and shell language - usually bash - along with several of the most common alternatives. The default terminal will generally be [_(Gnome) terminal_](https://help.gnome.org/users/gnome-terminal/stable/), [_KDE Konsole_](https://konsole.kde.org/), or [_xterm_](https://en.wikipedia.org/wiki/Xterm). A discussion of the top terminal emulators for Linux can be found [here](https://opensource.com/life/17/10/top-terminal-emulators).

### Mac OS
The default shell in all versions of MacOS is Bash, so no need to install anything. You access Bash from the pre-installed Terminal app, found in _Applications/Utilities_. There are several [alternatives](https://www.macobserver.com/news/mac-terminal-app-alternatives/) to the Mac Terminal available. The most commonly used alternative popular with developers is [_iTerm2_](https://www.iterm2.com/). Another option, which generally comes pre-installed, is [_xterm_](https://en.wikipedia.org/wiki/Xterm), accessed by running [_XQuartz_](https://www.xquartz.org/), found in _Applications/Utilities_, and selecting _Terminal_ from the _Applications_ menu or typing `Command N`.

### Windows
The default command line prompt for Windows uses Power Shell, you can access the command prompt by typing `cmd` in the start menu. To run terminal emulators that use Bash, you will need to install the [Bash Shell](https://www.windowscentral.com/how-install-bash-shell-command-line-windows-10) for Windows, Git Bash - which can be installed when installing [Git for Windows](https://git-scm.com/download/win), or use [Anaconda](https://www.anaconda.com/distribution/) to install unix/bash tools with `conda install m2-base`. Anaconda can be used to either through the default command prompt or the Anaconda prompt which comes with Anaconda. We will discuss Anaconda in more detail in the section on package managers.

<a name="python"></a>
## Python
There are several ways to install [Python](https://www.python.org/), including by simply downloading the installer from the website. As with any programming language, much of the utility of Python comes from the active developer community building and sharing code libraries. [Pip](https://pip.pypa.io/en/stable/) is the official package installer for Python, meaning you can use it to install any python library that is in the [Python Package Index](https://pypi.org/). For example, pip can be used to install commonly used python packages that are not part of the default python installation, such as [NumPy](https://www.numpy.org/), [Pandas](https://pandas.pydata.org/), [matplotlib](https://matplotlib.org/), etc.
```
$ pip install numpy
$ pip install pandas
$ pip install matplotlib
...
```
Generally speaking, developers of Python software will host the stable versions of their package through the python package index, making them installable using pip. It is often the case that to make use of newer packages, or newly implemented features of an established package, will require installing those packages from the source, but this can still generally be done using `pip install` in in the source directory - there will generally be package specific guidelines.  


It's useful to take a moment now to consider issues associated with using a wide variety of python packages. Most Python packages will depend on other python libraries: for example, a package like Pandas - which is a library focused on data structures and analysis - depends on NumPy - a library that adds support for large multi-dimensional matrices and the corresponding high-level mathematical operations. A given version of Pandas will, therefore, depend on a specific version of NumPy. If you then use pip to install another package that depends on a different version of NumPy, pip will overwrite the existing version, breaking your Pandas library. This is where tools like [virtualenv](https://virtualenv.pypa.io/en/stable/) can help, by allowing users to create isolated environments for package installation. More generally, a higher level package management tool that keeps track of dependencies and attempts to resolve issues, like [Anaconda](https://www.anaconda.com/), can come in handy. The above-mentioned packages would then be installed this way:
```
$ conda install numpy
$ conda install pandas
$ conda install matplotlib
```
Anaconda can be used both as your default package manager for python in place of pip, and as a tool for managing multiple virtual environments. Using Anaconda in place of pip comes with the caveat that the `conda` package index will not be as complete as pip, so some packages will not be available through conda. That said, you can use a mix of `conda install` and `pip install` commands to install the full set of libraries you want within a given [conda environment](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html).  

When developing your own python code base, it is important to specify the set of third-party libraries your code depends on before publishing or sharing your package. A standard way to do this is by including a `requirements.txt` file to specify the list of third-party packages your library depends on, which is then included during installation using `pip install -r requirements.txt`. The specific version of a third-party package can be specified, but there can still be issues with version conflicts higher up the chain (meaning related to the versions of packages required by those packages). It can be useful to instead specify a dedicated virtual environment, which can lock in the versions for any external python libraries and check for conflicts. One common way to do this is by sharing your [conda environment](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#sharing-an-environment) with a `.yml` file, though the limits of conda mentioned above can still lead to trouble (not all packages will be available through conda). Another option, which is often preferable, is to use [pipenv](https://pypi.org/project/pipenv/) to create your virtual environment with the full pip package index, the list of dependencies is then maintained with a `Pipfile`, and the versions are frozen in with a `Pipfile.lock` file. Check out this nice [discussion](https://realpython.com/pipenv-guide/) of the advantages of using pipenv, this [installation tutorial](https://docs.pipenv.org/en/latest/install/), and this [overview of virtual environments](https://docs.python-guide.org/dev/virtualenvs/) for more information.

<a name="git"></a>
## Git

<a name="jupyter"></a>
## Jupyter

<a name="editors"></a>
## Text Editors and IDEs

### Mac OS
You may also like [Xcode](https://apps.apple.com/us/app/xcode/id497799835?ign-mpt=uo%3D4&mt=12).

<a name="environment"></a>
## Configuring your environment

<a name="managers"></a>
## Package Managers
During this class, we will rely heavily on several programming tools, namely [Python](https://www.python.org/), [Git](https://git-scm.com/), and [Jupyter](https://jupyter.org/), along with many supporting Python and Unix packages. These tools can all be downloaded and installed separately for your operating system, and supporting Python and Unix packages can also often be installed or built from the source. However, most of these packages will contain interdependencies that are version specific, so it can become challenging to resolve conflicts. For this reason, a [Package Manager](https://en.wikipedia.org/wiki/Package_manager) is typically used to handle the installation of any necessary software packages and any corresponding dependencies (other software those packages rely on). However, in most cases, there will not be a single package manager able to handle all installations. So while you may use an OS-specific package manager to install tools like Python, to install python packages you would then use the python package manager, [pip](https://pip.pypa.io/en/stable/). **Note:** Pip usually gets installed along with python, but you can also install it yourself using [get-pip.py](https://pip.pypa.io/en/stable/installing/). 

There are often many package management tools to choose from. Generally, the major differences will be related to which software packages and versions a given manager maintains, and how they handle dependencies and conflicts between packages. We will discuss some of the more common tools for each operating system here. Package management and understanding your [environment](https://www.webopedia.com/TERM/E/environment.html) - specifically the significance of your [PATH](https://en.wikipedia.org/wiki/PATH_(variable)), will be discussed in more detail as we get into the installation details for specific tools (Python, Git, etc.). I will discuss some of the most widely used options for each operating system here, but a full list of package managers of all types for all systems can be found [here](https://en.wikipedia.org/wiki/List_of_software_package_management_systems).  


Most command-line based package managers will have similar command structures for installing (`<manager> install <package>`) and upgrading (`<manager> upgrade <package>` packages and for keeping the manager up-to-date `<manager> update` with package versions, etc. So, for example, if you are using Homebrew (this will be discussed in more detail below) you would use commands like:
```
$ brew update
$ brew upgrade
$ brew install git
$ brew upgrade git
```
NOTE: `<manager> upgrade` with no specified package will upgrade all installed packages maintained by the package manager.

### Linux
The open-source nature of Linux distributions means that package managers are a particularly attractive method for installing and managing software, as such tools will take care of package dependencies and version control to minimize conflicts, etc. Each Linux distribution will generally have a [distribution specific package manager](https://www.tecmint.com/linux-package-managers/) to maintain system tools, as well as unix shell and code development tools. The most common Linux family is Debian - used for Ubuntu, Linux Mint, Raspbian for Raspberry Pi computers, etc. - and these distributions typically use [APT](https://en.wikipedia.org/wiki/APT_(Package_Manager)). For example, if you wanted to install the _Firefox_ web browser and Python 3.6 on a computer running the Linux distribution, Ubuntu. Ubuntu uses APT, so this would look like
```
$ sudo apt-get update
$ sudo apt-get install firefox
$ sudo apt-get install python3.6
```
NOTE: we use sudo here to run as `root` - the superuser account with full administrative access.

Alternatively, the most popular package manager for Mac OS, [Homebrew](https://docs.brew.sh/Homebrew-on-Linux), can also be installed and used for Linux (and the [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/about)). The universality of this tool is appealing, but often package managers more closely tied to the operating system will have fewer issues.

### Mac
Because the Mac OS is proprietary software, open-source package management tools will be more limited and it may be preferable to install some of the necessary software through stand-alone installers or the [Mac App Store](https://www.apple.com/ca/osx/apps/app-store/) - the proprietary Apple software manager. That said, package management tools can do a good job of helping to handled dependencies and keep software updated. Because of the risk of incompatibility with system tools that are not handled by the package manager, it is generally recommended that you keep packages installed using package managers in a manager specific [path](https://en.wikipedia.org/wiki/Path_(computing)). However, some of the more popular package managers for Mac OS recommend using shared system paths (`/opt/local` or `/usr/local`) as specific package builds often work better in that case. In these cases, `/usr/local` is less likely to cause issues.  


The most highly recommended package manager for Mac OS is [Homebrew](https://brew.sh/). A helpful overview of how to use Homebrew and Homebrew Cask can be found [here](https://www.howtogeek.com/211541/homebrew-for-os-x-easily-installs-desktop-apps-and-terminal-utilities/). To [install Homebrew](https://www.howtogeek.com/211541/homebrew-for-os-x-easily-installs-desktop-apps-and-terminal-utilities/) from the command line type:
```
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
to install packages with Homebrew is then as simple as:
```
$ brew install <package>
```
NOTE: <> is used to indicate a place holder for your user-specific option. So if you wanted to use this instruction to install [`wget`](https://en.wikipedia.org/wiki/Wget) you would type:
```
$ brew install wget
```

### Windows
Similar to the Mac OS, the proprietary nature of Windows means that the [Windows Store](https://www.microsoft.com/en-us/store/apps/windows) and stand-alone installers can be preferable. Open-source package managers can still make installations easier, there is just a higher chance of failure. There are many [third-party package managers](https://techwiser.com/windows-package-manager/) to choose from for Windows. The most popular option, with the most maintained software packages and smooth integration with PowerShell, is [chocolatey](https://chocolatey.org/). To install, open the command prompt (`cmd.exe`) and type:
```
@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"
```
You can then use chocolatey with:
```
choco install <package>
```
