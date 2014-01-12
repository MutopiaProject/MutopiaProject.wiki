# Mutopia Project Tagline Redesign
## Summary
Sheet music from The Mutopia Project uses automatically-formatted taglines to display copyright status, cataloging and identifying information, and a statement about permitted usage.
It's time to update the current design!
## Objectives of tagline redesign
* Enhance: appearance, clarity, readability, discreetness, unobtrusiveness, sleekness, branding
* Maintain across-the-board usage for all Mutopia published pieces.
* Maintain support for [_CC-by_](http://creativecommons.org/licenses/by/3.0/), [_CC-by-sa_](http://creativecommons.org/licenses/by-sa/3.0/) copyright, and [_Public Domain_](http://creativecommons.org/about/pdm) markings.

## Limitations & constraints...
 * All contributions will be considered public domain.
 * Text rendered in [fixed-size font](http://lilypond.org/doc/v2.16/Documentation/notation/formatting-text#selecting-font-and-font-size).  Unless otherwise specified, smallest fontsize to be 7-point.
 * Statement of licensed usage:
   * For CC-by-sa: _Licensed under the Creative Commons Attribution-ShareAlike 3.0 (Unported) License_, or similar wording.
   * For CC-by: _Licensed under the Creative Commons Attribution 3.0 (Unported) License_, or similar wording.
   * For Public Domain: _This sheet music has been placed in the public domain by the typesetter_, or similar wording.
   * Not supported yet: [CC0 license](http://creativecommons.org/about/cc0) for original compositions, [CC4.0 licenses](http://creativecommons.org/weblog/entry/40935).
 * Copyright year (i.e. _© 2013_) for CC-by or CC-by-sa licenses.
 * Includes the Mutopia information fields:
  * Name of copyright owner: allow for up to 50 mm in length.  Content comes from the _\maintainer_ field.
  * Piece identifier in the format _*Mutopia*-yyyy/mm/dd-xxxx_.  Up to 24 characters and minimum 8 point font.  Content is from the _\footer_ field.
 * The text _Mutopia Project_, to feature the word _Mutopia_ at no less than 10 point font.  Stacked or adjacent configurations will be considered.
 * A clickable hyperlink to [http://www.MutopiaProject.org/], either explicit, or associated with the _Mutopia Project_ text.
 * A clickable hyperlink to [http://www.LilyPond.org/], either explicit, or associated with _LilyPond_ text.
 * Tagline outline height not to exceed 17 mm; width not to exceed 195 millimeters.
 * Image inclusion (if any) limited to .eps versions from [official CC markers](http://creativecommons.org/about/downloads)
 * Black, white, and shades of gray allowed for font color or background fill.  Ideally, <25% of tagline area (if any) in reverse contrast (i.e. light-shaded lettering against a dark background fill).
 * Compatible with Lilypond v2.14 and 2.16.

## How to submit a new tagline proposal
1. Download and modify the template Lilypond source file of our current taglines: [2012-mutopia-taglines.ly](https://gist.github.com/dominicus/4759526)
1. You can also download a PDF sample of all three existing taglines for reference: [2012-mutopia-taglines.pdf](https://docs.google.com/file/d/0Bym2oAyifCxmSG5lNVZ0RGozNms/edit?usp=sharing)
1. The following steps require you to have or create a (free) [github](https://github.com/signup/free) account:
1. Once you're ready to submit an alternative tagline for consideration, upload your Lilypond code into a [github Gist](https://gist.github.com/).
1. Add the URL of your Gist to our [_New Tagline Design_ issue tracker](https://github.com/chrissawer/The-Mutopia-Project/issues/131).  You may also include a screenshot of your proposal to facilitate discussion.

## Q&A
* **Can I just submit an image of my design proposal?**  Yes, please post your image to the [_New Tagline Design_ issue tracker](https://github.com/chrissawer/The-Mutopia-Project/issues/131).
