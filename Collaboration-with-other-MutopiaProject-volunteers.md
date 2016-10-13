# A use case: basic collaboration
You are transcribing a hymn, a piece for organ and vocals, and have started work on the organ transcription. Another user volunteers to transcribe the vocals. The development scenario described here allows you to use a branch in your cloned repository to share your work with your volunteer.

## Prerequisites
* You have read [[Setting up for Contributions using GITHUB|Setting-up-for-Contributions-via-GITHUB]]
* You have a GITHUB repository that has been forked from the [MutopiaProject](https://github.com/MutopiaProject/MutopiaProject) master branch.
* You have cloned the repository on your local machine.
* Your clone has its **upstream** remote pointing to [MutopiaProject](https://github.com/MutopiaProject/MutopiaProject).
* Your clone has its **origin** remote pointing to your forked repository on GITHUB.

### Definitions
To describe the suggested process, we use git on the command line on the local machine and GITHUB commands to pull contributed changes into the owner's repository. Here are some definitions we'll use throughout the discussion,

* **parent** - the repository from which all forks in this discussion originate ([MutopiaProject](https://github.com/MutopiaProject/MutopiaProject))
* **owner** - the person who owns the forked repository and the topic branch that will be used for sharing.
* **collaborator** - the volunteer, the person contributing to the forked repository
* **origin** - the GITHUB remote to which both **owner** and **collaborator** can push changes.

### Allowing collaboration
A forked repository has a special link with the parent repository. As the owner of the fork, you can push changes and, when a pull request is made and processed, those changes will be merged from the fork into the parent repository. These repositories are public and any GITHUB user can clone your repository in a read-only fashion. They cannot push changes to your repository without your express permission. There is an element of trust and you should feel free to revoke that trust if that trust is violated.

To make collaboration possible, the **owner** <a href="https://help.github.com/articles/inviting-collaborators-to-a-personal-repository/" target="_blank">invites the volunteer to be a collaborator to their fork</a> on GITHUB,
* select your forked repository
* select *Settings*
* select *Collaborators* (it will prompt you for your username and password)
* enter the GITHUB username of your collaborator
* select *Add collaborator*

This will cause GITHUB to send a message to your volunteer requesting confirmation of this collaboration. Once the volunteer accepts your invitation, that person is officially a **collaborator** to your repository and can push edits into it. *I repeat: your collaborator can push edits into your repository. You can revoke this privilege at any time.*

## **Owner** branch setup
The plan is to create a branch in the **owner** repository that, when development is complete, will be used in a pull request to the **parent**. During development, the **collaborator** and **owner** will share work on this branch. The first step is to create the shared development branch. To follow our use case, we'll call it "hymn":
```bash
$ git checkout master
$ git pull --rebase upstream master
$ git push origin master
$ git checkout -b hymn
$ # add and commit the folders and files for the hymn project
$ git push origin hymn
```
The first two commands simply make sure you start with the **master** branch, that it is current with the **parent** repository (typically called **upstream** in our suggested configuration). The ``push`` command to **master** branch on your **origin** remote insures that your clone is synchronized with GITHUB. Finally, the ``checkout -b`` command creates the branch **hymn** and moves you into that branch. After committing files for the project, the branch is pushed to the origin remote on GITHUB.

## **Collaborator** repository branch setup
The **collaborator** will need to clone the **owner** repository specifically for this shared project --- you cannot simply work within your main clone of the MutopiaProject. You can do this with either SSH or HTTPS using the *Clone or download* button in the **owner**'s GITHUB account. After copying the link to the clipboard,
```bash
$ git clone <paste-link-from-clipboard> hymn-project
$ # or use xclip if you have a scrollwheel posing as a pasting button:
$ git clone `xclip -sel clipboard -o` hymn-project
```
Here we have named our cloned repository **hymn-project** it should automatically create a remote called **origin** for you. This scenario does not use an **upstream** branch. The next step for the collaborator is to obtain the **hymn** branch into your clone.
```bash
$ cd hymn-project
$ git status
$ git branch -a
$ # you should see all branches in the repository
$ git checkout -b hymn origin/hymn
```
The last command is crucial. You are creating a local branch named "hymn" that will track the matching branch in the **origin** repository ("origin/hymn"). The ``checkout -b`` command instructs git to create the branch then move into it. You can use ``git status`` to check your location. Here is a handy git command that will describe what files are in this branch,
```bash
$ git status
$ # make sure you are in the hymn branch
$ git diff --name-only master
```
Basic setup is done! Time to collaborate.

## Collaborate
This is a suggested scenario and is considered *polite*. Even though the collaborator privilege allows edits to be pushed directly into the **owner**'s GITHUB repository you want to put the least amount of stress on the **owner**. The last thing you want is to cause some unnecessary merging. Let's walk through the **collaborator** side of the scenario,
```bash
$ git checkout hymn             # workon hymn
$ git pull --rebase origin hymn # get latest work
$ git checkout -b vocal-part    # a new branch for the vocal part
$ # collaborate: add, edit, commit, review, commit, etc.
$ git push origin vocal-part
```
At this point your files in the branch **vocal-part** have been pushed to the **owner**'s repository and your next step is to create a pull request. You may have already done this with other MutopiaProject files and it is the same here with one exception --- you want to request your that changes be pulled into the **hymn** branch of the owner's repository (the default is **master**).

[ image needed here ]

## For the owner: pulling the changes
A pull request is a request to merge changes from one branch into another. Simple as that. GITHUB will warn you if there are conflicts that will cause merging but, if you are careful with your process, you will not have to merge. (Especially since merge resolution isn't covered in this wiki!) You will get a pull request by email with a link to view it on GITHUB and, prior to pushing the big *Merge* button you should review these changes,
* Check the from- and into- branches so you don't accidentally merge into your **master** branch. In this scenario it should show a request to merge from **collaborator**/vocal-part into **hymn**.
* Check for merges or additional work you might have to do.
* Check the number of files, diffs, etc.
* Check that your collaborator didn't do anything fishy. You have the right to reject the pull request.

Once you, the **owner**, have processed the pull request you are now in the situation where the parent repository is out of sync with your cloned repository. No worries,
```bash
$ git checkout hymn
$ git pull --rebase origin hymn
```
## For the collaborator: after the pull
Once the **owner** has processed the pull request, your cloned repository should be synchronized in the same fashion as the **owner**. Make sure you are in the **hymn** branch!

