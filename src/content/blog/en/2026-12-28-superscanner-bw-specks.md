---
title: "Half of what the black-and-white filter removed as dust was a dotted line in the score"
date: 2026-12-28T20:55:00+09:00
app: "superscanner"
tags: ["devlog", "image-processing"]
summary: "The black-and-white filter removes small isolated blobs as dust. Drawn as red circles, the removed spots stood in a row: the dots of an 8va line. On six pages of Chopin, 107 of the 213 removed blobs were black ink. Size now only says where to look; a blob goes only when it has no black pixel in it."
---

SuperScanner's black-and-white filter no longer removes a small dot for its size alone. If the blob has a black pixel in it, it is ink and it stays. Half of what the filter had been removing as dust was a dotted line in the score.

## The red circles stood in a row

After cutting the grey image into black and white, the filter removes small blobs that touch nothing else. One noisy sensor pixel spreads into a 3×3 smudge, and paper has flecks.

Figure 13 of [the numbers-in-pictures post](/en/blog/2026-12-28-superscanner-numbers-in-pictures/) marks every removed spot with a red circle. Page 91 says "16 specks removed". Above the third system, four circles sit side by side. Dust does not line up.

[![Page 91 in black and white: the brightness histogram with both cuts, and removed specks circled in red. Above the third system the circles form a row](/blog/superscanner-numbers-in-pictures/p91-13-black-white.jpg)](/blog/superscanner-numbers-in-pictures/p91-13-black-white.jpg)

Enlarged, it was an 8va line, the dotted line over a passage played an octave higher.

![Part of page 91 before the fix. The dotted line after the 8 is broken in several places](/blog/superscanner-bw-specks/dotted-before.png)

## "Nothing is smaller than a staccato dot" was wrong

The dust size goes with the page: 20 pixels at 300 dpi (3,508px on the long side), shrinking with the page's area. The number had a reason. At that size a staccato dot with its halo is more than twice as big, so anything smaller was taken not to be print.

A score has smaller print than that. Page 91 comes out at 1,585×2,235px, where the limit is 8 pixels. The dots of the line were 6–8 pixels with their halo. Their darkest pixel was 0, pure black, and they were removed anyway.

Two days earlier the same hole was closed on small pages, where the dot of an i disappeared: between the size limit and 9 pixels, a blob with black in it was kept. Below the size limit, "always dust" stayed. Half of one rule was fixed.

## Two builds of the core were enough to see what was removed

No dump code was added. The same photo went through a core with the speck removal switched off and through the unchanged core, and one result was subtracted from the other. What is left is what was removed. Each blob got its size and darkest pixel written down, and was looked at enlarged.

| Page | Removed before | Of those, black inside | Removed now |
|---|---|---|---|
| 87 | 14 | 2 | 12 |
| 88 | 34 | 15 | 19 |
| 89 | 33 | 21 | 12 |
| 90 | 28 | 10 | 18 |
| 91 | 21 | 9 | 12 |
| 92 | 83 | 50 | 33 |
| Total | 213 | 107 | 106 |

The count differs from the 16 in figure 13 because the run was set up differently. On pages 91 and 92 every black blob was checked by eye: 55 of 59 were dots of the dotted line. The other four (next to a fingering, next to a pedal mark, inside a staff, in the margin) could be print or a fleck. These are the 50 on page 92.

![The 50 blobs on page 92 that are black inside and now stay, each enlarged. Nearly all sit on a dotted line](/blog/superscanner-bw-specks/kept-dots.png)

## Size says where to look; black inside says what stays

One condition changed. Among small isolated blobs, only those with **no black pixel at all** are removed. Spread noise and pale flecks are still grey after the cut and go as before. Ink is black inside however small it is.

![The same part after the fix. The dotted line runs unbroken](/blog/superscanner-bw-specks/dotted-after.png)

The cost: a small fleck that is truly black now stays, because nothing tells it from a dot. That side was chosen on purpose. Dust left behind is one extra dot on the page. A dot removed changes the music: a staccato or an augmentation dot is gone.

Three alternatives lost.

- **Lowering the limit from 20 to 5.** How small the dots get depends on the edition and the photo. Fitting the number to one more "smallest print" fails on the next one.
- **Keeping only blobs that stand in a row.** That saves the dotted line, but a staccato dot or the dot of an i stands alone.
- **Keeping blobs near a note head.** The filter would have to understand scores, and text pages have no note heads.

## The removed spots were drawn and still not read

The circle figure already existed. With the circles in a row, only the number "16 specks" was read. When a filter that removes things marks what it removed, each mark needs to be looked at enlarged. A row or an even spacing is not dust.

The tests had the same gap: every dot on the made-up pages was the size of a staccato dot. A new test puts twelve 2×1 pixel black dots and twelve grey flecks of the same size on a big page. The old core kept none of the dots; now all twelve stay and every grey fleck goes.

## Where it stands

Black-and-white results over 2,350px on the long side change. Shrunk to 1,400px, the same six pages still lose some dots of the line: there the cut itself turns them grey before the speck step sees them. That is a different stage and was not part of this fix.
