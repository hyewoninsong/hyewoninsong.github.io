---
title: "Four numbers that tell ink from paper — and the fix we measured and did not ship"
date: 2026-12-28T10:44:47+09:00
app: "superscanner"
tags: ["devlog", "data"]
summary: "Before the scanner can straighten a curved page of music it has to decide, pixel by pixel, what is ink. We drew what the four numbers in that step do on real photos, then tried tying one of them to the size of the staff. Nothing measurable improved, so the code stayed as it was."
---

To flatten a curved page of sheet music, SuperScanner follows the staff lines and note stems. Before it can follow anything it has to decide, for every pixel, whether it is ink or paper. That step has four numbers in it: the brightest 10%, a 3×3 neighbourhood, the darkest 1/200, and 0.3. The [previous post](/en/blog/2026-12-28-superscanner-numbers-in-pictures/) gave this step one line. This one takes it apart, and records a change we tried and dropped.

## Five rows of numbers make up this step

We already had a set of pictures of six Chopin étude pages, with what each correction step found drawn onto the photo. This is step two for page 92: on the left a part of the grey trace image at 3×, on the right the pixels judged to be ink.

[![Page 92. Ink mask: part of the grey trace image at 3×, the pixels judged to be ink, and the table of five numbers below](/blog/superscanner-numbers-in-pictures/p92-02-ink.jpg)](/blog/superscanner-numbers-in-pictures/p92-02-ink.jpg)

The table under the picture is the whole step. In English:

| Number | What it looks for | Value on page 92 | Verdict |
|---|---|---|---|
| Block max(8, shorter side/40) | The size of the block paper brightness is read from | 42px (image 1686×2400) | - |
| The brightest 10% | That block's paper brightness. In shadow, the paper at that spot is still the reference | Per block | - |
| The darkest 1/200 | How dark this page's print is (black print = 1) | Print level 1.00 | Black print |
| 0.3 (floor) | Below this print level the page counts as blank | 1.00 ≥ 0.3 | Pass |
| 0.3 × print level | This much darker than paper is ink | Pixels over 30% darker than paper. 10.9% of the page is ink | - |

The marks were drawn from a copy of the core with dump code added. The decision logic was not touched.

The six pages side by side:

| Page | Trace image | Block | Print level | Pixels judged ink |
|---|---|---|---|---|
| 92 | 1686×2400 | 42px | 1.00 | 10.9% |
| 91 | 1709×2400 | 42px | 1.00 | 11.4% |
| 90 | 1690×2400 | 42px | 1.00 | 12.3% |
| 89 | 1693×2400 | 42px | 1.00 | 12.3% |
| 88 | 1699×2400 | 42px | 1.00 | 13.8% |
| 87 | 1717×2400 | 42px | 1.00 | 11.1% |

All six are the same book under the same light. The block is 42px on every page, the print level 1.00, the staff space 14px. So these six never exercise rows three and four: the cut moving for faint print, and the floor that calls a page blank. That is why the sections below use other photos and lowered contrast. The same picture for the other five pages is at the end.

## Ink is a pixel more than 30% darker than the paper around it

A single brightness cut does not work. An open book is darker toward the spine, and a hand or the phone throws a shadow. Paper in shadow is often as dark as ink in the light. So the scanner first estimates how bright the paper is at every spot, then divides.

darkness = 1 − pixel ÷ paper at that spot

0 is bare paper, 1 is pure black. Shadow darkens the paper estimate too, so shadow itself stays near 0. Above 0.3 is ink.

[![The grey photo, the estimated paper brightness, darkness, and the ink mask. The light falling off to the right shows up in the paper map and is gone from the darkness picture](/blog/superscanner-ink-mask/four-steps.png)](/blog/superscanner-ink-mask/four-steps.png)

The paper map in the top right has no notes in it at all. Only the lighting is left. Making that map is half of this step.

## Paper brightness is read from the brightest tenth of each block

The picture is cut into square blocks 1/40 of its shorter side (never under 8px). In each block the pixels are counted from the brightest down, and the brightness reached at 10% is that block's paper value.

Here is one block that a note head covers 72% of.

[![One block on a note head and the histogram of its pixels: median 19, brightest tenth 173, brightest pixel 178](/blog/superscanner-ink-mask/block-vote.png)](/blog/superscanner-ink-mask/block-vote.png)

- **The median (19)** is ink. When ink covers more than half a block, the median points at ink. In music that is common.
- **The brightest pixel (178)** is right here, but it rests on one pixel. A glint or a speck of noise becomes the paper value.
- **The brightest tenth (173)** finds the paper as long as a tenth of the block is paper, and skips the few pixels that stick out.

## A block full of ink borrows paper from its neighbours

Some blocks are not even one-tenth paper: a thick beam, the middle of a note head, a heading. Their value drops. Those are the dark cells on the left.

[![Per-block values have dark cells here and there; taking the brightest of each 3×3 neighbourhood fills them all](/blog/superscanner-ink-mask/neighbour-max.png)](/blog/superscanner-ink-mask/neighbour-max.png)

So each block takes the brightest value among itself and the eight around it, then the grid is blurred by one block and interpolated per pixel.

There is a cost. Picking the brightest leans the estimate bright, so just inside a shadow edge the paper reads a little too bright and the pixels a little too dark. That is why the window stays at three blocks, 7.5% of the shorter side.

## The 0.3 cut follows how dark this page's print is

0.3 was set for black ink. Grey print, pencil and pale photocopies reach a fraction of that, and the same cut would turn their thin strokes into paper.

So each page's print level is measured first: the darkness that **the darkest 1/200 of the page** reaches, divided by what black print measures (0.8), capped at 1. The cut is 0.3 times that.

Why 1/200: on a page with print, the darkest 0.5% is the solid core of strokes. The single darkest pixel would be fooled by a speck; a larger share starts to include the grey edges of strokes on a sparse page.

We lowered the contrast of a real photo to imitate faint print.

[![Black print measures 1.00 and cuts at 0.30. At 45% contrast it measures 0.40, the cut drops to 0.12 and the ink is still found. At 20% it measures 0.16, the cut stays at 0.30 and no ink is found](/blog/superscanner-ink-mask/print-level.png)](/blog/superscanner-ink-mask/print-level.png)

At 45% contrast the level reads 0.40, the cut moves to 0.12, and the mask is nearly the same as for black print. The third row is the next section.

## Under 30% of black, the page counts as blank

This 0.3 is a different number from the cut. If the print level comes out below 0.3, the cut is not moved at all.

A strip of empty margin shows why. Its darkest 1/200 is not print; it is paper grain and print showing through from the other side. It measured 0.08.

[![An empty margin. With the rule, no ink. Had the cut been scaled down to 0.023, the grain and the show-through would all turn into ink](/blog/superscanner-ink-mask/blank-paper.png)](/blog/superscanner-ink-mask/blank-paper.png)

Scaled, the cut would be 0.3 × 0.08 = 0.023, and 25% of this margin would be painted as ink. Stopping at 0.3 leaves it empty.

The cost is the third row above. A score at 20% contrast is still readable by eye, but it measures 0.16, is treated as blank, and is not recognised as music. That range was given up because nothing there tells print from stains.

## We set out to tie the block size to the staff

"1/40 of the shorter side" looked wrong. A block has two jobs:

- be **smaller** than the scale at which light changes, which goes with the page;
- be **larger** than a blob of ink, so the 3×3 window always holds some paper, which goes with the staff, not the page.

A whole page satisfies both. Crop a single staff into a long strip and the shorter side shrinks: blocks become 10px while note heads stay 40px, and the 30px window fits inside a head. The paper value becomes the ink value, and the head should be punched out as paper. A floor of a few staff spaces would fix it. That was the reasoning.

We cropped the same photo into a strip and ran it.

[![The same notes. Fed whole, the paper map is smooth; cropped to a strip, it has a dark smudge at every note head. The ink masks are almost identical](/blog/superscanner-ink-mask/strip-holes.png)](/blog/superscanner-ink-mask/strip-holes.png)

The first half held. The paper map dipped at every note head, from 161 down to 83.

The second half did not. Of 108,984 pixels darker than 60, four dropped out of the ink.

The reason is margin. For a pixel of brightness 20 to fall under the cut, the paper value has to fall below 29. Halving it is nowhere near. The brightest tenth and the 3×3 maximum back each other up.

At first we read the mask by eye and wrote that the heads were hollowed. Those were the gaps that are always there between stacked note heads. It took putting the mask next to the whole-photo one and counting the differing pixels to see it.

## Larger blocks did not flatten the page any better

What does change is the grey fringe around strokes. At 40px blocks the mask has 5% more ink, all of it blurred edge around brightness 76.

[![The strip at 10, 20, 40 and 80px blocks. The smudges are gone from 20px up, and the four ink masks are nearly the same](/blog/superscanner-ink-mask/block-sizes.png)](/blog/superscanner-ink-mask/block-sizes.png)

The mask never becomes output pixels; it only guides the tracing. So the thing to compare is the flattened page: how far staff lines still wander, for the typical line and the worst lines, in staff spaces.

| Picture | Block now | Typical line (now → 40px) | Worst lines (now → 40px) |
|---|---|---|---|
| A strip (2400×433) | 10px | 0.206 → 0.211 | 0.303 → 0.289 |
| Another strip (2400×451) | 11px | 0.250 → 0.198 | 0.306 → 0.379 |
| The uncropped photo (2400×1351) | 33px | 0.233 → 0.260 | 0.730 → 0.565 |

In all three, one number got slightly better and the other worse. The scanner only takes a change when both improve, and this one did not qualify.

## Three staves are enough for 1/40

From a real photo of a book we cropped three staves: 2400×965, a staff space of 21px, blocks of 24px.

[![Three staves cropped from a photo, and the flattened result](/blog/superscanner-ink-mask/three-staves.png)](/blog/superscanner-ink-mask/three-staves.png)

| Block | Typical line | Worst lines |
|---|---|---|
| Before | 1.880 | 3.144 |
| 12px | 0.089 | 0.168 |
| 24px (now) | 0.089 | 0.168 |
| 40px | 0.095 | 0.166 |
| 80px | 0.095 | 0.166 |

Half the size or three times the size, the result is the same.

## The narrowest strip fails for a different reason

Cropped tighter still (2400×311), the strip is not recognised as music. Changing the block to 20, 40 or 80px made no difference.

The cause is in the next step. When measuring the staff space, gaps larger than 1/8 of the picture's height are not counted, so that the gap between systems is not mistaken for it. This strip is 311px tall with a 40px space, over the 38px limit. A staff is four spaces, so any picture where one staff fills more than half the height hits this.

In this strip dark pixels really did drop out of the ink: 1,425 of 131,827. They were not note heads.

[![The narrowest strip. The dark pixels that dropped out, in red, run along the shadow of the book's spine, not the notes](/blog/superscanner-ink-mask/narrow-strip-holes.png)](/blog/superscanner-ink-mask/narrow-strip-holes.png)

1,336 of them lie along the shadow line of the spine. With 8px blocks the paper value follows that thin shadow down and calls it paper, which is closer to right than wrong.

## The same picture for the other five pages

Block 42px, print level 1.00 and the pass verdict are the same on all five. Only the share of ink differs.

### Page 91

Trace image 1709×2400, 11.4% of the page is ink.

[![Page 91. Ink mask: the grey trace image, the pixels judged to be ink, and the table of five numbers](/blog/superscanner-numbers-in-pictures/p91-02-ink.jpg)](/blog/superscanner-numbers-in-pictures/p91-02-ink.jpg)

### Page 90

Trace image 1690×2400, 12.3% of the page is ink.

[![Page 90. Ink mask: the grey trace image, the pixels judged to be ink, and the table of five numbers](/blog/superscanner-numbers-in-pictures/p90-02-ink.jpg)](/blog/superscanner-numbers-in-pictures/p90-02-ink.jpg)

### Page 89

Trace image 1693×2400, 12.3% of the page is ink.

[![Page 89. Ink mask: the grey trace image, the pixels judged to be ink, and the table of five numbers](/blog/superscanner-numbers-in-pictures/p89-02-ink.jpg)](/blog/superscanner-numbers-in-pictures/p89-02-ink.jpg)

### Page 88

Trace image 1699×2400, 13.8% of the page is ink.

[![Page 88. Ink mask: the grey trace image, the pixels judged to be ink, and the table of five numbers](/blog/superscanner-numbers-in-pictures/p88-02-ink.jpg)](/blog/superscanner-numbers-in-pictures/p88-02-ink.jpg)

### Page 87

Trace image 1717×2400, 11.1% of the page is ink.

[![Page 87. Ink mask: the grey trace image, the pixels judged to be ink, and the table of five numbers](/blog/superscanner-numbers-in-pictures/p87-02-ink.jpg)](/blog/superscanner-numbers-in-pictures/p87-02-ink.jpg)

## Where it stands

No code changed. What we kept is the record: why the block is not tied to the staff, the numbers, and a corrected sentence where we had written "hollowed" from looking alone.

The next numbers to question are 1/200 and 0.3. An empty margin measured 0.08 and a readable score 0.16, so a better boundary may sit somewhere between. We have not yet measured how often real pencil scores fall in that range.
