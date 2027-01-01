---
title: "The ends of the staves stayed curled — an average was making up values where a line runs out"
date: 2027-01-02T03:21:00+09:00
app: "superscanner"
tags: ["devlog", "image-processing"]
summary: "Flattening a photo of an open book left the last few staff spaces by the gutter curled. The lines were traced to their ends; the step that reads slopes off them repeated the end value in a moving average and so flattened the steepest slope on the page. On fifteen real photos the lines with an end left over went from 55 to 21, not to zero. Eleven figures."
---

SuperScanner flattens a photo of a bent score by tracing the staff lines and levelling them. On pages of an open book the staves came out straight except for the last four or five staff spaces beside the gutter, which stayed curled. The lines had not been lost. The step that reads slopes off the traced lines was inventing values where a line ends. That one step is fixed, and measured on fifteen real photos.

## Straight staves, curled ends by the gutter

Page 75 of a Chopin volume, a right-hand page, so the gutter is on the left. In the flattened result both staves of the first system curl downwards at their left ends. Everything else is level.

[![The photo of page 75, the result before the fix, and its top left corner enlarged. Both staves of the first system curl down over their first four or five spaces](/blog/superscanner-staff-ends/01-symptom.jpg)](/blog/superscanner-staff-ends/01-symptom.jpg)

Other pages of the same book did the same, always on the gutter side: left-hand pages 78 and 80 curl at the right end.

## The tracer had followed the curl

The first suspect was the tracer. A clef and a brace cover the start of every line, so perhaps lines were picked up late. Drawing the traced lines over the ink the tracer read shows otherwise: before flattening and after two rounds of it, the red lines follow the curl right to the end.

[![Traced lines drawn in red over the ink of the first system, before and after flattening. Both times the lines follow the curl at the left end](/blog/superscanner-staff-ends/02-followed.jpg)](/blog/superscanner-staff-ends/02-followed.jpg)

A tracer that sees the leftover curl means the correction saw it and still did not remove it. The loss was in the next step: turning a traced line into "how steep is it here".

## Beside the gutter a line turns within eight spaces

The top line of page 75 descends gently to the right, then within its last eight spaces on the left it turns the other way and drops 19px, more than one staff space (14px in the traced picture). The slope is +0.11 mid-page and −0.28 at the end point.

[![Height of the top line of page 75 across the page, and its first fourteen spaces enlarged. It drops 19px within the last eight spaces](/blog/superscanner-staff-ends/03-kink.jpg)](/blog/superscanner-staff-ends/03-kink.jpg)

The steepest slope of a bent page is not in the middle. It sits exactly where the lines end.

## Repeating the end value shaved the slope at the end

A traced line is one height per staff space. Slopes were read in two steps: smooth the heights with a five-point mean, then take the difference of the two neighbours. Where the line ends there are no outer neighbours, so the mean reused the end point's height for the missing ones.

Work it through on a straight ramp and the effect is plain. The end is lifted and the ramp lies flatter: no slope at all at the end point (it has no two neighbours), 0.7 of the true slope next to it, 0.9 after that.

[![On a straight ramp, a mean that repeats the end value lifts the end; the slope read from it is missing at the end, then 0.7, 0.9 and 1.0 of the true slope](/blog/superscanner-staff-ends/04-repeat.jpg)](/blog/superscanner-staff-ends/04-repeat.jpg)

The steepest place lost the most, and a slope read too small is a bend corrected too little. On the real lines it is the same: averaged over four lines of the first system, the old method read −0.11 next to the end where the new one reads −0.16, and the end point had no value before. Four places in, the two agree.

[![Slopes read by both methods over the first fourteen places of four lines of page 75. They agree from the fourth place in and part towards the end](/blog/superscanner-staff-ends/05-slopes.jpg)](/blog/superscanner-staff-ends/05-slopes.jpg)

The thin lines are single staff lines. At the last two places they disagree widely: that is where clef and brace overlap the line and its height is unsure. This matters below.

## A straight line through the points that exist

The fix is that step alone. At each point, fit a straight line through the heights of up to two points either side and use its slope. At an end, fit only the points that are there: three at the end point, four next to it. Nothing is made up, and a straight ramp reads true to its end.

Tracing, spreading the slopes over the page and [the two rounds](/en/blog/2026-12-28-superscanner-level-rounds/) are unchanged. On page 75 the end point of a line used to sit 0.16 of a space off the rest of its line after two rounds, on average; now it is 0.08.

[![How far the first ten places of the lines of page 75 sit from the middle of their line after one and two rounds. Before: 0.16 of a space left at the end. Now: 0.08](/blog/superscanner-staff-ends/06-rounds.jpg)](/blog/superscanner-staff-ends/06-rounds.jpg)

The gutter corners, before and after, same photos and same corners:

[![The gutter-side ends of pages 75, 78 and 80 before and after the fix](/blog/superscanner-staff-ends/07-corners.jpg)](/blog/superscanner-staff-ends/07-corners.jpg)

## Fifteen photos: 55 lines with a curled end became 21

Six pages we already had plus nine new ones, from this book and another. On the lines traced again after flattening, we counted those whose end point is more than 0.3 of a space off the middle of the line.

[![Lines with an end more than 0.3 of a space off, per photo, before and now, and the totals: 55 to 21](/blog/superscanner-staff-ends/08-fifteen.jpg)](/blog/superscanner-staff-ends/08-fifteen.jpg)

Whole-line bend improved too: the typical line from 0.121 to 0.091 of a space, the worst tenth from 0.316 to 0.224. One page got worse: page 81, with red pen marks over the line ends, went from 3 lines to 4.

The eye doing this counting is the app's own tracer. What changed is the slope step and not the tracer, so before and after are judged by the same eye, and we looked at the pictures as well.

## Narrowing the blur lost

After slopes are read they are spread over the page with a blur about 1.5 staff spaces wide. Narrowing it should follow a sharp end more closely. So should carrying each line's trend a few places past its end. Both lost on the fifteen photos.

[![Totals for the old code, the chosen fix and seven alternatives. The chosen one is lowest at 21 lines and 0.224 of a space](/blog/superscanner-staff-ends/09-lost.jpg)](/blog/superscanner-staff-ends/09-lost.jpg)

- **A narrower blur.** The right end of page 72 went from 4 lines to 8, and to 17 with the line fit as well. Heights at a line's end wobble under clefs and braces, and the 1.5-space blur had been averaging that wobble over the five lines of a staff.
- **Carrying the trend past the end.** The unsure end values count twice: 32 lines.
- **A longer fit, three points either side.** 31 lines. It blurs the sharp turn again.

## A made-up page was nearly fine with the old code

The new test bends a synthetic score sharply at the gutter. It is too clean: the first space starts 12.9px low, the old code leaves 0.8px, the new one 0.3px. The threshold is 0.5px.

[![The test page before flattening, with the old code and with the new: the first space is 12.9px, 0.8px and 0.3px off](/blog/superscanner-staff-ends/10-test.jpg)](/blog/superscanner-staff-ends/10-test.jpg)

What was a whole staff space on a real photo is 0.8px on a drawn one, so the fix was chosen on the fifteen photos. It also explains why this went unseen. A round is kept when whole-line bend improves: the median line and the worst tenth. A few spaces at the end barely move either number. On page 75 only 9 of 56 lines had a curled end.

## Where it stands: not all of it is gone

The upper staff of page 75's first system still has 0.40 of a space at its end, down from 1.06.

[![Page 75's first system now, and the left end of page 81 before and now. A little of the curl is left at the upper staff](/blog/superscanner-staff-ends/11-left.jpg)](/blog/superscanner-staff-ends/11-left.jpg)

The remaining limit is the blur: an end that turns faster than 1.5 spaces is under-corrected. Narrowing it needs more trustworthy heights at the line ends first, which means reading where a line runs under a clef. The fifteen photos stay as a test set, and the end count is now read alongside the whole-line numbers.
