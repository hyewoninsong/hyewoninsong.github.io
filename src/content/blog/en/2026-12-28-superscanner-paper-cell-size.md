---
title: "We nearly tied the paper-brightness cell to the staff size — where ink washes out, the staff size cannot be read"
date: 2026-12-28T20:41:26+09:00
app: "superscanner"
tags: ["devlog", "image-processing"]
summary: "The scanner removes shadows by dividing each pixel by the paper colour read off cells one 48th of the photo's long side. On a score shot very close the cell gets smaller than a note head, so a floor of three staff spaces was proposed. Measured: ink is untouched until a cell is 0.3 of a staff space, and where it does wash out the staff space cannot be measured at all. The floor was not added."
---

SuperScanner removes shadows by division. It cuts the photo into small cells, reads "what colour did the paper come out here" in each, and divides every pixel by that. A cell is one 48th of the photo's long side. Shoot a score very close and the cell becomes smaller than a note head, so the proposal was a floor: never smaller than three times the staff space measured in that photo. It sounded right. Measuring it showed there was nothing to gain, and gave the number 48 its first written reason.

What the cell reads is figure 12 of [the post that draws the numbers](/en/blog/2026-12-28-superscanner-numbers-in-pictures/).

## A cell full of ink reads the ink as paper

The paper colour of a cell is the value at the bright 10% mark of its pixels. Notes and staff lines sit at the dark end, so the bright end is paper. A cell that lies wholly inside a note head breaks that: the bright end is ink too, the ink is taken for dimly lit paper, and it gets brightened.

Two things guard against it. Each cell borrows the brightest value of the 3×3 cells around it, and nothing is brightened more than about three times. The worry was an ink blob wider than three cells, because the cell size follows the size of the photo and not how large the music is in it.

## 48 is the coarse end of a plateau

Cell size first. On six flattened pages of Chopin études only the divisor N changed, from 6 to 384, and we counted the paper pixels (ink and the page edge left out) that did not come out white.

[![Page 91 filtered with five cell sizes, and a bar chart of the six-page average: 69% of the paper left grey at N 6, 3.6% at 24, under 0.5% from 48 on](/blog/superscanner-paper-cell-size/01-cell-sizes.jpg)](/blog/superscanner-paper-cell-size/01-cell-sizes.jpg)

| N | Cell (on a 2,400px page) | Paper left grey |
|---|---|---|
| 6 | 400px | 69.1% |
| 12 | 200px | 35.1% |
| 24 | 100px | 3.6% |
| 48 | 50px | 0.5% |
| 96 | 25px | 0.3% |
| 192 | 12px | 0.3% |
| 384 | 6px | 0.6% |

Below 24 the shadow changes inside one cell while the cell holds one value. From 48 to 192 paper and ink come out the same. So 48 is where coarser gets worse and finer buys nothing. At 384 the cell is 6px and reads the paper off some thirty pixels; the 8px minimum already stops that.

## A cell smaller than a note head changes nothing for a long while

With no true macro shots at hand, one close-up was cropped tighter and tighter and enlarged to the same size. The same picture went through the current cell and one four times as large, and we compared how light the middle of thick ink came out (0 is black).

[![The same bars of music at four zoom levels: the input with the cell grid over it, the result with the current cell, and with a cell four times larger. Only the rightmost column shows mottled note heads](/blog/superscanner-paper-cell-size/02-closer.jpg)](/blog/superscanner-paper-cell-size/02-closer.jpg)

| Staff spaces along the long side | Cell ÷ space | Black print, ink brightness (now / 4×) | Faint print (now / 4×) |
|---|---|---|---|
| 38 | 0.78 | 3.5 / 3.5 | 139 / 137 |
| 19 | 0.39 | 3.0 / 2.2 | 144 / 139 |
| 14 | 0.29 | 2.2 / 0.8 | 148 / 137 |
| 10 | 0.22 | 12.2 / 3.0 | 167 / 140 |
| 7.6 | 0.16 | 33.0 / 9.6 | 189 / 141 |

Until a cell is 0.3 of a staff space, black ink moves by less than 3 out of 255. The 3×3 borrowing reaches three cells, and where the paper value still sinks the threefold limit catches it: black ink stays dark grey in colour and under the cut in black-and-white. It starts to show below ten staff spaces along the long side, which in a 16:9 photo is one staff filling the frame.

## Where ink washes out, the staff space cannot be read

A floor needs the staff space. The function that measures it counts "black run + white run" pairs down the columns and ignores pairs taller than an eighth of the picture. In a 16:9 photo a score larger than 14 spaces along the long side reads as zero.

[![Three bands along an axis of staff spaces per long side: where the staff space can be read, where the floor would enlarge the cell, and where ink washes out. Below, the tightest crop with faint print in black-and-white: holes in the note heads with the current cell](/blog/superscanner-paper-cell-size/03-ranges.jpg)](/blog/superscanner-paper-cell-size/03-ranges.jpg)

The floor would enlarge the cell between 14 and 48 spaces, where the ink is already fine (3.0 becomes 2.2). Ink washes out below 10, where no staff space is read and no floor applies. The fix leans on a measurement that fails exactly on the photos that need the fix.

The one case that really breaks is at the bottom of the figure: the tightest crop, print made half as strong, black-and-white. 14.4% of the ink's middle turns white with the current cell, 1.1% with the larger one.

## What was not added

- **The larger of a 48th and three staff spaces.** Same result wherever it applies, and a cell up to eight times larger. At 19 spaces that is a sixth of the long side, and N = 6 leaves 69% of the paper grey.
- **One staff space.** Loses less shadow, gains the same nothing.
- **Teach the measure to read larger staves, then apply the floor.** That serves a photo of a single staff, which nobody has sent, and the same function drives score flattening.
- **N = 96.** 0.5% becomes 0.3% for four times the cells.

## The same inference, wrong a second time

"A cell smaller than a note head punches a hole in it" had already been wrong once, for [the cell that separates ink from paper](/en/blog/2026-12-28-superscanner-ink-mask/). Both times the missing step was the same: between a sagging paper value and a changed result there are guards, and their margin has to be computed or measured. This time added one more rule. If a fix leans on another measurement, first check that the measurement works on the inputs that need the fix.

## Where it stands

Three comment lines changed; the output is identical. The cell stays at a 48th of the long side, 8px at least. Not measured: true macro shots (the tight pictures are crops enlarged), real faint print (ours was synthesised), heavy headline type in text documents, and pages with steeper shadows than these six. If a faint score shot one staff to the frame ever arrives with hollow note heads, that photo reopens this.
