You will need access to several software tools for this course, as well as an up-to-date web browser. You will have the option to use the Raspberry Pi computer we supply you with for this if you chose not to use a personal computer. In that case, any operating system specific instructions we provide for _Linux_ will apply for the Raspberry Pi as well, as it runs a lightweight (low computational cost) Linux distribution, [Raspbian](https://www.raspberrypi.org/documentation/raspbian/).

In modern computing, we interface with the computers either through a [Graphical User Interface (GUI)](https://en.wikipedia.org/wiki/Graphical_user_interface) or a [Command-line user Interface (CLI)](https://en.wikipedia.org/wiki/Command-line_interface). We are all familiar with GUIs, this is how everybody interacts with computers and phones - apps on your phone, web browsers, and your computer file manager are all examples of GUIs, as is your computer Desktop. Less common, but extremely powerful in computing is the command-line interface used for accessing [command-line tools](https://github.com/alihanks/E11/wiki/Command-line-tools). We will focus on command-line methods for installing and running all of the software we discuss here, but in many cases, there will be a GUI alternative.

#### Table of Contents
* [Terminal and Bash](#terminal)
* [Package Managers] (#managers)
* [Python](#python)
* [Git](#git)
* [Jupyter](#jupyter)
* [Text Editors and IDEs](#editors)
* [Configuring your environment](#environment)

<a name="terminal"></a>
## Terminal and Bash

### Linux
All Linux distributions will come with a default terminal emulator and shell language - usually bash - along with several of the most common alternatives. The default terminal will generally be [_(Gnome) terminal_](https://help.gnome.org/users/gnome-terminal/stable/), [_KDE Konsole_](https://konsole.kde.org/), or [_xterm_](https://en.wikipedia.org/wiki/Xterm). A discussion of the top terminal emulators for Linux can be found [here](https://opensource.com/life/17/10/top-terminal-emulators).

### Mac OS
The default shell in all versions of MacOS is Bash, so no need to install anything. You access Bash from the pre-installed Terminal app, found in _Applications/Utilities_. There are several [alternatives](https://www.macobserver.com/news/mac-terminal-app-alternatives/) to the Mac Terminal available. The most commonly used alternative popular with developers is [_iTerm2_](https://www.iterm2.com/). Another option, which generally comes pre-installed, is [_xterm_](https://en.wikipedia.org/wiki/Xterm), accessed by running [_XQuartz_](https://www.xquartz.org/), found in _Applications/Utilities_, and selecting _Terminal_ from the _Applications_ menu or typing `Command N`.

### Windows
The default command line prompt for Windows uses Power Shell, you can access the command prompt by typing `cmd` in the start menu. To run terminal emulators that use Bash, you will need to install the [Bash Shell](https://www.windowscentral.com/how-install-bash-shell-command-line-windows-10) for Windows, Git Bash - which can be installed when installing [Git for Windows](https://git-scm.com/download/win), or use [Anaconda](https://www.anaconda.com/distribution/) to install unix/bash tools with `conda install m2-base`. Anaconda can be used to either through the default command prompt or the Anaconda prompt which comes with Anaconda. We will discuss Anaconda in more detail in the section on package managers.

<a name="managers"/>
## Package Managers
During this class, we will rely heavily on several programming tools, namely [Python](https://www.python.org/), [Git](https://git-scm.com/), and [Jupyter](https://jupyter.org/), along with many supporting Python and Unix packages. These tools can all be downloaded and installed separately for your operating system, and supporting Python and Unix packages can also often be installed or built from the source. However, most of these packages will contain interdependencies that are version specific, so it can become challenging to resolve conflicts. For this reason, a [Package Manager](https://en.wikipedia.org/wiki/Package_manager) is typically used to handle the installation of any necessary software packages and any corresponding dependencies (other software those packages rely on). However, in most cases, there will not be a single package manager able to handle all installations. So while you may use an OS-specific package manager to install tools like Python, to install python packages you would then use the python package manager, [pip](https://pip.pypa.io/en/stable/). **Note:** Pip usually gets installed along with python, but you can also install it yourself using [get-pip.py](https://pip.pypa.io/en/stable/installing/). 

There are often many package management tools to choose from. Generally, the major differences will be related to which software packages and versions a given manager maintains, and how they handle dependencies and conflicts between packages. We will discuss some of the more common tools for each operating system here. Package management and understanding your [environment](https://www.webopedia.com/TERM/E/environment.html) - specifically the significance of your [PATH](https://en.wikipedia.org/wiki/PATH_(variable)), will be discussed in more detail as we get into the installation details for specific tools (Python, Git, etc.). I will discuss some of the most widely used options for each operating system here, but a full list of package managers of all types for all systems can be found [here](https://en.wikipedia.org/wiki/List_of_software_package_management_systems).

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
Similar to the Mac OS, the proprietary nature of Windows means that the [Windows Store](https://www.microsoft.com/en-us/store/apps/windows) and stand-alone installers can be preferable. Open-source package managers 

a discussion of the top [package managers for windows](https://techwiser.com/windows-package-manager/).

<a name="python"/>
## Python

<a name="git"/>
## Git

<a name="jupyter"/>
## Jupyter

<a name="editors"/>
## Text Editors and IDEs

### Mac OS
You may also like [Xcode](https://apps.apple.com/us/app/xcode/id497799835?ign-mpt=uo%3D4&mt=12).

<a name="environment"/>
## Configuring your environment