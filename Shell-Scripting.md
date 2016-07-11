> Progress
* https://wiki.hpcc.msu.edu/display/Bioinfo/Using+the+Nano+Editor
* Intro to shell scripting presentation
* http://swcarpentry.github.io//shell-novice/05-script.html

---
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

**The rest of the tutorial are conducted in a linux/unix Terminal session. In other words you must already be 
connected to a remote Unix machine at MGHPCC.**

## Typeset Conventions 

Command-line examples that you are meant to type into a terminal window will be shown indented in a constant-width font, e.g. 

    ls -lrh

Sometimes the accompanying text will include a reference to a Unix command. Any such text will also  be in a constant-width, boxed font. E.g.

>Type the `pwd` command again.

From time to time this documentation will contain [web links][] to pages that will help you find out more about certain Unix commands. Usually, the _first_ mention of a command or function will be a hyperlink to Wikipedia. Important or critical points will be styled like so:

>***This is an important point!***

[web links]: http://en.wikipedia.org/wiki/Hyperlink

### What is Shell Scripting?




## Editing small text files using nano editor ##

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




## Reference
*
*

<a rel="license" href="http://creativecommons.org/licenses/by/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by/4.0/">Creative Commons Attribution 4.0 International License</a> by [[Software Carpentry|http://swcarpentry.github.io//shell-novice/]].

| [[Previous Section| Computing Environment]] | [[This Section| The Unix Shell Bootcamp]] | [[Next Section|Submitting computing jobs to HPC using LSF]] | 
|:------------------------------------:|:--------------------------:|:--------------------------------------------:|
| [[Computing Environment]] | [[The Unix Shell Bootcamp]] | [[Submitting computing jobs to HPC using LSF]]|