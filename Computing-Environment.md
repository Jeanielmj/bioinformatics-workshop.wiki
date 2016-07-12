> ## Typeset Conventions 
> Command-line examples that you are meant to type into a terminal window will be shown indented in a constant-width font, e.g. 
>   ~~~{.bash}
>   ls -lrh`
>   ~~~
>Sometimes the accompanying text will include a reference to a Unix command. Any such text will also  be in a constant width, boxed font. E.g.
>
>Type the `pwd` command again.
>
>From time to time this documentation will contain [web links][] to pages that will help you find out more about certain >Unix commands. Usually, the _first_ mention of a command or function will be a hyperlink to Wikipedia. 

[web links]: http://en.wikipedia.org/wiki/Hyperlink
>
>## Assumptions
>
>From this point onwards we will assume very little apart from the following:
>
>1. You have access to a Unix/Linux system
>2. You know how to launch a terminal program on that system
>3. You have a home directory where you can create/edit new files 
>
>In the following documentation, we will also assume that the logged in user has a username 'username' or 'ml23a' and the home directory is located at `/home/username`.

---

## Unix Shell
A Unix/Linux shell is a command-line interpreter which provides a user interface for the Unix/Linux operating system. Users control the operation of a computer by submitting single commands or by submitting one or more commands via a shell script. Whatever you type at the command line is understood and interpreted by a program and then that program gives you an output after executing your command. This program that understands what you type is called the shell. Several common shell choices are available on MGHPCC:

|Shell     | Description |
|----------|:---------------------|
| bash | a Bourne-shell (sh) compatible shell with many newer advanced features as well |
| tcsh | an advanced variant on csh with all the features of modern shells
| zsh  | an advanced shell which incorprates all the functionality of bash, tcsh, and ksh combined |
| csh  | the original C-style shell

The default shell provided to MGHPCC users is the bash shell. To discover your current shell:
~~~ {.bash}
echo $SHELL
~~~~

## Environment Variables
Environment variables are a set of dynamically named values which can control the way running processes will behave on a computer. Many of the UNIX commands and tools require certain environment variables to be set. Many of these are set automatically for the users when they log in or load applications via the module command. To view your current set of environment variables do the following command:
~~~ {.bash}
env
~~~

Environment variables provide a way to influence the behaviour of software on the system. For example, the "LANG" environment variable determines the language in which software programs communicate with the user.

Environment variables consist of names that have values assigned to them. For example, on a typical system in the US we would have the value "en_US.UTF-8" assigned to the "LANG" variable.

To print the value of a variable:
~~~ {.bash}
echo $<NAME> # Eg. echo $HOME
~~~

Some Examples:
```bash
$ echo $USER
ml23a
$ echo $HOME
/home/ml23a
$ echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games
```
The last one shows the content of the `$PATH` environment variable, which displays a — colon separated — list of directories that are expected to contain programs that you can run. This includes all the the Unix commands, eg. `ls`, `cd`, `pwd`. These are files that live in directories which are run like programs (e.g. `ls` is just a special type of file in the `/bin` directory).

Knowing how to change your $PATH to include custom directories can be necessary sometimes (e.g. if you install some new bioinformatics software in a non-standard location).

## Modules 
A module manages environment variables needed to load a particular piece of software.

| Command  | Description |
|----------|:---------------------|
| module list | To see a list of modules that are currently loaded
| module avail | To see a list of modules that are available to be loaded
| module show <module_name> | To see what environment variables would be set/changed if you load a specific module
| module load <module_name> | To load a module
| module unload <module_name> | To unload a module

## Software/ Tools on HPC
MGHPCC servers have many bioinformatics programs/ softwares installed already.

The biocluster uses 'modules' to systematically organize, version control, and load software and libraries.

Try the command ` module ` to see all of your available options with the tool.

Try the command ` module avail ` to see all of the loaded modules on the server.

Or, click [here](http://wiki.umassrc.org/wiki/index.php/Provided_Software) for a complete list of available modules and module names.

## Reference
* https://wiki.hpcc.msu.edu/display/hpccdocs/Documentation+and+User+Manual#DocumentationandUserManual-ComputingEnvironment

| [[Previous Section| Connecting to MGHPCC]] | [[This Section|Computing Environment]] | [[Next Section|The Unix Shell Bootcamp]] | 
|:------------------------------------:|:--------------------------:|:--------------------------------------------:|
| [[Connecting to MGHPCC]] | [[Computing Environment]] | [[The Unix Shell Bootcamp]]|
  