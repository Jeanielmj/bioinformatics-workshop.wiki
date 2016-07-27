> Progress
* http://swcarpentry.github.io/shell-novice/
* Shell Scirpting!!

---

> **This tutorial are conducted in a linux/unix Terminal session. In other words you must already be 
connected to a remote Linix machine at MGHPCC.**

The computer cluster at MGHPCC are built up of hundreds or thousands of Linux machines connected together with a network, shared storage and softwares. To leverage the environment for "big" computing tasks, we need to first learn some special tools, Linux command, shell scripting, and LSF commands,  to "communicate" with the cluster. 

## Unix/ Linux Shell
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

## Recap: Linux/Unix Commands
### Navigating Files and Directories

|Command     | Description |
|----------|:---------------------|
| `echo $HOME` |
| `ls` | list files and directories
|`ls -a` |	list all files and directories
|`mkdir` |	make a directory
|`cd` <directory> |	change to named directory
| `cd` |	change to home-directory
|`cd ~`|	change to home-directory
|`cd ..`|	change to parent directory
|`pwd`|	display the path of the current directory

### Working With Files and Directories

|Command     | Description |
|----------|:---------------------|
| `cp file1 file2` |	copy file1 and call it file2
|`mv file1 file2` |	move or rename file1 to file2
|`rm file` |	remove a file
|`rmdir <directory>`| 	remove a directory

### Closer Look into Files

|Command     | Description |
|----------|:---------------------|
|`cat file`|	display a file
|`less file`|	display a file a page at a time
|`head file`|	display the first few lines of a file
|`tail file`|	display the last few lines of a file
|`grep _'keyword'_ file`|	search a file for keywords
|`wc <file>`| count number of lines/words/characters in file

### Redirection and Piping

|Command     | Description |
|----------|:---------------------|
|`command > file`|	redirect standard output to a file
|`command >> file`|	append standard output to a file
|`command < file`|	redirect standard input from a file
|`command1 | command2`|	pipe the output of command1 to the input of command2
|`cat file1 file2 > file0`|	concatenate file1 and file2 to file0
|`sort`|	sort data
|`who`|	list users currently logged in

## Editing small text files using nano editor
Nano is a lightweight editor installed on most Unix systems. There are many more powerful editors (such as 'emacs' and 'vi'), but these have steep learning curves. Nano is very simple. You can edit (or create) files by typing:

~~~ {.bash}
nano opening_lines.txt
~~~

You should see the following appear in your terminal:

![](http://korflab.ucdavis.edu/Unix_and_Perl/nano2.png)

Once nano is running, you can type stuff into it and move around with the arrow keys. (The mouse won’t work, sorry. That’s attached to your local computer, which doesn’t send mouse information to the remote computer – UNIX was invented before mice.) 
The bottom of the nano window shows you a list of simple commands which are all accessible by typing 'Control' plus a letter. E.g. Control + X exits the program.
Try typing something, then hitting “CTRL-X”. It will ask you if you REALLY want to save... type “y” for Yes. It will again ask you if you want to save the file under the given filename, hit "ENTER".

And that’s it, you’re done! You’ve edited your first text file!

---

## Shell Scripting

We are finally ready to see what makes the shell such a powerful programming environment. We are going to take the commands we repeat frequently and save them in files so that we can re-run all those operations again later by typing a single command. For historical reasons, a bunch of commands saved in a file is usually called a **shell script**, but make no mistake: these are actually small programs.

We are going to write a shell script that runs a series of commands for a fixed set of files

### Pipeline

### Environment of a Shell

<a rel="license" href="http://creativecommons.org/licenses/by/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by/4.0/">Creative Commons Attribution 4.0 International License</a> by [[Software Carpentry|http://swcarpentry.github.io//shell-novice/]].

| [[Previous Section| Computing Environment]] | [[This Section| The Unix Shell Bootcamp]] | [[Next Section|Submitting computing jobs to HPC using LSF]] | 
|:------------------------------------:|:--------------------------:|:--------------------------------------------:|
| [[Computing Environment]] | [[The Unix Shell Bootcamp]] | [[Submitting computing jobs to HPC using LSF]]|