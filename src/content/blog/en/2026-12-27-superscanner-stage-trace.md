---
title: "Six clean scans proved nothing — tracing every decision the scanner made"
date: 2026-12-27T12:59:34+09:00
app: "superscanner"
tags: ["devlog", "data"]
summary: "Our sheet-music scanner flattened six pages of Chopin perfectly. Dumping what each step measured and why it passed showed those six were the very photos the thresholds were set on. Next to a different score, four thresholds turned out to have little room."
---

SuperScanner takes a photo of a page or a score and makes it look scanned. Six pages of Chopin études all came out well. That alone says nothing about any other score, so we pulled out every decision the pipeline made on each photo.

## The pipeline is a chain of "keep it only if it measures better"

A photo goes through five steps: find the page's corners, undo perspective, decide whether it is sheet music, level the staff lines and stand the stems upright (up to twice), then filter out shadows. Every flattening step is applied, measured again, and kept only if the page got straighter.

We left the decision logic alone and only made it write out the pictures between steps, then drew what the tracer took for staff lines and stems.

![Before: every traced staff line is red, wandering more than a space and a half](/blog/superscanner-stage-trace/trace-before.png)

![After two rounds: the lines are green. The magenta strokes at the left edge are braces, not stems](/blog/superscanner-stage-trace/trace-after.png)

The most bent system, cut out. The blue line is level.

![One system before flattening, climbing above the guide to the right](/blog/superscanner-stage-trace/staff-before.png)

![The same system after, parallel to the guide](/blog/superscanner-stage-trace/staff-after.png)

All six photos took the same path. Of 24 keep-or-drop decisions, 23 were kept.

## The six photos were the ones the thresholds were tuned on

A file comparison showed these six were byte-identical to six of the eight real photos used to set the thresholds. One book, one lamp, one phone: closer to one sample than six.

So we ran a score the tuning never saw (one scan of a string quintet, bent five ways) through the same trace, and compared **how much room each decision had**, not whether it passed.

| Decision | Threshold | Six Chopin pages | Other score |
|---|---|---|---|
| Staff line thickness ÷ staff space (is it a score) | at most 0.39 | 0.17–0.19 | 0.33–0.35 |
| First levelling: how much the bend shrank | over 5% better | 7–13× | 20–30× |
| Second upright pass: lean improved | over 5% | 6–9%, one dropped | kept on 2 of 4 |
| Staff space size | enlarged below 14px | exactly 14px | 9px, enlarged |

## Room left says more than the pass

Levelling is solid: the gain is so large that the threshold could sit anywhere, on unseen pages too.

The other three are different. The score test at 0.39 has plenty of room for Chopin and almost none for the other print, so a slightly heavier engraving could be taken for text. The 5% on the second upright pass sits right where this book's results split. And the tracer's reference size makes this book's staff space exactly 14px, a sign its pixel-level numbers were shaped at that size.

The pictures also showed what numbers hid: braces and clefs counted as stems, and one curve that is not a staff line traced as one.

## The page was not found by our own code

The corners came from Apple's Vision document detection. Our own detector, on the same photos, was off on all six and tangled on two, taking the facing page as part of the sheet.

![Green is Vision, orange is our own detector, which took the facing page and the desk for paper](/blog/superscanner-stage-trace/page-finders.png)

Android uses only our detector. "All six came out well" was true on iOS only.

## Paths not taken were not tested

All six are black print, so the faint-print adjustment never moved. The show-through switch changed almost nothing. The text path and a Vision failure never ran.

The other score has limits too: it is one scan, bent in software. The next job is not to move thresholds. It is to collect photos from other books under other light, read this table again on them, and only then touch the numbers.
