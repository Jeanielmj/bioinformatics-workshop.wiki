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

## Tracking Changes
Let's create a file called `hello_world.sh`.
~~~ {.bash}
$ nano hello_world.sh
~~~

Type the text below into the `hello_world.sh` file:

~~~ {.output}
echo "hello"
~~~

`hello_world.sh` now contains a single line, which we can see by running:

~~~ {.bash}
$ cat hello_world.sh
~~~
~~~ {.output}
echo "hello"
~~~

We could also run the script on our command line:
~~~ {.bash}
$ bash hello_world.sh
~~~
~~~ {.output}
hello
~~~

If we check the status of our project again,
Git tells us that it's noticed the new file:

~~~ {.bash}
$ git status
~~~
~~~ {.output}
# On branch master
#
# Initial commit
#
# Untracked files:
#   (use "git add <file>..." to include in what will be committed)
#
#	hello_world.sh
nothing added to commit but untracked files present (use "git add" to track)
~~~

The "untracked files" message means that there's a file in the directory
that Git isn't keeping track of.
We can tell Git to track a file using `git add`:

~~~ {.bash}
$ git add hello_world.sh
~~~

and then check that the right thing happened:

~~~ {.bash}
$ git status
~~~
~~~ {.output}
# On branch master
#
# Initial commit
#
# Changes to be committed:
#   (use "git rm --cached <file>..." to unstage)
#
#	new file:   hello_world.sh
#
~~~

Git now knows that it's supposed to keep track of `hello_world.sh`,
but it hasn't recorded these changes as a commit yet.
To get it to do that,
we need to run one more command:

~~~ {.bash}
$ git commit -m "Added hello_world.sh"
~~~
~~~ {.output}
[master (root-commit) 3884d21] Added hello_world.sh
 1 file changed, 1 insertion(+)
 create mode 100644 hello_world.sh
~~~

When we run `git commit`,
Git takes everything we have told it to save by using `git add`
and stores a copy permanently inside the special `.git` directory.
This permanent copy is called a commit and its short identifier is `3884d21`
(Your commit may have another identifier.)

We use the `-m` flag (for "message")
to record a short, descriptive, and specific comment that will help us remember later on what we did and why.
If we just run `git commit` without the `-m` option,
Git will launch `nano` (or whatever other editor we configured as `core.editor`)
so that we can write a longer message.

[Good commit messages][commit-messages] start with a brief (<50 characters) summary of
changes made in the commit.  If you want to go into more detail, add
a blank line between the summary line and your additional notes.

If we run `git status` now:

~~~ {.bash}
$ git status
~~~
~~~ {.output}
# On branch master
nothing to commit, working directory clean
~~~

it tells us everything is up to date.
If we want to know what we've done recently,
we can ask Git to show us the project's history using `git log`:

~~~ {.bash}
$ git log
~~~
~~~ {.output}
commit 3884d21e3233b4645dabd0d81e651fe074bd8e73b
Author: Jeanie Lim <Jeanielmj@gmail.com>
Date:   Thu July 10 09:51:46 2016 -0400

    Added hello_world.sh
~~~

`git log` lists all commits  made to a repository in reverse chronological order.
The listing for each commit includes
the commit's full identifier
(which starts with the same characters as
the short identifier printed by the `git commit` command earlier),
the commit's author,
when it was created,
and the log message Git was given when the commit was created.

> ## Where Are My Changes? 
>
> If we run `ls` at this point, we will still see just one file called `hello_world.sh`.
> That's because Git saves information about files' history
> in the special `.git` directory mentioned earlier
> so that our filesystem doesn't become cluttered
> (and so that we can't accidentally edit or delete an old version).

Now suppose we want to add more information to the file.
(Again, we'll edit with `nano` and then `cat` the file to show its contents)

~~~ {.bash}
$ nano hello_world.sh
$ cat hello_world.sh
~~~
~~~ {.output}
echo "hello "
echo "world"
~~~

When we run `git status` now,
it tells us that a file it already knows about has been modified:

~~~ {.bash}
$ git status
~~~
~~~ {.output}
# On branch master
# Changes not staged for commit:
#   (use "git add <file>..." to update what will be committed)
#   (use "git checkout -- <file>..." to discard changes in working directory)
#
#	modified:   hello_world.sh
#
no changes added to commit (use "git add" and/or "git commit -a")
~~~

The last line is the key phrase:
"no changes added to commit".
We have changed this file,
but we haven't told Git we will want to save those changes
(which we do with `git add`)
nor have we saved them (which we do with `git commit`).
So let's do that now. It is good practice to always review
our changes before saving them. We do this using `git diff`.
This shows us the differences between the current state
of the file and the most recently saved version:

~~~ {.bash}
$ git diff
~~~
~~~ {.output}
diff --git a/hello_world.sh b/hello_world.sh
index b1e4199..f5113bb 100644
--- a/hello_world.sh
+++ b/hello_world.sh
@@ -1 +1,2 @@
-echo "hello"
-echo "hello "
+echo "world"
~~~

The output is cryptic because
it is actually a series of commands for tools like editors and `patch`
telling them how to reconstruct one file given the other.
If we break it down into pieces:

1.  The first line tells us that Git is producing output similar to the Unix `diff` command
    comparing the old and new versions of the file.
2.  The second line tells exactly which versions of the file
    Git is comparing;
    `b1e4199` and `f5113bb` are unique computer-generated labels for those versions.
3.  The third and fourth lines once again show the name of the file being changed.
4.  The remaining lines are the most interesting, they show us the actual differences
    and the lines on which they occur.
    In particular,
    the `+` markers in the first column show where we have added lines.

After reviewing our change, it's time to commit it:

~~~ {.bash}
$ git add hello_world.sh
$ git commit -m "Added second line in script"
$ git status
~~~
~~~ {.output}
[master 48a8ef3] Added second line in script
 1 files changed, 2 insertions(+), 1 deletions(-)
~~~

Git insists that we add files to the set we want to commit
before actually committing anything
because we may not want to commit everything at once.
(We have to run `git add <filename>`, before running `git commit`) 
For example,
suppose we're adding a few citations to our supervisor's work
to our thesis.
We might want to commit those additions,
and the corresponding addition to the bibliography,
but *not* commit the work we're doing on the conclusion
(which we haven't finished yet).

To allow for this,
Git has a special *staging area*
where it keeps track of things that have been added to
the current [change set](http://swcarpentry.github.io/git-novice/reference.html#change-set)
but not yet committed.

> ## Staging area 
> If you think of Git as taking snapshots of changes over the life of a
> project,
> `git add` specifies *what* will go in a snapshot
> (putting things in the staging area),
> and `git commit` then *actually takes* the snapshot, and
> makes a permanent record of it (as a commit).
> If you don't have anything staged when you type `git commit`,
> Git will prompt you to use `git commit -a` or `git commit --all`,
> which is kind of like gathering *everyone* for the picture!
> However, it's almost always better to
> explicitly add things to the staging area, because you might
> commit changes you forgot you made. (Going back to snapshots,
> you might get the extra with incomplete makeup walking on
> the stage for the snapshot because you used `-a`!)
> Try to stage things manually,
> or you might find yourself searching for "git undo commit" more
> than you would like!

![The Git Staging Area](http://swcarpentry.github.io/git-novice/fig/git-staging-area.svg)

Let's watch as our changes to a file move from our editor
to the staging area
and into long-term storage.
First,
we'll add another line to the file:

~~~ {.bash}
$ nano hello_world.sh
$ cat hello_world.sh
~~~
~~~ {.output}
echo "hello "
echo "world"
echo " !!!"
~~~
~~~ {.bash}
$ git diff
~~~
~~~ {.output}
diff --git a/hello_world.sh b/hello_world.sh
index f5113bb..0aea0d2 100644
--- a/hello_world.sh
+++ b/hello_world.sh
@@ -1,2 +1,3 @@
 echo "hello "
 echo "world"
+echo " !!!"
~~~

So far, so good:
we've added one line to the end of the file
(shown with a `+` in the first column).
Now let's put that change in the staging area
and see what `git diff` reports:

~~~ {.bash}
$ git add hello_world.sh
$ git diff
~~~

There is no output:
as far as Git can tell,
there's no difference between what it's been asked to save permanently
and what's currently in the directory.
However,
if we do this:

~~~ {.bash}
$ git diff --staged
~~~
~~~ {.output}
diff --git a/hello_world.sh b/hello_world.sh
index f5113bb..0aea0d2 100644
--- a/hello_world.sh
+++ b/hello_world.sh
@@ -1,2 +1,3 @@
 echo "hello "
 echo "world"
+echo " !!!"
~~~

it shows us the difference between
the last committed change
and what's in the staging area.
Let's save our changes:

~~~ {.bash}
$ git commit -m "Added third line in script"
~~~
~~~ {.output}
[master 7290a22] Added third line in script
 1 files changed, 1 insertions(+), 0 deletions(-)
~~~

check our status:

~~~ {.bash}
$ git status
~~~
~~~ {.output}
# On branch master
nothing to commit, working directory clean
~~~

and look at the history of what we've done so far:

~~~ {.bash}
$ git log
~~~
~~~ {.output}
commit 7290a22a3aabbdc02acadfe20c6d1628561d1983
Author: Jeanie Lim <jeanielmj@gmail.com>
Date:   Sun Jul 10 13:16:17 2016 -0400

    Added third line in script

commit 48a8ef31760f33a9eccb08c67fcb0d49d6d20182
Author: Jeanie Lim <jeanielmj@gmail.com>
Date:   Sun Jul 10 13:09:52 2016 -0400

    Added second line in script

commit 3984d210b9b6465776bd530da69c41a77d902367
Author: Jeanie Lim <jeanielmj@gmail.com>
Date:   Sun Jul 10 12:59:53 2016 -0400

    Added hello_world.sh
~~~

To recap, when we want to add changes to our repository,
we first need to add the changed files to the staging area
(`git add`) and then commit the staged changes to the
repository (`git commit`):

![The Git Commit Workflow](http://swcarpentry.github.io/git-novice/fig/git-committing.svg)

## Ignoring Things

## Remotes in GitHub

## Collaborating
## Cloning an Existing Repository
The `git clone [URL]` command copies an existing Git repository.

As a convenience, cloning automatically creates a remote connection called origin pointing back to the original repository. This makes it very easy to interact with a central repository.

~~~ {.bash}
git clone https://github.com/Jeanielmj/rnaseq_workshop.git
~~~

That creates a directory named “rnaseq_workshop.gitcd ”, initializes a .git directory inside it, pulls down all the data for that repository, and checks out a working copy of the latest version. If you go into the new rnaseq_repo directory, you’ll see the project files in there, ready to be worked on or used. 


## Open Science
## Licensing
## Citation 
## Hosting 

### Reference and Resources
* Git cheatsheet: https://services.github.com/kit/downloads/github-git-cheat-sheet.pdf
* [Interactive visualisation](http://ndpsoftware.com/git-cheatsheet.html) about the relationships between workspace, staging area, local repository, upstream repository, and the commands associated with each (with explanations).
* http://swcarpentry.github.io/git-novice/
* https://www.atlassian.com/git/tutorials/
* http://www.tutorialspoint.com/git/

---
<a rel="license" href="http://creativecommons.org/licenses/by/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by/4.0/">Creative Commons Attribution 4.0 International License</a> by [[Software Carpentry|http://swcarpentry.github.io//shell-novice/]].
