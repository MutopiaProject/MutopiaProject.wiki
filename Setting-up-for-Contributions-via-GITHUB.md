# Introduction
[GIT](git-scm.org) is a source code management system (SCM) and GITHUB is a web-based tool for managing and sharing GIT repositories. SCM's are typically used for managing software projects but, due to the text-based nature of Lilypond, they work very nicely for this project. GITHUB help pages offer a substantial orientation to help you get started, this document is about a specific workflow for The Mutopia Project.

The process of updating using GIT/GITHUB is fairly straightforward. Since you cannot write directly into The Mutopia Project repository, you fork your own copy, and then use GIT on your local machine to clone (reproduce) that repository on your home computer. The cloning process will recreate the entire directory hierarchy of the project. You then make edits locally, check them in, and when you are done you push them to your forked GITHUB repository. Once this is done you make a request to The-Mutopia-Project to pull your changes into the project's master repository.

## Prerequisites
1. A GITHUB account. This provides you with some storage and the ability to access our repository.
2. A home machine with GIT installed.
3. Some amount of working space. Mutopia is growing but currently it is less than 100MB.

# Setting Up

## Fork the repository
[See this GITHUB article](https://help.github.com/articles/fork-a-repo) as a reference to create a fork of [The Mutopia Project](https://github.com/chrissawer/The-Mutopia-Project) repository.

## Create your local repository
The _git clone_ command is used to create a local copy of your fork. The following command creates a clone in a folder called _devo_.

```bash
$ git clone https://github.com/<your-name>/The-Mutopia-Project.git devo
$ cd devo/The-Mutopia-Project
```

The clone process may take some time depending on the speed of your internet connection. Note that your repository link is available from your repository page on GITHUB.

You now have a local copy but you still have some further setup to do. Use [the help files on GITHUB](https://help.github.com/) as a guide. For the following steps, your current working directory must somewhere in or under the repository folder. The following commands define an identity that will be used
when checking in your contributions and will appear in the log files.

```bash
$ git config --global user.name "John Doe"
$ git config --global user.email "johndoe@whatever.com"
```

or whatever obfuscation you desire. For example

```bash
$ git config --global user.email "johndoe at whatever dot com"
```

When you created your clone, it automatically created a _remote_ called _origin_ that will be used later
when you need to _push_ your changes to GITHUB. To _fetch_ changes in The-Mutopia-Project master repository, you need to create an _upstream remote_:

```bash
$ git remote add upstream https://github.com/chrissawer/The-Mutopia-Project.git
$ git remote -v # list your remotes
origin	git@github.com:glenl/The-Mutopia-Project.git (fetch)
origin	git@github.com:glenl/The-Mutopia-Project.git (push)
upstream	git@github.com:chrissawer/The-Mutopia-Project.git (fetch)
```

#The Workflow
Each time you work on a score, whether it is new or an update, you should follow this workflow:

![Mutopia Workflow](https://raw.github.com/glenl/mutils/master/images/mu_workflow.png)

The first step (A) is to synchronize your _master_ The-Mutopia-Project _master_. A _topic branch_ is then created (B) so your work can take place separately from the _master_. While working in a branch you make whatever file changes you need to make (C), _committing_ all your changes when done. You then (D) _push_ your branch to your _origin_ (your GITHUB fork) and finish by (E) submitting a pull request, designating your topic branch as the source.

##Synchronize with your local repository
Make sure you are in your master branch (not one of your topic branches), and fetch any upstream changes:

```bash
$ git checkout master
$ git fetch upstream
$ git merge upstream/master
```

##Create a topic branch for your work

```bash
$ git checkout master
$ git checkout -b devo-test
$ git branch -v # list your branches
```
The first _git checkout_ command simply switches to the master, the second does double duty by creating the branch and switching to it.

Once you are _in_ a branch all of the work you do is visible only in that branch. If you decide against the changes, you can simply delete the branch. If the work gets complicated or something else comes up you can create another branch off the master and work on that without affecting the devo-test branch. After making your changes, you commit your file into the branch of your repository

```bash
$ git commit whatever.ly
```

You will be prompted to enter a message to describe your changes.

###Pushing
Once you have completed your update, tested your changes, and committed the file, you are ready to push your changes to _your_ GITHUB master. Make sure you are in your devo-test branch before pushing:

```bash
$ git branch -v
$ git checkout devo-test # if necessary
$ git push origin devo-test
```
Notice that the push is to **your** origin, **not** the upstream repository (which you probably don't have push access to anyway.) The above push command moves all the changes you made in _devo-test_ and recreates the branch and changes in your GITHUB repository.

**Note for first-timers**: It is important (in this workflow) **not** to merge your changes into your repository's master.

Your last step is to go to your GITHUB account and issue the pull request to The-Mutopia-Project-Master, specifying your branch in the request.

All done. Thanks!

##Cleaning up
Once your pull request has been reviewed and processed, your changes will be merged into The-Mutopia-Project master repository. The next time you synchronize your repository master with the project repository (the first step of our workflow), your processed changes will be pulled into your local repository.

###Deleting your topic branch
Obviously destructive, it is recommended that you keep the branch around until the pull request has been processed.

The first step is to delete the local branch,

```bash
$ git branch -D devo-test
```
To delete the branch on _your_ GITHUB repository,

```bash
$ git push origin :devo-test
```

#Notes
If you were to create, edit, and push another file while you are in the branch you just pushed, a subsequent pull request will cause this edit to be merged with your previous pull request if it is still outstanding. Remember that branches are cheap and making a small set of changes in their own branch will prevent pulls from being merged.

The advantage to small sets of changes, pushed in branches, is that they can be closed quicker.