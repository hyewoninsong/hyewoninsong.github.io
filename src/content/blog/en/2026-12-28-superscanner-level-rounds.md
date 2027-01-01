---
title: "Why levelling runs only twice — run until it stops improving, and what is left after two rounds is one pixel"
date: 2026-12-28T19:40:00+09:00
app: "superscanner"
tags: ["devlog", "image-processing"]
summary: "The scanner flattens a bent score by trying a correction, measuring again and keeping it only if the page got straighter, at most twice. This post walks through one round on a real photo, then lifts the cap to ten rounds on six pages. After two rounds the typical staff line strays by one pixel, and the extra rounds do not hold up when scored by a second, independent tracer."
---

SuperScanner flattens a bent score by trying a correction, measuring again, and keeping it only if the page got straighter. It does this at most twice. The obvious question: why stop at two instead of going on until nothing improves? I lifted the cap to ten rounds, ran six pages of Chopin études, and kept the cap at two. Before the reasons, here is what one round does, drawn from the intermediate data of page 92.

## A round builds a map, redraws the page, and measures again

A round has two steps: level the staff lines, then stand the stems and bar lines upright. Both follow the same frame. This post follows the levelling; the arithmetic is covered in [the four steps of levelling](/en/blog/2026-12-28-superscanner-wander-level/) and [turning slopes into a path](/en/blog/2026-12-28-superscanner-level-remap/).

First, slopes are read off the traced staff lines. A line has one height per vertical strip, one staff space wide. The heights are smoothed over five points, and the slope at a point is the height difference of its two neighbours divided by their distance. (Changed on 2027-01-02: the slope is now that of a straight line fitted through two points either side. Why is in [the post on curled staff ends](/en/blog/2027-01-02-superscanner-staff-ends/).)

[![The top system of page 92 with its staff lines coloured by slope, and one line enlarged to show the per-strip points and the slope arithmetic](/blog/superscanner-level-rounds/01-slopes.jpg)](/blog/superscanner-level-rounds/01-slopes.jpg)

Slopes exist only where a line passed: 5.5% of the grid on this page. Notes and text between the staves have to move too, so the slopes are spread over the whole page.

[![Left: page 92 with slope painted only in the cells a line crossed. Right: the same page after spreading, coloured everywhere](/blog/superscanner-level-rounds/02-spread.jpg)](/blog/superscanner-level-rounds/02-spread.jpg)

Then, from the middle column outwards, one staff space at a time: next height = this height + column step × slope here. The path is where the line at that height ran in the photo. Subtracting the path's mean leaves how far to push each point, without moving the line as a whole.

[![Page 92 with the followed paths in green from the middle column, and a graph of one path with its mean](/blog/superscanner-level-rounds/03-follow.jpg)](/blog/superscanner-level-rounds/03-follow.jpg)

## The push shrinks fast from round to round

The 343 paths together are a map of how far up or down each point is pushed. Here are the maps page 92 produced in three rounds, on one colour scale.

[![The maps of rounds 1, 2 and 3 for page 92: strong blue and red, then a few faint patches, then almost white](/blog/superscanner-level-rounds/04-shift-rounds.jpg)](/blog/superscanner-level-rounds/04-shift-rounds.jpg)

Round 1 pushes up to 38.4px, 2.75 staff spaces. Round 2 reads what round 1 left off a nearly flat page and pushes up to 9.5px. Round 3's map is almost white: half the page moves 0.13px or less.

## Whether to keep it is decided by tracing again

The page is redrawn with the map and the staff lines are traced from scratch. A line's bend is its highest point minus its lowest, in staff spaces. Sort the lines by bend and look at two of them: the middle one is the "typical line", the one at the top tenth is the "worst line".

[![The top system of page 92 before and after levelling, every line's bend as sorted bars before and after, and the table of checks](/blog/superscanner-level-rounds/05-measure.jpg)](/blog/superscanner-level-rounds/05-measure.jpg)

A step is kept only if it passes three checks.

- **The gain is larger than the measuring error.** 5%, plus 0.02 of a staff space, because line positions jitter by about that much. Round 1 on page 92 had to get below 1.509 × 0.95 − 0.02 = 1.414 spaces and reached 0.200.
- **Neither number pays for the other.** One of typical and worst must pass that threshold, and the other must not get worse by more than 0.02 spaces.
- **It still sees what it saw.** The total length of traced lines must stay above 90%. A line that is lost is not measured, so losing the bent ones would read as an improvement.

All three exist for one reason: the eye that proposes the correction is the eye that grades it.

## Page 92 kept nothing in round 3

[![Every verdict of rounds 1 to 3 on page 92 as before, after and threshold bars: rounds 1 and 2 kept, round 3 dropped](/blog/superscanner-level-rounds/06-verdicts.jpg)](/blog/superscanner-level-rounds/06-verdicts.jpg)

Round 3 took the typical line from 0.090 to 0.071 spaces. That is 21%, but with the 0.02 margin the threshold was 0.065. The upright step fell short of its 5% too. A round that keeps nothing ends the loop, so with the cap at ten this page still stops at three. The result is pixel-identical to stopping at two, and costs 0.24 seconds more.

## Three of six pages ended in round 3

[![The typical bend measured by the core, round by round, for six pages. Pages 88, 90 and 92 stop at round 3; 87 goes to round 6, 89 to round 7, 91 to round 4](/blog/superscanner-level-rounds/07-rounds-core.jpg)](/blog/superscanner-level-rounds/07-rounds-core.jpg)

Pages 87, 89 and 91 went further; page 89 only stopped in its seventh round. But from round 3 on, their typical line sits on the orange dashed line and does not move.

## What is left after two rounds is one pixel

The dashed line is 0.071 spaces. These pages are traced on a picture where a staff space is 14px, and one pixel of 14 is 0.071. After round 2, the core's typical line read 0.068–0.101 spaces across the six pages.

[![A typical line of page 92 after two rounds, enlarged until the pixels show, and graphs of the typical and the worst line moving within one or two pixels across the page](/blog/superscanner-level-rounds/08-one-pixel.jpg)](/blog/superscanner-level-rounds/08-one-pixel.jpg)

Round 3 is an attempt to straighten that one pixel with a ruler that itself jitters by 0.3px.

## Scored by a second tracer, the extra rounds do not help

Every number so far is the core's own. So the results were scored again by a tracer that shares no code with it.

[![Typical bend, worst bend and time for six pages, stopped at two rounds and run to the end: three pages identical, three mixed, all slower](/blog/superscanner-level-rounds/09-other-eye.jpg)](/blog/superscanner-level-rounds/09-other-eye.jpg)

Three pages are the same picture. On the other three, one number improves and the other gets worse: page 87's worst lines go from 1.03 to 0.59 spaces while its typical line goes from 0.16 to 0.18; page 89 does the opposite, its worst lines going from 0.65 to 0.83. On page 91 the core judged round 3 to have improved the typical line from 0.071 to 0.050; the second tracer reads 0.22 before and 0.26 after. Averaged over six pages, the typical line goes from 0.172 to 0.170 spaces and the time per page from 0.83 to 1.40 seconds.

## What a later round fixes is what came back between rounds

[![The worst line of page 89 from round 3 to round 7: round 5 takes it from 0.214 to 0.143, and at the start of round 6 it reads 0.255](/blog/superscanner-level-rounds/10-chase.jpg)](/blog/superscanner-level-rounds/10-chase.jpg)

Round 5 took page 89's worst line from 0.214 to 0.143 spaces and was kept. Measured again at the start of round 6, it reads 0.255. Round 6 took that to 0.180 and was kept as well. Between rounds, after the upright step and a fresh trace, the same line reads 0.03–0.11 spaces differently.

The 5% + 0.02 threshold guards one comparison against chance. Run many comparisons and chance clears it now and then; that round pushes back what drifted up and records an improvement. The 0.192 after round 3 was 0.180 four rounds later.

## By eye, there is nothing to tell apart

Page 87's worst lines are the one number in this experiment that argues for more rounds. So here are the bands where the two results differ most, for page 87 and for page 89, which went the other way.

[![The same band of pages 87 and 89, stopped at two rounds and run to the end, with straight cyan guide lines laid over them; no difference in the staff lines is visible](/blog/superscanner-level-rounds/11-same-place.jpg)](/blog/superscanner-level-rounds/11-same-place.jpg)

Even against the guide lines I could not say which is straighter.

## So the cap stays at two

- **Until nothing improves.** 0.002 spaces better on the typical line, 0.58 seconds (70%) more per page, and every page pays for one last round that keeps nothing.
- **Three rounds.** Typical 0.172 → 0.167, worst 0.652 → 0.660, 0.25 seconds (30%) more per page.
- **A third round only where much is left after two.** Sound in principle, but there is no photo to test it on: the most left after round 2 on these pages is 0.101 spaces.

## Where it stands

No code changed; the measurement went into a decision record. Three things were not measured. The six pages come from one book, the same photos the thresholds were tuned on. The second tracer has an error of its own that I did not size, so differences around 0.04 spaces were not read either way. And all six pages were traced at 14px per staff space; a score photographed larger has a smaller one-pixel floor. A photo that still shows more than 0.2 spaces after two rounds is what would reopen this.

## 2026-12-28 — Not level twice then upright twice: the steps alternate

"At most twice" can be read as levelling twice and then setting the stems upright twice. The real order is level, upright, level, upright. Someone asked whether alternating would work better than doing each kind in a block; it already alternates, so I measured what the order is worth.

[![Page 92 at the start and after each of the four steps. Top row: staff lines coloured by slope. Bottom row: upright strokes coloured by the side they lean to, with the typical bend and the lean written under each state](/blog/superscanner-level-rounds/12-alternate-steps.jpg)](/blog/superscanner-level-rounds/12-alternate-steps.jpg)

All four steps were kept on page 92. Levelling took the typical line from 1.509 to 0.199 spaces, then the upright step took the strokes' lean from 0.86° to 0.53°. Round 2 does the same to what is left: 0.189 to 0.085 spaces, 0.55° to 0.50°.

The grey numbers are the reason for alternating. The upright step only pushes sideways, yet tracing the staff lines again afterwards reads 0.189 spaces where levelling had left 0.199. Each step slightly changes the picture the other one measures, and in alternating order the next step always starts from a fresh reading.

### Reordering the same four steps stays inside the noise

I ran the six pages with the steps reordered and scored the results with the second tracer.

[![Three bar charts comparing the two orders on six pages and their mean: typical bend, worst bend and the lean of long strokes. Pages go either way and the means are nearly equal](/blog/superscanner-level-rounds/13-order.jpg)](/blog/superscanner-level-rounds/13-order.jpg)

| Order | Typical line | Worst lines | Long strokes | Time |
|---|---|---|---|---|
| level → upright → level → upright (now) | 0.172 | 0.652 | 0.088° | 0.85 s |
| level → level → upright → upright | 0.173 | 0.693 | 0.093° | 0.85 s |
| upright → level → upright → level | 0.170 | 0.713 | 0.099° | 0.85 s |
| upright → upright → level → level | 0.197 | 0.755 | 0.096° | 0.84 s |

Time is the same: a step costs one redraw and one re-measure, so the cost comes from the number of steps, not their order. The results do not separate either. The current order and the blocked one differ by 0.001 spaces on the typical line and 0.04 on the worst lines, and single pages go both ways. That is the size of difference the earlier experiment declined to read, and I leave it unread here too.

### What alternating buys is the stopping rule

The numbers do not pick an order, so the code stays as it is. What alternating does give is structure: level and upright form one round, so a single rule, "stop after a round that keeps nothing", ends the work, and a flat page pays for two steps only. In blocks, each kind would need its own stopping rule, and no levelling step would follow either upright step to pick up what it moved. Alternating, at least the first one is followed.

## History

- 2026-12-28 — Lifted the round cap to ten on six pages; the cap stays at two
- 2026-12-28 — Showed the order of the four steps (level, upright, level, upright) and compared three other orders
