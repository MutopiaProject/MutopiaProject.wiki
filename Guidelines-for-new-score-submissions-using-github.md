This document covers the workflow and useful guidelines to submit a new score for publication using github.  To complete this process, you need [a local fork of our repository](https://github.com/chrissawer/The-Mutopia-Project/wiki/Setting-up-for-Contributions-via-GITHUB#prerequisites).

## Definition
*PieceID* is a unique identifier assigned to each unit of music (score, movement, or piece) in Mutopia.  Each *PieceID* resides in one specific subfolder under the `.../ftp/` top-level folder.  A *PieceID* is composed of one or more LilyPond .ly files needed to generate one letter-sized PDF, one A4-sized PDF, and one or more .midi files.  When multiple files are used to generate a PieceID, dependent files must be *included* using relative paths, and all relative paths must be at the same subfolder level as the PieceID, or in subfolders under the PieceID.

## Overview process (draft)
* Create a new *branch* in your local forked repository (i.e. "mozart-kv545-mov1").  As a general guideline, one branch per piece.
* Create a new folder for the new piece within the /ftp/ folder.  Mutopia content tree is organized as `../ftp/composer/opus/movement`.  When a work (opus) has multiple movements (or parts), separate folders for each movement (or part) are defined.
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
* Visit your forked repository in github, and select the new *branch*
* Launch a *Pull-Request* for your new *branch*.  One branch and one pull-request for each PieceID.

## Troubleshooting
