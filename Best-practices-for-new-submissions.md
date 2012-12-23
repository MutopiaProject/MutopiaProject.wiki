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

###Separate structure from content
Think of structure as how your sheet music looks and content as the music itself. The idea here is that you can make the lilypond music entry more readable if all it contains is music. The look of the 

```code
upperVoice = \relative c {
  \set Score.markFormatter = #format-mark-box-alphabet
  \mark \default
  a8 e'16-2 a-3 c8-1^\markup{\smaller\italic "dolce"} e d,16 a'-2 d-4 f-1 |
  a8 e'16-2 a-3 c8-1 e d,16 a'-2 d-4 f-1 |
  ...
```
Might be coded better as,
```code
\layout {
  \context {
    \Score
    markFormatter = #format-mark-box-alphabet
  }
}
dolce = {\markup{\smaller\italic "dolce"}}

upperVoice = \relative c {
  \mark \default
  a8 e'16-2 a-3 c8-1^\dolce e d,16 a'-2 d-4 f-1 |
  ...
```
If you change your mind later, you are not editing music to change the rehearsal mark format or the font size for the _dolce_ markup.


_n.b. Article in progress, please feel free to help_