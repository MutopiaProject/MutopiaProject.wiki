# Got a quick edit? Try this.
Here is the typical workflow for submitting a fix for an existing file in the Mutopia Project:

1. Synchronize your repository --- your cloned workspace --- with Mutopia.
2. Create a branch and switch/check-out that branch.
3. Make your edits and commit.
4. Push your branch to your repository.
5. Create the pull request.

This isn't so bad, especially if you have many changes or perhaps you are updating from an older revision of LilyPond and might need to do more extensive testing or review. But what about the case where you have a simple change where all of the above seems a little excessive?

## An example of an errant file and a quick-fix solution

A contributor recently notified me of a fix to a piece that I had transcribed around 4 years ago. Granted, I sometimes transcribe on autopilot but I understand how I got this slur wrong:

![Original scan and my original LilyPond transcription](https://raw.github.com/glenl/mutils/master/images/aguado-fix.png)

The fix will be easy: moving the start of the slur off the first beat of the measure onto the first sixteenth note of the second beat. We are going to fix this without messing with the clone in our repository.

### Navigate to the file in our forked repository on GITHUB

This is a simple matter of traversing down the ``ftp`` tree until you find the file you want to edit. For this tutorial, I ended up here:

![GITHUB account navigation](https://raw.github.com/glenl/mutils/master/images/aguado-fix-nav.png)

### Edit on GITHUB
Using GITHUB's internal editor, edit the file in place. The editor button is just above the text viewer on the right side.

![Button for GITHUB editor](https://raw.github.com/glenl/mutils/master/images/aguado-fix-edit.png)

After editing the file to move the slur over, we are ready to save the file. Scroll to the very bottom of the page and there are 2 options: one to save the file directly into the master branch and one to save into a new branch with a pull request. What you want to do is save the edits into a new branch but not create a pull request.

*Why? Because GITHUB presumes you want to merge this into your repository's master and your goal is to get a this change pulled into the Mutopia Project master.*

Instead of creating the pull request (into your master) navigate to your repository's home and create a pull request into the Mutopia Project with the branch you just created.

*n.b., this needs more detail.*

## Using your new branch in your cloned fork

Now that you have created a new branch in your github repository containing your edits, what if you wanted to do some additional editing in your clone? All you need to do is create a tracking branch in your fork that tracks the branch on the repository:

```
$ cd <your-fork>
$ git fetch origin
$ git checkout --track origin/glenl-patch-1
```

When you are done with your edits, it is a simple matter of pushing them back to the origin:

```
$ git push origin glenl-patch-1
```
