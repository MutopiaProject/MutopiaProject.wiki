#Introduction

Throughout the Mutopia Project archive you will find many different Lilypond styles. What is the best style? The question came up on mutopia-discuss recently and I decided to review those emails and put some of the comments in here. There are probably no set of style rules that define a perfect lilypond document and it may be that this article makes recommendations which aren't your style. The goal is readability and maintainability.

##The basics

###Prefer relative mode over absolute mode.
_n.b. I haven't encountered a score in absolute mode so I'm going to venture that this is generally acceptable._

###One measure per line
Part of the reasoning is that it makes it easier for maintainers to find measures, but it also makes it easier to visualize the measure. If you are working on polyphonic music where one voice is absent for many measures, consider breaking this rule with the help of a \barNumberCheck:

```code
c4 f g c |
s1*4 |
\barNumberCheck #6
c2 c2 |
```

###Bar checks and Bar number checks
Bar checks ('|') are simply good practice. You can argue that they aren't needed in the 4-bar silent passage above but in general it keeps accidents from happening.

Bar number checks are a little more contentious. Having had the experience of updating a score that had inaccurate bar numbers in comments, I would argue that at least the \barNumberCheck performs an actual check and I would prefer one every 10 bars or so. On the other hand, if your original score does not have bar numbering, are these just visual clutter?

###The mbreak variable
This simple definition can be very useful when transcribing. Insert it where the measures break on the source from which you are transcribing and later you can redefine it to empty (mbreak={}) to allow lilypond to break naturally.

```code
mbreak = {\break}
upper = \relative c' {
  c2 c2 |
  c4 g g c |
  % ...
  \mbreak
  f4 f g g |
  % ...
```

_n.b. Article in progress, please feel free to help_