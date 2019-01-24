We've all done it. We are musicians first, git aficionados seventh or seventeenth. This section is all about trying to help you fix things you don't want to focus on.

# You can always start over
You don't have to give up, but the clone of your repository is just that. You can always start over. All that you really have to pay attention to is that you don't lose any of your work.

If you haven't pushed your changes from your local cloned repository to github:
 1. Rename your local repository folder
 2. re-clone a new local repository (see [Setting up for Contribution via GITHUB](https://github.com/MutopiaProject/MutopiaProject/wiki/Setting-up-for-Contributions-via-GITHUB).)

If you have pushed changes to your forked repository in github, it might be easiest to remove that repository and re-fork before cloning:
 1. Log into your GITHUB account
 2. Navigate to `Settings` from pulldown under your avatar icon at the top right.
 3. Select `Repositories` from the list on the left
 4. Select the repository to delete
 5. Verify that it is the correct repository and select `Settings` (tab menu near the gear icon)
 3. At the very bottom, in the danger zone, is the option to delete this repository

Again, before deleting, make sure you have no outstanding pull requests against this repository.

# Accidentally committing into the master branch
This happens often and is easy to fix. Just to get you oriented, if I do a simple log of a clean repository it will look something like this,
```bash
glenl@lola:~/work/mu$ git log --oneline -2   # Just the first 2 lines
d7ee7c9a (HEAD -> master, upstream/master, upstream/HEAD, origin/master) Correct 22 -> 23
b1e1781e Add Mutopia footer
```
The very latest commit into the repository is also the HEAD and it matches both upstream and origin master branches. The comment to the right is the commit message from the latest change. If I were to create a test file and commit, it would look like this,
```bash
# create a file in the master branch
glenl@lola:~/work/mu$ cat >foo.txt
This is only a test.
^d
# add and commit
glenl@lola:~/work/mu$ git add foo.txt
glenl@lola:~/work/mu$ git commit -m testing foo.txt
[master 78d14d6a] testing
 1 file changed, 1 insertion(+)
 create mode 100644 foo.txt
# now HEAD points to the commit we just made
glenl@lola:~/work/mu$ git log --oneline -3
78d14d6a (HEAD -> master) testing
d7ee7c9a (upstream/master, upstream/HEAD, origin/master) Correct 22 -> 23
b1e1781e Add Mutopia footer
```
The number to the left of the log entry is called a SHA-1 hash, usually abbreviated to just SHA, which is a hashed checksum that uniquely identifies the commit. You can see that the HEAD is now pointing the new commit (`78d14d6a`) and no longer matches origin or upstream. What you want to do is undo this commit and make it like it was before you committed the file.
```bash
# d7ee7c9a is taken from the log entry, it is where we started.
glenl@lola:~/work/mu$ git reset --soft d7ee7c9a
```
The reset command moves the HEAD back to the given commit location defined by the SHA. The `--soft` option tells git not to lose the file. If you were to look at the status, you should have this,
```bash
glenl@lola:~/work/mu$ git status
On branch master
Your branch is up to date with 'upstream/master'.

Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

        new file:   foo.txt
```
It is still staged to commit and that can be fixed by doing what the status message tells us,
```bash
glenl@lola:~/work/mu$ git reset HEAD foo.txt
glenl@lola:~/work/mu$ git status
On branch master
Your branch is up to date with 'upstream/master'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        foo.txt
```
Now the errant file is no longer tracked and we are free to create a new branch and commit properly,
```bash
glenl@lola:~/work/mu$ git checkout -b foo-branch
Switched to a new branch 'foo-branch'
glenl@lola:~/work/mu$ git add foo.txt
glenl@lola:~/work/mu$ git commit -m 'finally foo' foo.txt
[foo-branch 2f69ff48] finally foo
 1 file changed, 1 insertion(+)
 create mode 100644 foo.txt

glenl@lola:~/work/mu$ git log --oneline -3
2f69ff48 (HEAD -> foo-branch) finally foo
d7ee7c9a (upstream/master, upstream/HEAD, origin/master, master) Correct 22 -> 23
b1e1781e Add Mutopia footer
```
HEAD is pointing to the branch we have checked out (`foo-branch`). Now that all files are committed into our branch, when you switch back to your master and look at the log it is as clean as it was to begin with. You have essentially freed your file from the GIT entanglement.
```bash
glenl@lola:~/work/mu$ git checkout master
Switched to branch 'master'
Your branch is up to date with 'upstream/master'.
glenl@lola:~/work/mu$ git log --oneline -2
d7ee7c9a (HEAD -> master, upstream/master, upstream/HEAD, origin/master) Correct 22 -> 23
b1e1781e Add Mutopia footer
```
## What happens if you use the master branch for a pull request

We have said it is bad. Here is what will happen.

When we process your pull request we will modify the header elements. New submissions will get additional header elements (copyright footers, etc.), updates will have those header elements updated. Other elements may be modified so that the entry looks consistent on the website. For example, if you have defined a fancy title with your favorite font we will define a `mutopiaTitle` element that will match the rest of our archive. After building and reviewing, the contributed files and their changes are merged into the master branch.

Now let's say you made your changes in your master branch, made a pull request, and we have dutifully processed it. The upstream master (MutopiaProject) now differs from your local master because of our changes. If you were to update your repository (`git pull upstream master`) it would require a merge operation because of those differences. This would not have happened if you had used a separate branch.

---
_Have you fixed something you think belongs here? Add a section and describe your solution._
