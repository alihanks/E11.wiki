# Terminal Emulators and Bash Shell
For this class, you will be using many command-line tools. This requires that you become familiar with using a command line **shell** such as the Unix Shell or PowerShell, .i.e. the user interface for accessing the operating system services. We will focus on **Bash**, as it is generally the most commonly used Unix Shell language, and the default for the Raspberry Pi computers we will be working with. Therefore, all of our instructions and examples will assume the use of Bash. However, if you are already familiar with an alternative or have a different preference, you may choose to use the shell language of your choice, on the understanding that any related support needed must be found elsewhere. You can check out a somewhat outdated but pretty extensive comparison of the many command shell options [here](https://en.wikipedia.org/wiki/Comparison_of_command_shells).

On all operating systems, the command line will be accessible via a terminal emulator of some type, and these can be located via the applications menu or search bar. There are a variety of terminal applications to choose from with various advantages (search capabilities, tabs, etc.). I will point out the most common options here, but I encourage you to explore alternatives that may provide additional developer features.

### Linux
The default shell for most Linux distributions is Bash. Generally, you access the command line (bash shell) using the [_(Gnome) terminal_](https://help.gnome.org/users/gnome-terminal/stable/), [_KDE Konsole_](https://konsole.kde.org/), or [_xterm_](https://en.wikipedia.org/wiki/Xterm). If your system default is not bash, you can switch to bash from your terminal app of choice by opening a terminal and typing `bash`.

### Windows
The default shell language for Windows is PowerShell, which has all of the functionality we need, but will not be focused on during this course. These days Windows 10 also has other command-line tools available for developers. These include a new (in beta) [Bash Shell](https://www.windowscentral.com/how-install-bash-shell-command-line-windows-10), which uses _Windows subsystem for Linux_ to give users a command line emulator for Bash and some basic linux tools, but will be limited relative to Power Shell when attempting to do more advanced scripting. Alternatively, there are Git Bash, which can be installed when installing Git for Windows (see Wiki page on Git) and the Anaconda prompt, which can be made to emulate the Unix Shell by installing the _m2-base_ package with `conda install m2-base`. The native Windows terminal emulator is the command prompt, accessed by opening the start menu, typing `cmd`, and hitting enter. Like the Anaconda prompt, this will default to PowerShell, but can be used as a bash shell using conda in the same way: `conda install m2-base`. We discuss the specifics of using conda for all your installations in [Software installations](https://github.com/alihanks/E11/wiki/Software-Installation). Finally, there is now a [Windows Terminal](https://devblogs.microsoft.com/commandline/introducing-windows-terminal/) that can be used to run any shell/app/tool you like, including all those we have mentioned here.

### Mac
The default shell for Mac is bash. You can access the command-line via the Terminal program in the _Application/Utilities_ folder which comes pre-installed. Other terminal emulators available for Mac include xterm (accessed through XQuarty in the Utilities folder) or [iTerm2](https://www.iterm2.com/).

# Shell Commands
A detailed set of lessons and exercises can be found through [Software Carpentry](http://swcarpentry.github.io/shell-novice/).   

During this course, you will be expected to be comfortable with the key points from these lessons:
* [1 - Introducing the Shell](http://swcarpentry.github.io/shell-novice/01-intro/index.html)
    * A shell is a program whose primary purpose is to read commands and run other programs.
    * The shell’s main advantages are its high action-to-keystroke ratio, its support for automating repetitive tasks, and its capacity to access networked machines.
    * The shell’s main disadvantages are its primarily textual nature and how cryptic its commands and operation can be.
* [2 - Navigating Files and Directories](http://swcarpentry.github.io/shell-novice/02-filedir/index.html)
    * The file system is responsible for managing information on the disk.
    * Information is stored in files, which are stored in directories (folders).
    * Directories can also store other directories, which forms a directory tree.
    * `cd path` changes the current working directory (**cwd**).
    * `ls path` prints a listing of a specific file or directory; `ls` on its own lists the cwd
    * `pwd` prints the user’s cwd.
    * `/` on its own is the root directory of the whole file system.
    * A relative path specifies a location starting from the current location.
    * An absolute path specifies a location from the root of the file system.
    * Directory names in a path are separated with `/` on Unix, but `\` on Windows.
    * `..` means ‘the directory above the current one’; `.` on its own means 'the cwd’.
* [3 - Working With Files and Directories](http://swcarpentry.github.io/shell-novice/03-create/index.html)
    * `cp old new` copies a file.
    * `mkdir path` creates a new directory.
    * `mv old new` moves (renames) a file or directory.
    * `rm path` removes (deletes) a file.
    * `*` matches zero or more characters in a filename, so `*.txt` matches all files ending in `.txt`.
    * `?` matches any single character in a filename, so `?.txt` matches `a.txt` but not `any.txt`.
    * Use of the Control key may be described in many ways, including `Ctrl-X`, `Control-X`, and `^X`.
    * The shell does not have a trash bin: once something is deleted, it’s really gone.
    * Most files’ names are `something.extension`. The extension isn’t required, and doesn’t guarantee anything, but is normally used to indicate the type of data in the file.
    * Depending on the type of work you do, you may need a more powerful text editor than Nano.
* [4 - Pipes and Filters](http://swcarpentry.github.io/shell-novice/04-pipefilter/index.html)
    * `cat` displays the contents of its inputs.
    * `head` displays the first 10 lines of its input.
    * `tail` displays the last 10 lines of its input.
    * `sort` sorts its inputs.
    * `wc` counts lines, words, and characters in its inputs.
    * `command > file` redirects a command’s output to a file (overwriting any existing content).
    * `command >> file` appends a command’s output to a file.
    * `<` operator redirects input to a command
    * `first | second` is a pipeline: the output of the first command is used as the input to the second.
    * The best way to use the shell is to use pipes to combine simple single-purpose programs (filters).
* [7 - Finding Things](http://swcarpentry.github.io/shell-novice/07-find/index.html)
    * `find` finds files with specific properties that match patterns.
    * `grep` selects lines in files that match patterns.
    * `--help` is an option supported by many bash commands, and programs that can be run from within Bash, to display more information on how to use these commands or programs.
    * `man command` displays the manual page for a given command.
    * `$(command)` inserts a command’s output in place.
