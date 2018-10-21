# Updating Lilypond files for the Mutopia Project

As the Mutopia Project grows, so does the job of maintenance, and
maintenance is easier if all the Mutopia files stay as current as
possible. The goal _is not_ to keep all Mutopia files at the current
stable release version of Lilypond, the goal is to have our archive
use as few Lilypond releases as possible.

This wiki article hopes to give you some idea of the goals, requirements, and
mechanics of maintenance.

## The goal of your update session

The simple end result of a good update is a LilyPond file that retains
at a minimum the quality of the original submission and compiles
cleanly with either of the following releases of LilyPond,

* 2.18.2
* 2.16.2 (the generically available release packaged for linux)

Remember that what we have to do on the archival side of this project
is to try and build over a thousand pieces of music. You will have an
easier time getting us to accept one that is 2.12 than the latest
bleeding edge unstable release.

If you are not the original typesetter we ask you to remember that,
well, _you are not the original typesetter_. Please don't recreate the
music in your image. If there is a verifiable error in the original,
by all means fix it. If you have an issue with how it is typeset, take
that up with the original typesetter by email. If you can simplify or
adapt the original typesetter's intent with new features, please treat
the changes as if they might be reviewed by the original typesetter.

## Requirements

* UTF-8 capable editor
* A GITHUB account and local git application
* [Optional] A copy of _Music Notation, A Manual of Modern Practice_, by Gardner Read.

# The Mechanics of updating music for Mutopia

Updating LilyPond files that are not your own can be challenging. I
would recommend sticking with your music for the instrument you are
comfortable with and then try other scores when you are familiar with
the process.

This is a learning process. If you have contributed some updates,
please feel free to modify this article with your experience.

The following steps assume you are working within a branch of your
cloned repository.

## Early steps

The first and most obvious step is to have LilyPond do some heavy
lifting for you. The convert-ly utility will do its best to up-rev the
score. On very old files it will convert the file encoding to UTF-8.

```bash
$ convert-ly score.ly
$ convert-ly --edit score.ly   # to modify in-place
```

You can update multiple files at once, for example all the files in current directory:

```bash
$ convert-ly *.ly
```

or all the files recursively from a certain directory:

```bash
$ find ftp/CarulliF -name '*.ly' -exec convert-ly --edit '{}' \;
```

**A Quick GIT Note:** Since you are working in a branch of your cloned
repository, if you need to revert the file back to its original you
can use the following command:

```bash
$ git checkout -- score.ly
```

In case you want to revert *multiple* files located in different subdirectories, use the `*` wildcard:

```bash
$ git checkout -- ftp/CarulliF/*
```

If there were errors from convert-ly, it didn't write an output
file. The most common error that prevents conversion is a lack of
\version variable in the LilyPond file. If this happens, try to take a
guess at an old version using this command,

```bash
$ convert-ly --from 1.10.1  # didn't work?
$ convert-ly --from 1.14.0  # try another
$ convert-ly --edit --from 1.14.0
```

If there are warnings the convert-ly utility managed to generate a
valid LilyPond file but it will very likely need some work. The
convert-ly process will annotate issues in the source for you but it
would be a good idea to make a note of the warnings.

Use git to see what convert-ly has done for you:
```bash
$ git diff score.ly
```

### Now for the hard part

When you have LilyPond creating a PDF for you, you have gotten far
enough to inspect the score in a PDF viewer and compare it to the
existing PDF for that score on Mutopia. If there are differences that
appear to be correct musically, compare the file against the source
or, if no source, a respected scan from IMSLP. Occasionally you get
lucky and the visual comparison will be perfect but the older the file
the unluckier you will be.

### Mutopia headers

Even if it compiles cleanly and looks like the original, you should
still check the Mutopia header elements before you commit your
changes. If you have a java run-time environment on your machine you
can check the header consistency with this command,

```bash
$ java Mutopia -c score.ly
```

The details of getting a java run-time environment, setup,
etc., are beyond the scope of this article. If you don't have java,
you will simply have to do this check visually. Review the rules at
[Mutopia.org for contributions](http://www.mutopiaproject.org/contribute.html).
There are several fields that use
standard keywords (composer, instrument, etc.) as a default
(mutopiacomposer, mutopiainstrument, respectively).

+ mutopiacomposer field may need adjustment, especially on older scores.  Reference: [Mutopia composer code list](https://github.com/chrissawer/The-Mutopia-Project/blob/master/datafiles/composers.dat).
+ mutopiainstrument should be either a single instrument or list of
instruments separated by commas.  Reference: [Mutopia instrument names list](https://github.com/chrissawer/The-Mutopia-Project/blob/master/datafiles/instruments.dat).
+ source, if missing, will become 'Unknown'. If during your editing you
find a reliable source that matches the original, please put it in.
+ More?

Note that the `copyright`, `footer`, and `tagline` header elements will be deleted and re-generated automatically as part of the merging and publishing of a pull request, so there is no need to update or edit them manually.

### Removing unused source files
The folder structure for single source files is:
```bash
ftp/-composer-/-opus-/-piece-/-piece-.ly
or if no opus,
ftp/-composer-/-piece-/-piece-.ly
```
The folder structure for pieces with multiple files is:
```bash
ftp/-composer-/-opus-/-piece-lys/-piece-a.ly
                             .../-piece-b.ly
                             .../etc...
```
+ If at the end of your editing work, one or more source file(s) are no longer referenced or used: remove the unneeded source file(s) in the branch using the [```git rm```](http://git-scm.com/docs/git-rm) command.
+ If the editing work consolidates a multi-source file to a single source file: move the single source file to the parent ``` .../-opus-/ ``` folder using the [```git mv```](http://git-scm.com/docs/git-mv) command, and remove the ``` /-piece-lys/ ``` folder from the branch (again, using ```git rm```).

### Random hints, tricks

_n.b., This section requires input from your experience._

#### Common problems when using convert-ly

+ Old scores could include TeX commands such as `\footnotesize` in markups. This confuses convert-ly because there exists a lilypond command called `\footnote`. You can replace the markup with another one using modern syntax and ignore the warning.
+ Accented characters also used TeX encoding in the past; today the whole file should be encoded as native utf-8.
+ If you are using Frescobaldi for converting _and_ the "Save convert-ly messages in document" checkbox is set _and_ `convert-ly` stops when it encounters certain keywords such as `\partcombine` or `\oldaddlyrics`, you should remove all messages from the first convert-ly session before trying it again. Otherwise, convert-ly will also complain from the keywords found in those messages.
+ `convert-ly` works using regular expressions: problematic keywords should be removed completely or 'destroyed' by inserting spaces like in `% \p artcombine`. The comment mark `%` alone will not be enough to keep convert-ly from finding the string again.
+ For files at version 1.8 or earlier (per [this](http://lilypond.org/doc/v2.18/Documentation/changes/index.html)): Relative pitches used to follow different rules in the early lilypond times. These very old scores get converted using the `oldrelative` feature. The problem is, this feature is no longer supported and convert-ly stops when it finds the keyword. You have to remove the keyword and launch convert-ly again. Then, using the original PDF, check carefully that pitches are correct after a repeated block, and apply octave changes manually if necessary.

#### Other common problems

+ programming error: Impossible or ambiguous (de)crescendo in MIDI – this can be fixed with an omitted DynamicText to set a hidden start for the dynamics.  For example: `{ \once \omit DynamicText c'1 \mf c' \> c' c' \! }`  Leave a comment to explain the reason.

#### How to improve an engraving while respecting original typesetter's work

+ Review the intent of scheme functions and code overrides. Research for commands that may now be available to accomplish the original typesetting intent.  Examples: chord double slurs, trill spanners.
+ Full-bar rests should be entered as `R` rests, so that they get printed as whole rests following the common practice.
+ LilyPond now typesets instrument names centered by default and there is no need to use spaces to hand-align strings in a column. Choose a good indent value for the instruments name column and remove spaces in double-quoted strings.
+ It is better to use variables to reuse music than copy+paste blocks of code. This improves readability. A lot can be gained by using tags to reuse music blocks that only contain slight differences.
+ Overrides to padding of bar numbers to avoid collision with the system brace should be removed. Otherwise too much padding for bar numbers appear.
+ If a dynamics marking or text script crosses the barline, you can apply `\whiteout`.
+ A parenthesized marking is now better achieved by the `\parenthesize` command.
+ LilyPond now supports nested staff groups. If the source (where known) has e.g. a curly brace joining two staves, you can use it in addition to the main staff group.
+ Some indications like _cresc._, _dim._, _poco rit._ etc. are commonly typeset on italics. Some very old Mutopia scores do not use italics at all.
+ Consider searching for commands identified during `convert-ly` update with the prefix `deprecated*`.  Recoding these to current syntax if possible.