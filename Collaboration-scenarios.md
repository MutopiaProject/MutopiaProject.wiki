# Synopsis
This wiki outlines scenarios that can be used to share development between other users.

# Basic collaboration
If you have a piece that you've developed and need more than simple advice, you need broad changes and you have a volunteer who would like to help. The development scenario described here allows you to use a branch in your cloned repository to share your work with another user.

## Prerequites

* You have a repository that has been forked from the MutopiaProject master branch.
* You have cloned the repository on your local machine.
* You have a branch in which your piece is partially developed.

## Sharing development
This section describes a full round-trip of development with a user you've enlisted to help you. It uses git on the command line on the local machine as well as the github commands that help pull contributed changes into your repository. Here are some definitions that we'll use throughout the discussion,

**parent** - the mother ship repository from which all forks in this discussion originate (MutopiaProject)
**owner** - the person who owns the repository and the topic branch that will be used for sharing.
**collaborator** - the one contributing to your repository
**origin** - the name of the remote to which both **owner** and **collaborator** can push changes.

### Allowing collaboration
A forked repository has a special link with the main repository. As the owner of the fork, you can push changes and, when a pull request is made and processed, those changes will be merged into the parent repository. A **collaborator** can clone but not fork a forked repository so the **owner** needs to allow collaboration. Fortunately this can be done at a branch level:

[**owner**] On GITHUB,
* select your repository
* select *Settings*
* select *Collaborators* (it will prompt you for your username and password)
* enter the GITHUB username of your collaborator
* select *Add collaborator*

This will send a message **collaborator** and you will be notified when they accept.

