## [[The Unix Shell|http://swcarpentry.github.io//shell-novice/]] 

The Unix shell has been around longer than most of its users have been alive.
It has survived so long because it's a power tool
that allows people to do complex things with just a few keystrokes.
More importantly,
it helps them combine existing programs in new ways
and automate repetitive tasks
so they aren't typing the same things over and over again.
Use of the shell is fundamental to using a wide range of other powerful tools 
and computing resources (including "high-performance computing" supercomputers).
These lessons will start you on a path towards using these resources effectively.

> ## Prerequisites
>
> This lesson guides you through the basics of file systems and the
> shell.  If you have stored files on a computer at all and recognize
> the word “file” and either “directory” or “folder” (two common words
> for the same thing), you're ready for this lesson.
>
> If you're already comfortable manipulating files and directories,
> searching for files with `grep` and `find`, and writing simple loops
> and scripts, you probably won't learn much from this lesson.

> ## Getting ready
>
> You need to download some files to follow this lesson:
> 
> 1. Download [shell-novice-data.zip](https://github.com/swcarpentry/shell-novice/blob/gh-pages/shell-novice-data.zip) and move the file to your Desktop.
> 2. Unzip/extract the file (ask your instructor if you need help with this step). You should end up with a new folder called data-shell on your Desktop.
> 3. Open a terminal and type:
>
> ~~~ {.input}
> $ cd
> ~~~
>
> In the lesson, you will find out how to access the data in this folder.  

The tutorial assumes a Linux environment, so you need to set up your computer to the right environment. If you're on MAC OS or Linux, you should be all set to proceed to the topics section. If you're on windows, note that instead of: 
* `pwd`, you should use `echo %cd%` or simply `cd`
* `ls`, you should use `dir` which stands for _directory_

## Topics
1.  [Introducing the Shell](http://swcarpentry.github.io//shell-novice/00-intro.html)
2.  [Navigating Files and Directories](http://swcarpentry.github.io//shell-novice/01-filedir.html)
3.  [Working With Files and Directories](http://swcarpentry.github.io//shell-novice/02-create.html)
--
4.  [Pipes and Filters](http://swcarpentry.github.io//shell-novice/03-pipefilter.html)
5.  [Loops](http://swcarpentry.github.io//shell-novice/04-loop.html)
6.  [Shell Scripts](http://swcarpentry.github.io//shell-novice/05-script.html)
7.  [Finding Things](http://swcarpentry.github.io//shell-novice/06-find.html)

## Other Resources 
*   [Reference](http://swcarpentry.github.io//shell-novice/reference.html)
*   [Discussion](http://swcarpentry.github.io//shell-novice/discussion.html)
*   [Instructor's Guide](http://swcarpentry.github.io//shell-novice/instructors.html)
* **http://explainshell.com/** will dissect any shell command you type in and display help text for each piece.

## Answers to end-of-topic questions
### Navigating Files and Directories
1. Many ways to do the same thing: 9. `cd ..`
2. Relative path resolution: 4. `original pnas_final pnas_sub`
3.  `ls` reading comprehension: 4. Either #2 or #3 above, but not #1.

### Working With Files and Directories
1. Renaming files:
2. Moving and Copying:
3. Organizing Directories and Files:
4. Copy with Multiple Filenames:

### Pipes and Filters
### Loops
### Shell Scripts
### Finding Things

<a rel="license" href="http://creativecommons.org/licenses/by/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by/4.0/">Creative Commons Attribution 4.0 International License</a> by [[Software Carpentry|http://swcarpentry.github.io//shell-novice/]].
