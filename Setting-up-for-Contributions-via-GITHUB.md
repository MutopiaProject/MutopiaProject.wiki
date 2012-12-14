## Introduction
[GIT](git-scm.org) is a source code management system (SCM) and GITHUB is a web-based tool for managing and sharing GIT repositories. SCM's are typically used for managing software projects but, due to the text-based nature of Lilypond, they work very nicely for this project. GITHUB help pages offer a substantial orientation to help you get started, this document is about a specific workflow for The Mutopia Project.

The process of updating using GIT/GITHUB is fairly straightforward. Since you cannot write directly into The Mutopia Project repository, you fork your own copy, and then use GIT on your local machine to clone (reproduce) that repository on your home computer. The cloning process will recreate the entire directory hierarchy of the project. You then make edits locally, check them in, and when you are done you push them to your forked GITHUB repository. Once this is done you make a request to The-Mutopia-Project to pull your changes into the project's master repository.

## Prerequisites
1. A GITHUB account. This provides you with some storage and the ability to access our repository.
2. A home machine with GIT installed and access to a command line.
3. Some amount of working space. Mutopia is growing but currently it is less than 100MB.

## Setting Up
### Fork the repository
On your account at GITHUB.com, create a fork ([see this GITHUB help](https://help.github.com/articles/fork-a-repo)) of [The Mutopia Project](https://github.com/chrissawer/The-Mutopia-Project) repo.

### Create your local repository
1. Create a development folder to hold the repository (for this article, it is called _devo_).
2. Use git to clone the repository

On linux, this looks like this:

```bash
    $ mkdir devo
    $ git clone https://github.com/<your-name>/The-Mutopia-Project.git devo
    $ cd devo/The-Mutopia-Project
```

The clone process may take some time depending on the speed of your internet connection. Note that your repository link is available from your repository page on GITHUB.

You now have a local copy but you still have some further setup to do. Use [the help files on GITHUB](https://help.github.com/) as a guide. For the following steps, your current working directory must somewhere in or under the repository folder. You will need at least the following:

```bash
    $ git config --global user.name "John Doe"
    $ git config --global user.email "johndoe@whatever.com"
    $ git remote add upstream https://github.com/chrissawer/The-Mutopia-Project.git
```

**Notes:**
+ Your user.name and user.email will identify you in the changes you make on Lilypond files and will appear in log files. You have the option of obfuscating your email (i.e., johndoe at whatever dot com) or not configuring an email at all. This can be changed by you at any time but once a log message is created with these setting and the file is pulled into the master repository, the log message and attribution cannot be changed.

+ The "upstream" remote is the name you will use later for synchronizing your forked repository with the Mutopia Project master. I chose the name "upstream" but you can name the remote what you wish.

+ When a clone is created the default name is "origin" and this name can be changed as well. You can look at how your remotes are configured:

```bash
    $ git remote -v
    origin	git@github.com:glenl/The-Mutopia-Project.git (fetch)
    origin	git@github.com:glenl/The-Mutopia-Project.git (push)
    upstream	git@github.com:chrissawer/The-Mutopia-Project.git (fetch)
```

###Create a topic branch for your work
When you created a fork of the remote repository, GIT created a default branch named _master_. You should strive to keep the _master_ branch a true mirror of the remote repository. This is best done by employing branches. The process of a complete edit session is,

1. Create a branch
2. Switch to that branch
3. Update and test one or more lilypond files
4. Commit your changes
5. Using GIT, push your branch to your origin
6. Issue a pull request

Let's assume an update of Johann Andre's Sonatine. Here are the first 2 steps:

```bash
    $ git branch AndreJ-updates
    $ git checkout AndreJ-updates
    Switched to branch 'AndreJ-updates'
    $ cd ftp/AndreJ/O34/andre-sonatine
```

Once you are _in_ a branch all of the work you do is visible only in that branch. If you decide against the changes, you can simply delete the branch. If the work gets complicated or something else comes up you can create another branch off the master and work on that without affecting the AndreJ-updates branch. Once you have completed your update and tested your changes, you commit the file and push it to _your_ GITHUB master:

```bash
    $ git commit andre-sonatine.ly
    <enter commit comment for the log file>
    $ git push origin AndreJ-updates
```

###Pushing
Once you are _in_ a branch all of the work you do is visible only in that branch. If you decide against the changes, you can simply delete the branch. If the work gets complicated or something else comes up you can create another branch off the master and work on that without affecting other branches. Once you have completed your update and tested your changes, you commit the file and push it to _your_ GITHUB master:

```bash
    $ git commit andre-sonatine.ly
    <enter the log file comment>
    $ git push origin AndreJ-updates
```

Your last step is to go to your GITHUB account and issue the pull request to The-Mutopia-Project-Master, specifying your branch in the request. It is recommended that you keep the branch around until the pull request has been processed. Deleting the branch is a 2-step process --- delete the local branch, delete the origin branch by pushing:

```bash
    $ git branch -d AndreJ-updates
    $ git push origin :AndreJ-updates
```

**Note**: If you were to create, edit, and push another file while you are in the branch you just pushed, a subsequent pull request will cause this edit to be merged with your previous pull request if it is still outstanding. Remember that branches are cheap and making each change in its own branch will prevent pulls from being merged.

##Keeping your local repository current
You will want to occasionally synchronize your local repository to the remote main. This is done with the following set of git commands.

```bash
    $ git checkout master
    $ git fetch upstream
    $ git merge upstream/master
```

Be careful not to merge from upstream into one of your working branches. The second 2 commands (fetch/merge) can be done at the same time with 'git pull' but I prefer the single commands.