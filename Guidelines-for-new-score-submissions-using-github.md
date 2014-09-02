This document covers the workflow and useful guidelines to submit a new score for publication using github.  To complete this process, you need [a local fork of the Mutopia repository](https://github.com/chrissawer/The-Mutopia-Project/wiki/Setting-up-for-Contributions-via-GITHUB#prerequisites).

## Definitions
The *pieceID* is a unique identifier assigned to each unit of music (score, movement, or piece) in Mutopia.  Each *piece* resides in a specific subfolder under the `./ftp/...` top-level folder tree.  A *piece* is composed of one or more LilyPond source files used to generate the PDF versions of the piece (in A4 and letter paper sizes), and one (or more) .midi file(s) covering the music in the PDF version.  When multiple files are used to generate a *piece*, dependent files must be *\include*d using relative folder paths.  Relative paths for *\include*d source file(s) must be at the same subfolder level assigned to the *piece*, or in its subfolder(s).

## Overview process (draft)
* Create a new *branch* in your local forked repository (i.e. "mozart-kv545-mov1").  As a general guideline, one branch per piece.
* Create a new folder for the new piece within the `./ftp/...` folder.  Mutopia content tree is organized as `../ftp/composer/opus/movement`.  When a work (opus) has multiple movements (or parts), separate folders for each movement (or part) are defined.
* Copy the new source files into the appropriate subfolder in the forked repository.  If the PDF for the new piece will be generated from a single .ly file, copy the .ly file into the movement subfolder (or opus subfolder, if the work consists of a single movement).  If multiple dependent files are used to generate the new piece, add a subfolder named "xxxx-lys" under the opus (or movement) subfolder.  

Examples:
* Opus with single movement, generated from single .ly [/ChopinFF/O66/chopin_fantaisie-impromptu](https://github.com/chrissawer/The-Mutopia-Project/tree/master/ftp/ChopinFF/O66/chopin_fantaisie-impromptu)
* Opus with single movement, generated from multiple .ly files [/ftp/BeethovenLv/WoO30/Drei_Equali/Drei_Equali-lys/](https://github.com/chrissawer/The-Mutopia-Project/tree/master/ftp/BeethovenLv/WoO30/Drei_Equali/Drei_Equali-lys)
* Opus with multiple movements, generated from single .ly [BachJS/BWV988/bwv-988-v02](https://github.com/chrissawer/The-Mutopia-Project/tree/master/ftp/BachJS/BWV988/bwv-988-v02)


* Validate the new .ly file compiles without errors/warnings.  See troubleshooting at the end for issues to avoid.
* *Stage* and *commit* the added folders and file(s).  The following commit message for a new piece would be adequate:    
    `initial release of Op24`    
    `(Jane Doe)`    
* *Push* the local branch to your github forked repository.
* Your work is finished in the local branch.  At this point, _it's a best practice to switch your local repository to your `master` branch_, or to another branch not associated with a pending Pull-Request.  (Why? while a *Pull-Request* is pending merge by the Mutopia github admin, any additional commits done while on the local *branch* will be transmitted and included in the pending Pull-Request associated to that branch in github.  While this is a nice feature for last-minute corrections, it's more frequently a source of unintended mistakes)
* Visit your forked repository in github, and select the new *branch*
* Launch a *Pull-Request* for your new *branch*.  If the *Pull-Request* fulfills an issue on our issue-tracker, you should add a reference to the issue number either on the commit message or in your *Pull-Request* message (i.e. `Closes #2110`, or `Fixes #4`).
* One branch, one pull-request, for each PieceID.

## Special considerations and troubleshooting
 * When the composer of the new pieceID cannot be found under the `./ftp/...` folder, it's because your piece is the first one we'll catalogue.  You have options at this point: submit your piece via email instead of github (easy), request the creation of the composer folder via email (thank you!).
 * If, after submitting a *Pull-Request*, you realize the need to correct your submission, you may switch your local repository to the corresponding *branch*, make the update, and commit it with an appropriate message referring to your incremental fix.  The additional commit will be added to your pending Pull-Request.  Remember to switch from the branch once done!