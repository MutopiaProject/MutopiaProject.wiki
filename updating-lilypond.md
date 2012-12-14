#Updating Lilypond files for the Mutopia Project

As the Mutopia Project grows, so does the job of maintenance, and
maintenance is easier if all the Mutopia files stay as current as
possible. The goal _is not_ to keep all Mutopia files at the current
stable release version of Lilypond, the goal is to have our archive
use as few Lilypond releases as possible.

This wiki hopes to give you some idea of the goals, requirements, and
mechanics of maintenance.

##The goal of your update session

The simple end result of a good update is a Lilypond file that retains
at a minimum the quality of the original submission and compiles
cleanly with either of the following releases of Lilypond,

* 2.16.1
* 2.14.2 (the generically available release packaged for linux)

Remember that what we have to do on the archival side of this project
is to try and build over a thousand pieces of music. You will have an
easier time getting us to accept one that is 2.12 than the latest
bleeding edge unstable release.

If you are not the original typesetter we ask you to remember that,
well, _you are not the original typesetter_. Please don't recreate the
music in your image. If there is a verifiable error in the original,
by all means fix it. If you have an issue with how it is typeset, take
that up with the original typesetter by email.

##Requirements

* UTF-8 capable editor
* A GITHUB account and local git application
* [Optional] A copy of _Music Notation, A Manual of Modern Practice_, by Gardner Read.

##The Mechanics of updating music for Mutopia

So as not to waste your time, here is the obvious first step you
should take: use the convert-ly command from your lilypond
distribution to update the file and, if successful, run lilypond on
it. If the original is old, warnings are to be expected, if very old,
errors are likely. Without errors, at least you will have a PDF that
you can compare to the original archived on Mutopia. If after
conversion lilypond fails to compile the file, be sure to take a look
at the messages from the convert-ly utility.

Another obvious statement: This process cannot be scripted because it
is necessary to visually compare the updated score to the original.

Enough of the obvious stuff. Here are some sections that attempt to
address issues you are likely to run into.

###Mutopia Headers
[TBD]

###Page width
[TBD]

###Vertical spacing
[TBD]

###Dynamics
[TBD]

##Hints and tips
[TBD]
