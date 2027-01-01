---
title: "A left-hand note got beamed to the right hand — the model was wrong about one note's voice"
date: 2027-01-01T17:12:15+09:00
app: "superscanner"
tags: ["devlog", "data", "design"]
summary: "Converting a scanned piano page put a long stem between the two staves. The recognition model had picked the wrong voice for one note on a near tie, and the assembly step turned that into beams across both staves. Instead of patching the finished score, we correct what was read and have it assembled again. Mixed measures on nine pages went from 9 to 0. Eight pictures."
---

When SuperScanner turns a scanned piano page into an editable score, left-hand and right-hand notes no longer end up on each other's beams. One label on one note was wrong; on screen it looked as if the two hands had swapped.

## A stem between the staves

A page of a Chopin étude after conversion. At the end of the first measure a right-hand stem runs down into the left-hand staff and shares a beam with a left-hand note.

![The converted score in the app. Inside the red circle a right-hand stem reaches the left-hand staff](/blog/superscanner-score-voice/app-before.png)

The print has sixteenths in fours on top and eighths in fours below. The hands never touch.

![The same two measures in print. Each hand has its own beams](/blog/superscanner-score-voice/print-first-system.png)

The MusicXML showed it plainly: the right-hand voice ended with the left hand's D♯, and the left-hand voice held two right-hand sixteenths in the same slot.

![The same two measures redrawn on a Mac. Both end with a stem across the staves](/blog/superscanner-score-voice/engine-before.png)

## The model was wrong about one label

The model gives each note a pitch, a length and a voice. Pitches and lengths were all right. Seven left-hand eighths were labelled "second voice of the lower staff"; the last D♯ alone was labelled "first voice".

Assembly made it bigger. A note that continues a beam its own voice never started gets attached to the one open beam on the other staff — a rule meant for real cross-staff beams. The D♯ joined the right-hand beam and closed it; the two right-hand notes left over then joined the left-hand beam by the same rule. Notes on one beam become one voice.

## Stem direction was the wrong explanation

The first guess was the print: the model treats stems up as first voice and stems down as second, so the one note with its stem the other way must have been misread. Enlarging every instance of the figure on the page showed the opposite.

![The left-hand staff enlarged. In the top line the last low note has its stem the same way as its neighbours; in the second line it points the other way](/blog/superscanner-score-voice/print-stems.png)

| Measures | Stem of the last low note | Voice the model read |
|---|---|---|
| 53, 54 | same as the three before | wrong |
| 55, 56 | opposite | right |
| 57 | same | note missed |
| 58 | same | right |

The real cause was in the scores of the voice choice. On the two wrong notes the two candidates were 0.32 and 0.40 apart; the identical note read correctly elsewhere on the page was 3.41 apart. Of 301 notes on the page three were under 1, and two of those were these.

## Patching the finished score lost the slurs

Swapping the notes back in the MusicXML fixed notes and beams, and the left-hand slurs vanished.

![After swapping in the score text. Beams are right, the left-hand slurs are gone](/blog/superscanner-score-voice/swap-slur-lost.png)

The slur marks were still in the file. One slur end in the first measure had no start (the start was not read). Verovio keeps an end that comes before a start and pairs it with the next start, so every slur after it is paired one off and dropped. Before the fix, the misplaced D♯ happened to sit earlier in the file and absorbed that stray end.

Dropping "an end without a start" per measure made a slur run on to the end of the next measure, because ends of slurs that began in the measure before are not strays.

![After dropping stray ends measure by measure. One slur runs far too long](/blog/superscanner-score-voice/slur-too-long.png)

## Correct what was read, assemble again

So the fix moved before assembly.

1. The recognizer hands out what it read, with the model's second choice of voice and how close it was.
2. A rule on the app side decides what to change.
3. The recognizer assembles the score again from the changed record. No model runs twice.

Two rules: a note that continues a beam its voice has not started, while the other voice of the same staff has one open, and whose second choice was that voice by less than 2.0, moves to that voice. And a slur end with no slur open on its staff — counted from the first page on, not per measure — is removed.

The recognizer is a port of an open-source project, so it only got the two openings. The rules live on the app side, and an unamended result is byte-identical to before.

![The same two measures before (top) and after (bottom)](/blog/superscanner-score-voice/before-after.png)

![The first two lines after the fix. Left-hand slurs carry over the bar line and the long right-hand slur is back](/blog/superscanner-score-voice/after-two-systems.png)

| Nine pages | Before | After |
|---|---|---|
| Measures with both staves in one voice | 9 | 0 |
| Cells that do not add up | 23 | 21 |
| Records changed | | 10 voices, 12 slurs |

## Tuplets stayed where they were

We also tried moving the two existing repairs (misread tuplets, measures split by a line break) to this earlier step. It did not help. The model is confident when it misreads sixteenths as triplets (median margin 7), and unfolding by shape alone raised one page's bad cells from 3 to 8. Whether a measure fills exactly can only be counted in the written score.

## Where it stands

The 2.0 threshold comes from ten corrected notes (margins 0.015–1.386), and five of the nine pages are one piece. A misvoiced note without a beam, and a beam's first note read twice as a quarter, are still untouched.
