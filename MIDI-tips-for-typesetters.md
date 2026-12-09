Each Mutopia piece is published with one or more MIDI files next to its PDF files.  LilyPond writes a MIDI file for each `\score` block that contains a `\midi` block.  This page first describes the minimum a submission needs for usable MIDI output, then ways to improve it.  The examples target LilyPond 2.24, the project's current version, and differences in older versions are noted where they matter.  The full reference is the [Creating MIDI output](https://lilypond.org/doc/v2.24/Documentation/notation/creating-midi-output) chapter of the Notation Reference.

Listening to the MIDI file is also a quick way to proofread a transcription, since a wrong note or a missing accidental is often easier to hear than to see.

## Minimum viable MIDI

For usable MIDI output a score needs:

1. a `\midi` block;
2. a tempo, even when the printed score shows only a text marking;
3. unfolded repeats, if the piece has any, which in practice means a second `\score` used only for MIDI;
4. a MIDI instrument for each staff, unless the piece is for piano.

The following file does all four.  The first `\score` produces the PDF and the second produces the MIDI file.

```lilypond
\version "2.24.0"

global = { \key d \major \time 3/4 }

violin = \relative c'' {
  \global
  \tempo "Allegretto"
  \repeat volta 2 { a4 b cis | d2. | }
}

cello = \relative c {
  \global
  \clef bass
  \repeat volta 2 { d2 a4 | d,2. | }
}

% Printed score
\score {
  <<
    \new Staff \violin
    \new Staff \cello
  >>
  \layout { }
}

% MIDI only
\score {
  \unfoldRepeats
  <<
    \new Staff \with { midiInstrument = "violin" } \violin
    \new Staff \with { midiInstrument = "cello" } \cello
  >>
  \midi {
    \tempo 4 = 92
  }
}
```

Before you submit, compile the file, deal with any warnings, and listen to the whole MIDI file in a MIDI player.

### The `\midi` block

An empty `\midi { }` is enough.  A `\score` that contains a `\midi` block and no `\layout` block produces only MIDI and prints nothing, which is what makes a separate MIDI score possible.  Each `\score` with a `\midi` block writes its own file, named `piece.midi`, `piece-1.midi`, `piece-2.midi` and so on, so a file with several movements in separate scores produces one MIDI file per movement.

### Tempo

Without a tempo, LilyPond plays at 60 quarter notes per minute.  In the music, a `\tempo` command changes the MIDI tempo only when it has a metronome value; a text-only mark such as `\tempo "Andante"` does not.

When the source prints a metronome mark, enter it as written:

```lilypond
\tempo "Allegro" 4 = 132
```

When the source prints only a text marking, you can give a metronome value and hide it:

```lilypond
\set Score.tempoHideNote = ##t
\tempo "Andante" 4 = 76
```

`tempoHideNote` stays in effect for later `\tempo` commands, so set it back to `##f` before a metronome mark that should be printed.  Alternatively, keep a text-only `\tempo` in the music and put the metronome value in the `\midi` block, as the first example on this page does.  A `\tempo` with a metronome value in the music takes precedence from the point where it occurs.  In compound time use a dotted unit, for example `\tempo 4. = 60` in 6/8.

Files written for LilyPond 2.14 and earlier set the MIDI tempo with `tempoWholesPerMinute`:

```lilypond
\midi {
  \context {
    \Score
    tempoWholesPerMinute = #(ly:make-moment 76 4)
  }
}
```

This form still works in LilyPond 2.24, and `convert-ly` rewrites it as `\tempo 4 = 76`.

### Repeats

Without unfolding, the MIDI output plays the body of a `\repeat volta` once, followed by each alternative in turn.  `\unfoldRepeats` writes the repeats out in full.  It also changes the printed score, so use it only in a separate MIDI score:

```lilypond
\version "2.24.0"

music = \relative c'' {
  \repeat volta 2 { c4 d e f | }
  \alternative {
    { g2 g | }
    { c,1 | }
  }
  \bar "|."
}

\score {
  \new Staff \music
  \layout { }
}

\score {
  \unfoldRepeats
  \new Staff \music
  \midi { }
}
```

`\unfoldRepeats` also unfolds `\repeat tremolo` and `\repeat percent`.  A tremolo written with a colon, such as `c2:16`, is played as a single note; the articulate script described below expands it.

LilyPond 2.24 added `\repeat segno` and `\fine` for da capo and dal segno forms, and music entered this way unfolds correctly too:

```lilypond
\version "2.24.0"

music = \relative c'' {
  \repeat segno 2 {
    c4 d e f |
    \volta 2 \fine
    \volta 1 { g1 | }
  }
}

\score {
  \new Staff \music
  \layout { }
}

\score {
  \unfoldRepeats
  \new Staff \music
  \midi { }
}
```

The score prints *Fine* and *D.C. al Fine*, and the MIDI file plays both bars, then the first bar again, and stops.  A *D.C.* or *D.S.* entered only as text is not played, so enter it with `\repeat segno` or write the repeated music out in the MIDI score.

If the music uses `\change Staff`, give the staves in the MIDI score the same names as in the printed score.  Otherwise LilyPond warns that it cannot find the staff, and the notes stay on the staff where they started.

### Instruments

Every staff plays as an acoustic grand piano unless you set `midiInstrument`.  Use a name from the [MIDI instruments](https://lilypond.org/doc/v2.24/Documentation/notation/midi-instruments) list, either in a `\with` block, as in the example above, or with `\set`:

```lilypond
\set Staff.midiInstrument = "flute"
```

An unknown name produces the warning `no such MIDI instrument` and the staff falls back to the piano.  Pitched percussion such as timpani or xylophone goes on an ordinary `Staff` with the matching instrument name; drums are covered under [Percussion](#percussion).

## Improving the MIDI output

### Dynamics and volume

Dynamic marks from `ppppp` to `fffff`, together with `mp`, `mf` and `sf`, set the velocity of the notes that follow them.  A hairpin changes the velocity note by note towards the dynamic at its end.  MIDI velocity can change only when a note starts, so a hairpin over a single held note has no effect.

Each dynamic corresponds to a fraction of the full volume, from 0.25 for `ppppp` to 0.95 for `fffff`.  LilyPond scales that fraction into the range between `midiMinimumVolume` and `midiMaximumVolume`, which default to 0 and 1.  Narrowing the range in the `Score` context compresses all dynamics; with the values below, `p` plays louder and `f` softer than by default:

```lilypond
\midi {
  \context {
    \Score
    midiMinimumVolume = #0.3
    midiMaximumVolume = #0.8
  }
}
```

The same properties set on a staff balance one instrument against another, for example to keep a piano accompaniment below a flute melody:

```lilypond
\new Staff \with {
  midiInstrument = "acoustic grand"
  midiMaximumVolume = #0.6
} \accompaniment
```

LilyPond also applies built-in volume ranges to the flute, oboe, clarinet, bassoon, French horn, trumpet, timpani, violin, viola, cello and contrabass.  For example, at `mf` a flute staff plays at MIDI velocity 60 and a piano staff at 86.  Setting either property on a staff replaces the built-in range for that staff.

### Dynamics and pedals in a `Dynamics` context

Piano scores often place dynamics in a `Dynamics` context between the staves.  In MIDI output that context does not perform dynamics, so they are lost.  In the MIDI score, add the dynamics to each staff and move the `Dynamic_performer` from the `Voice` context to the `Staff` context:

```lilypond
\version "2.24.0"

upper = \relative c'' { c4 d e f | << { g1 } \\ { e2 d } >> | }
lower = \relative c { \clef bass c2 g | c1 | }
dyn = { s1\p\< | s1\f | }

\score {
  \new PianoStaff <<
    \new Staff = "upper" \upper
    \new Dynamics \dyn
    \new Staff = "lower" \lower
  >>
  \layout { }
}

\score {
  \new PianoStaff <<
    \new Staff = "upper" << \upper \dyn >>
    \new Staff = "lower" << \lower \dyn >>
  >>
  \midi {
    \context {
      \Voice
      \remove "Dynamic_performer"
    }
    \context {
      \Staff
      \consists "Dynamic_performer"
    }
  }
}
```

The move is needed because `<< \upper \dyn >>` places the dynamics in a voice of their own, and by default a dynamic affects only the notes of its own voice.  At staff level it reaches every voice in the staff, including the voices that `\\` creates.  Some older files in the archive add `Dynamic_performer` to the `Dynamics` context inside `\midi` instead; in LilyPond 2.24 this has no effect.  Pedal marks in a `Dynamics` context are not written to the MIDI file either; see [Pedalling](#pedalling).

If LilyPond reports `Impossible or ambiguous (de)crescendo in MIDI`, see the tip in [[Updating Lilypond files for the Mutopia Project|Updating-Lilypond-files-for-the-Mutopia-Project]].

### The articulate script

On its own, LilyPond 2.24 shortens notes marked staccato, staccatissimo or portato, and plays accents and marcato louder.  Slurs, tenuto marks, ornament signs and tempo words have no effect on the MIDI output, and an appoggiatura is played like any other grace note.  The `articulate.ly` script, which is distributed with LilyPond, rewrites the music before it is performed and handles many of these:

* A note that is not under a slur and has no articulation sounds for 7/8 of its value; slurred notes and tenuto notes sound for their full value.
* Trills, mordents, pralls and turns are played out.
* An appoggiatura takes half the value of the following note, or a third if that note is dotted.
* The text marks `rit.`, `rall.`, `poco rit.`, `poco rall.`, `accel.`, `a tempo` and `tempo I` change the tempo.
* Repeats and colon tremolos are unfolded, so `\unfoldRepeats` is not needed as well, although it does no harm.

The script changes the printed output too, so use it only in the MIDI score:

```lilypond
\version "2.24.0"
\include "articulate.ly"

music = \relative c'' {
  \key g \major
  \repeat volta 2 {
    g4 a b( c) |
    d4-. d-- \appoggiatura c8 b2 |
    a2\trill g |
  }
}

\score {
  \new Staff \music
  \layout { }
}

\score {
  \articulate
  \new Staff \music
  \midi { \tempo 4 = 80 }
}
```

In the MIDI file the unslurred `g` and `a` are shortened, the slurred `b` sounds for its full value, the staccato `d` for half its value and the tenuto `d` for its full value.  The appoggiatura `c` takes a quarter note from the following `b`, the trill alternates `b` and `a` in 64th notes starting on the upper note, and the repeat is played twice.  [SatieE/Gnossienne/no_2](https://github.com/MutopiaProject/MutopiaProject/blob/master/ftp/SatieE/Gnossienne/no_2/no_2.ly) uses `\articulate` in a MIDI-only score in this way.

The script has limits in LilyPond 2.24:

* Shortening unslurred notes suits most music, but it makes legato keyboard or organ music sound detached when the source prints few slurs.  To keep such notes at full length, add `#(set! ac:normalFactor '(1 . 1))` after the `\include`.
* Tempo words are recognized only as plain strings that match exactly.  A mark entered as `\markup { \italic "rit." }`, or a word such as `riten.` or `ritard.`, is ignored.  A recognized `rit.` or `rall.` drops the tempo to 60 percent of its value at once, and `poco rit.` to 90 percent, so there is no gradual slowing down.
* Fermatas and breath marks have no effect.
* A trill starts on the upper note, which is taken from the key signature.  An accidental printed with the trill, including the auxiliary note of `\pitchedTrill`, is ignored.

### Instruments, channels and stereo position

Each staff gets its own MIDI track and channel.  The instrument can change in the middle of a staff, for example between pizzicato and arco:

```lilypond
\version "2.24.0"

\score {
  \new Staff \with { midiInstrument = "violin" } \relative c'' {
    c4 d e f |
    \set Staff.midiInstrument = "pizzicato strings"
    g4^"pizz." g g g |
    \set Staff.midiInstrument = "violin"
    c1^"arco" |
  }
  \midi { }
}
```

MIDI has 16 channels and channel 10 is reserved for percussion, so in a score with more than 15 staves some staves share a channel, and with it the instrument; LilyPond then warns `MIDI channel wrapped around`.  Setting `midiChannelMapping` in the `Score` context allocates one channel to each instrument instead of each staff:

```lilypond
\midi {
  \context {
    \Score
    midiChannelMapping = #'instrument
  }
}
```

Staves with the same instrument then also share channel settings such as the stereo position.  With the default mapping, `midiPanPosition` places each staff between -1 (left) and 1 (right):

```lilypond
\version "2.24.0"

\score {
  <<
    \new Staff \with {
      midiInstrument = "violin"
      midiPanPosition = #-0.6
    } \relative c'' { e4 f g a | }
    \new Staff \with {
      midiInstrument = "violin"
      midiPanPosition = #-0.2
    } \relative c'' { c4 d e f | }
    \new Staff \with {
      midiInstrument = "viola"
      midiPanPosition = #0.2
    } \relative c' { \clef alto g4 a b c | }
    \new Staff \with {
      midiInstrument = "cello"
      midiPanPosition = #0.6
    } \relative c { \clef bass c4 f g c, | }
  >>
  \midi { }
}
```

Whether a player honors the stereo position and similar controls depends on the player.  [HaydnFJ/O1/op1_1](https://github.com/MutopiaProject/MutopiaProject/blob/master/ftp/HaydnFJ/O1/op1_1/op1_1-lys/score.ly) sets `midiInstrument`, `midiPanPosition` and `midiMaximumVolume` for each staff of a string quartet.

### Ornaments and grace notes

Without the articulate script, LilyPond ignores ornament signs such as `\trill`, `\mordent`, `\prall` and `\turn`.  It plays every grace note, including the note of an `\appoggiatura`, just before the beat, taking the time from the previous note.

When neither LilyPond nor the articulate script plays an ornament the way the piece needs, write it out for MIDI with tags, and remove the tagged music that does not belong in each score:

```lilypond
\version "2.24.0"

melody = \relative c'' {
  \key f \major
  c4 a
  \tag #'layout { bes2\trill }
  \tag #'midi { \repeat unfold 8 { c32 bes } }
  | a1 |
}

\score {
  \removeWithTag #'midi
  \new Staff \melody
  \layout { }
}

\score {
  \removeWithTag #'layout
  \new Staff \melody
  \midi { }
}
```

[ChopinFF/O28/Chop-28-18](https://github.com/MutopiaProject/MutopiaProject/blob/master/ftp/ChopinFF/O28/Chop-28-18/Chop-28-18.ly) writes out a trill for its MIDI score in the same way, selecting the music with `\keepWithTag`.

### Tempo changes and fermatas

LilyPond does not play a ritardando or a fermata that appears only as text or as a symbol.  Write the tempo changes as `\tempo` commands in a variable of `\skip` durations, and add it to the first staff of the MIDI score:

```lilypond
\version "2.24.0"

melody = \relative c'' {
  \tempo "Andante"
  c4 d e f | g4 f e d | c4 d e2\fermata | c1 |
  \bar "|."
}

midiTempo = {
  \tempo 4 = 88
  \skip 1
  \tempo 4 = 80 \skip 4
  \tempo 4 = 72 \skip 4
  \tempo 4 = 66 \skip 4
  \tempo 4 = 60 \skip 4
  \tempo 4 = 88 \skip 2
  \tempo 4 = 44 \skip 2
  \tempo 4 = 88 \skip 1
}

\score {
  \new Staff \melody
  \layout { }
}

\score {
  \new Staff << \midiTempo \melody >>
  \midi { }
}
```

Bar 2 slows down beat by beat, bar 3 returns to the original tempo, and the tempo is halved for the note under the fermata.  The tempo changes apply to all staves.  Placing the variable inside a staff, rather than beside the staves, avoids an empty extra MIDI track.  [ChopinFF/O28/Chop-28-16](https://github.com/MutopiaProject/MutopiaProject/blob/master/ftp/ChopinFF/O28/Chop-28-16/Chop-28-16.ly) uses tags for the same purpose: the MIDI version of its opening bar contains a `\tempo` change that stands in for the fermata, and `tempoHideNote` keeps the metronome values out of the printed score.

### Pedalling

`\sustainOn` and `\sustainOff` are written to the MIDI file as sustain pedal controller events, and `\sostenutoOn`, `\sostenutoOff`, `\unaCorda` and `\treCorde` as the matching sostenuto and soft pedal events.  A controller event applies to one MIDI channel, so a pedal entered in the right-hand staff does not affect the left hand.  Pedal marks in a `Dynamics` context are not written at all.  In the MIDI score, add the pedal variable to both staves:

```lilypond
\version "2.24.0"

upper = \relative c'' { c4 d e f | g1 | }
lower = \relative c { \clef bass c2 g | c1 | }
pedal = { s1\sustainOn | s2.\sustainOff\sustainOn s4\sustainOff | }

\score {
  \new PianoStaff <<
    \new Staff = "upper" << \upper \pedal >>
    \new Staff = "lower" << \lower \pedal >>
  >>
  \midi { }
}
```

[ChopinFF/O28/Chop-28-16](https://github.com/MutopiaProject/MutopiaProject/blob/master/ftp/ChopinFF/O28/Chop-28-16/Chop-28-16.ly) prints its pedal marks in a `Dynamics` context and combines the same variable with both hands in its MIDI score.

### Percussion

Enter unpitched percussion in a `DrumStaff` with `\drummode`.  LilyPond sends it to channel 10 and maps the drum names to General MIDI percussion keys:

```lilypond
\version "2.24.0"

\score {
  \new DrumStaff \drummode {
    bd4 hh sn hh | bd4 bd sn4 cymc |
  }
  \layout { }
  \midi { }
}
```

Leave the `midiInstrument` of a `DrumStaff` at its default.  Setting another instrument moves the staff off channel 10, and the drum notes are then played as pitched notes.  Timpani and other pitched percussion belong on an ordinary `Staff`, as described under [Instruments](#instruments).
