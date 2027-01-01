---
title: "Bend is measured on long lines only — what 0.3 × width does, and the four steps that level a staff"
date: 2026-12-28T16:21:24+09:00
app: "superscanner"
tags: ["devlog", "image-processing"]
summary: "Before and after it flattens a score, the scanner measures how far the staff lines stray from level and keeps the result only if they got straighter. Here is why it measures only lines longer than 30% of the page width, and how levelling works — slopes, spreading, following, subtracting the row mean — drawn from the intermediate data of a real photo."
---

SuperScanner flattens a bent score by trying a correction, measuring again, and keeping it only if the page got straighter. Two stages that the [overview post](/en/blog/2026-12-28-superscanner-numbers-in-pictures/) passed in one picture each drew two questions: why the lines used for measuring bend are picked with 0.3 × width, and how the levelling itself works. The pictures below come from the intermediate data of one page, page 92 of a book of Chopin études.

## Bend is the gap between a line's highest and lowest point

For each traced staff line, take the highest point minus the lowest and divide by one staff space (14px on this page). The median over all lines is the "typical line"; the value at the top tenth is the "worst line". Page 92 reads 1.51 and 3.14 spaces.

The measure has a weakness: it grows with the length of the line. Below is the worst line of page 92, seen whole, through the middle 30% of the page width, and through the middle 10%. Same paper; it reads 3.14, 2.16 and 0.75 spaces.

[![The most bent staff line of page 92 drawn three times: 3.14 spaces over its whole length, 2.16 through a window of 30% of the page width, 0.75 through 10%](/blog/superscanner-wander-level/window.png)](/blog/superscanner-wander-level/window.png)

## So only lines longer than 30% of the page width are measured

Staff lines are not always traced end to end. Under beamed notes the line is hidden and the trace breaks into short pieces. Put those in the same list as the long lines and they read as "barely bent", pulling the median down.

0.3 × width does not decide what is a staff line — that was settled a stage earlier. It only picks **which accepted lines are measured**. On page 92, 52 of 55 lines stay. The three left out read 0.61, 0.95 and 0.91 spaces, well under the typical 1.51.

[![Left: page 92 with the 52 measured lines in green and the 3 short ones in orange. Right: the median bend the 52 long lines would read if only part of each were seen — 0.19 spaces at 10% of the width, 0.79 at 30%, 1.51 for the whole line](/blog/superscanner-wander-level/long-lines.png)](/blog/superscanner-wander-level/long-lines.png)

The chart cuts the 52 long lines on purpose: seen through 10% of the page width they read 0.19 spaces, through 30% 0.79, whole 1.51.

It matters more because the number is compared before and after a correction. If the corrected page happens to be traced in shorter pieces, bend would drop with the paper unchanged. Measuring long lines only keeps most of that illusion out of the verdict. A page with no line over 30% is measured on all its lines.

## The value 0.3 itself was not tested by these five pages

Before flattening, with and without the cut:

| Page | Lines traced | Under 30% | Typical (all → long only) | Worst (all → long only) |
|---|---|---|---|---|
| 88 | 71 | 2 | 1.07 → 1.07 | 1.60 → 1.71 |
| 89 | 59 | 0 | 2.80 → 2.80 | 3.96 → 3.96 |
| 90 | 58 | 2 | 1.38 → 1.38 | 2.07 → 2.07 |
| 91 | 59 | 4 | 1.07 → 1.09 | 1.89 → 1.89 |
| 92 | 55 | 3 | 1.50 → 1.51 | 3.14 → 3.14 |

With at most four short lines a page, the numbers hardly move. Why a cut exists is clear from the pictures; why it is 0.3 and not 0.25 or 0.4 is recorded nowhere. It takes a score whose lines break into dozens of pieces to test it.

## Levelling does not rotate the picture

It builds a map: for every point of the result, how far up or down to look in the source. A book page bends differently from place to place, so one rotation cannot do it. Four steps.

**One: slopes from the lines.** Each traced line is smoothed over five points, the slope taken at every point (changed on 2027-01-02 to the slope of a straight line fitted through two points either side: the mean repeated the end value where a line runs out and [left the ends of the staves curled](/en/blog/2027-01-02-superscanner-staff-ends/)), and the values dropped into a grid of 7px cells (half a staff space). On page 92, 4,573 of 83,248 cells get a value.

**Two: spread.** Notes and text away from the lines must move too, so every cell needs a slope. Three scales are mixed: a tight blur (1.5 spaces) near the data, one four times wider for the gaps, and the page average beyond that.

[![Left: slopes only where lines pass. Right: after spreading, the whole page has a slope. Blue rises to the right, red falls](/blog/superscanner-wander-level/slope-spread.png)](/blog/superscanner-wander-level/slope-spread.png)

The top two systems rise to the right and turn down at the edge; the bottom two do the opposite.

**Three: follow from the middle column.** Take a row of the result, start at the middle column and walk right, then left, stepping up or down by the local slope. The path says where the content of that row sat in the source, column by column. Page 92 has 343 rows followed across 121 columns.

[![Paths followed left and right from the middle column (orange) over page 92; the close-up shows them bending with the staff](/blog/superscanner-wander-level/follow.png)](/blog/superscanner-wander-level/follow.png)

**Four: subtract each row's mean.** After step three the middle column stays put and all the shift piles up at the ends. Subtracting the row's average shift moves the same shape as a whole, so each line straightens around its own mean height. On the row that moves most, the largest shift drops from 46.0px to 38.4px — less content pushed out of the frame.

[![One row's shift drawn twice: pinned at the middle column with a largest shift of 46.0px, and balanced after subtracting the mean, 38.4px](/blog/superscanner-wander-level/row-mean.png)](/blog/superscanner-wander-level/row-mean.png)

A page tilted as a whole is handled by the same steps: a constant slope gives straight paths, and the map pushes the two ends in opposite directions around the middle.

## Then it measures again

The page is redrawn with the map and traced from scratch. Typical 1.51 → 0.20 spaces, worst 3.14 → 0.52, and the lines it saw before are still seen, so the step was kept.

[![The top system of page 92 before and after levelling, with the traced staff lines in red](/blog/superscanner-wander-level/before-after.png)](/blog/superscanner-wander-level/before-after.png)

## Where it stands

No code changed. The reason for the cut holds up in pictures; the value 0.3 is not exercised by the photos we have. A page of dense beamed sixteenths, where staff lines break into many pieces, is what it takes to see whether 0.2 or 0.4 would flip a verdict.
