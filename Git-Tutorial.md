>Progress
* + Cloning step 
* how to do .gitignore

## What is Git?
Git is a version control system that lets you track who made changes to what when and has options for easily updating a shared or public version of your code on [[github.com|https://github.com/]]. 

To start, you will need an account at [[github.com|https://github.com/]]. Basic GitHub accounts are free. We encourage you to create a GitHub account if you don't have one already. Please consider what personal information you'd like to reveal. For example, you may want to review these [[instructions for keeping your email address private|https://help.github.com/articles/keeping-your-email-address-private/]] provided at GitHub.

* The following site provides a nice 15 minute, hands-on tutorial for using git: http://try.github.com/
* The following git manual is much more comprehensive: http://git-scm.com/docs 

## Automated Version Control 
We'll start by exploring how version control can be used to keep track of what one person did and when. Even if you aren't collaborating with other people, automated version control is much better than this situation:

[![Piled Higher and Deeper by Jorge Cham, http://www.phdcomics.com/comics/archive_print.php?comicid=1531](https://github.com/Jeanielmj/bioinformatics-workshop/blob/master/fig/phd101212s.gif)](http://www.phdcomics.com)

"Piled Higher and Deeper" by Jorge Cham, http://www.phdcomics.com

We've all been in this situation before: it seems ridiculous to have multiple nearly-identical versions of the same document. Some word processors let us deal with this a little better, such as Microsoft Word's "Track Changes" or Google Docs' [version history](https://support.google.com/docs/answer/190843?hl=en).

Version control systems start with a base version of the document and then save just the changes you made at each step of the way. You can think of it as a tape: if you rewind the tape and start at the base document, then you can play back each change and end up with your latest version.

![Changes are saved sequentially](http://swcarpentry.github.io/git-novice/fig/play-changes.svg)

Once you think of changes as separate from the document itself, you can then think about "playing back" different sets of changes onto the base document and getting different versions of the document. For example, two users can make independent sets of changes based on the same document.

![Different versions can be saved](http://swcarpentry.github.io/git-novice/fig/versions.svg)

If there aren't conflicts, you can even play two sets of changes onto the same base document.

![Multiple versions can be merged](http://swcarpentry.github.io/git-novice/fig/merge.svg)

A version control system is a tool that keeps track of these changes for us and
helps us version and merge our files. It allows you to
decide which changes make up the next version, called a
[commit](http://swcarpentry.github.io/git-novice/reference.html#commit), and keeps useful metadata about them. The
complete history of commits for a particular project and their metadata make up
a [repository](http://swcarpentry.github.io/git-novice/reference.html#repository). Repositories can be kept in sync
across different computers facilitating collaboration among different people.

#### Some Basic VCS terminology
| Term | Definition|
|----------|:---------------------|
| repository | A storage area where a version control system stores the full history of commits of a project and information about who changed what, when.|
| remote | (of a repository) A version control repository connected to another, in such way that both can be kept in sync exchanging commits. |
| commit | To record the current state of a set of files (a change set) in a version control repository. As a noun, the result of commiting, i.e. a recorded change set in a repository. If a commit contains changes to multiple files, all of the changes are recorded together. |
| revision | A synonym for commit.|
| change set |A group of changes to one or more files that are or will be added to a single commit in a version control repository. |
| merge | (a repository): To reconcile two sets of changes to a repository. |
| conflict | A change made by one user of a version control system that is incompatible with changes made by other users. Helping users resolve conflicts is one of version control’s major tasks.
| resolve | To eliminate the conflicts between two or more incompatible changes to a file or set of files being managed by a version control system.|

#### Some Git Commands
|Git command	| Git behavior |
|----------|:---------------------|
| `status`|	Report the state of working tree
| `add` |	Required for each path before making a commit
| `commit` |	Store prepared changes in local revision history
| `rm` |	Prepare paths for deletion in next commit
| `mv` |	Prepare relocated content for next commit
| `clone` |	Acquire the entire history of a project locally for the first tim
| `branch` |	Create local context for commits
| `merge` |	Join branch histories and changes to working tree
| `log` |	No network required
| `push` |	Upload commit history to GitHub/centralized Git host
| `pull` |	Download and integrate GitHub repository history with local on
| `fetch` |	Download GitHub repository history with no other action

## Setting Up Git 
When we use Git on a new machine for the first time, we need to configure a few things. 

On a command line, Git commands are written as `git verb`,
where `verb` is what we actually want to do. Here's how
to set up new laptop:

~~~ {.bash}
$ git config --global user.name "Jeanie Lim"
$ git config --global user.email "jeanielmj@gmail.com"
~~~
(Please use your own name and email address. 
This user name and email will be associated with your subsequent Git activity, 
which means that any changes pushed to GitHub in a later lesson will include this information. 
If you are concerned about privacy, please review [GitHub's instructions for keeping your email address private](https://help.github.com/articles/keeping-your-email-address-private/).)

The commands we just ran above only need to be run once: the flag `--global` tells Git
to use the settings for every project, in your user account, on this computer.

You can check your settings at any time:
~~~ {.bash}
$ git config --list
~~~

You can change your configuration as many times as you want: just use the
same commands to update your email address or user name.

## Creating a Local Git Repository
Once Git is configured, we can start using it.
Let's create a directory for our work and then move into that directory:
~~~ {.bash}
$ mkdir rnaseq_workshop
$ cd rnaseq_workshop
~~~

Then we tell Git to make `rnaseq_workshop` a repository; a place where
Git can store versions of our files:
~~~ {.bash}
$ git init
~~~

If we use `ls` to show the directory's contents,
it appears that nothing has changed:

~~~ {.bash}
$ ls
~~~

But if we add the `-a` flag to show everything,
we can see that Git has created a hidden directory within `planets` called `.git`:

~~~ {.bash}
$ ls -a
~~~
~~~ {.output}
.	..	.git
~~~

Git stores information about the project in this special sub-directory.
If we ever delete it,
we will lose the project's history.

We can check that everything is set up correctly
by asking Git to tell us the status of our project:

~~~ {.bash}
$ git status
~~~
~~~ {.output}
# On branch master
#
# Initial commit
#
nothing to commit (create/copy files and use "git add" to track)
~~~

## Cloning an Existing Repository
The `git clone [URL]` command copies an existing Git repository.

As a convenience, cloning automatically creates a remote connection called origin pointing back to the original repository. This makes it very easy to interact with a central repository.

~~~ {.bash}
git clone http://github.com/Jeanielmj/fastqc_data
~~~

That creates a directory named “rnaseq_repo”, initializes a .git directory inside it, pulls down all the data for that repository, and checks out a working copy of the latest version. If you go into the new rnaseq_repo directory, you’ll see the project files in there, ready to be worked on or used. 

## Tracking Changes

## Ignoring Things

## Exploring History

## Remotes in GitHub

### Reference and Resources
* Git cheatsheet: https://services.github.com/kit/downloads/github-git-cheat-sheet.pdf
* [Interactive visualisation](http://ndpsoftware.com/git-cheatsheet.html) about the relationships between workspace, staging area, local repository, upstream repository, and the commands associated with each (with explanations).
* 

---
<a rel="license" href="http://creativecommons.org/licenses/by/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by/4.0/">Creative Commons Attribution 4.0 International License</a> by [[Software Carpentry|http://swcarpentry.github.io//shell-novice/]].
