---
title: "84 pictures of what a scanner's thresholds actually look at — and 80 of its 112 numbers had no recorded reason"
date: 2026-12-28T08:30:34+09:00
app: "superscanner"
tags: ["devlog", "data"]
summary: "I drew every correction step of six Chopin pages onto the photos themselves: what each threshold looks for, the value it found, and the verdict. Tracing where each of the 112 tuned numbers came from, 80 turned out to have no record of why that value."
---

The correction code is full of numbers like 0.39, 0.45 and 14. To judge whether they hold for other scores, I first had to see what each one looks at in a photo. So for six pages of Chopin études I marked what every step found on the image itself and wrote the number, the measured value and the verdict into the picture.

The [previous post](/en/blog/2026-12-27-superscanner-stage-trace/) showed these six photos are the ones the thresholds were tuned on. This one looks at the numbers one by one.

## Every ratio is relative to something measured on that photo

The unit is the staff space, and it is measured per photo. Down about 200 columns, each black run plus the white run below it is a pair; the commonest pair height is the space. Here 9,511 votes landed on 14 px.

[![Page 92. Staff space: pair heights marked on a zoomed staff, and the histogram peaking at 14 px](/blog/superscanner-numbers-in-pictures/p92-03-staff-space.jpg)](/blog/superscanner-numbers-in-pictures/p92-03-staff-space.jpg)

Line thickness over space must stay under 0.39 or the page is read as text. This book measures 0.17–0.19.

There is no grouping into fives. Each line needs 3–5 neighbours at whole-space distances within four spaces. Slurs, octave lines and beams are long but have no neighbours, so they drop out (red).

[![Page 92. Chains accepted as staff lines in green, rejected ones in red](/blog/superscanner-numbers-in-pictures/p92-05-chains.jpg)](/blog/superscanner-numbers-in-pictures/p92-05-chains.jpg)

## The fourteen steps, on page 92

[![Page 92. Page finding and perspective: Vision's quad in green, the core detector's in orange, and the squared result](/blog/superscanner-numbers-in-pictures/p92-01-page-finding.jpg)](/blog/superscanner-numbers-in-pictures/p92-01-page-finding.jpg)

[![Page 92. Ink mask: the grey trace image and the pixels judged to be ink](/blog/superscanner-numbers-in-pictures/p92-02-ink.jpg)](/blog/superscanner-numbers-in-pictures/p92-02-ink.jpg)

[![Page 92. Dots where lines cross each vertical strip](/blog/superscanner-numbers-in-pictures/p92-04-strip-peaks.jpg)](/blog/superscanner-numbers-in-pictures/p92-04-strip-peaks.jpg)

Wander is a line's highest minus lowest point, in staff spaces: 1.51 for the typical line, 3.14 for the worst.

[![Page 92. The page with each line coloured by its wander, and two lines plotted](/blog/superscanner-numbers-in-pictures/p92-06-wander.jpg)](/blog/superscanner-numbers-in-pictures/p92-06-wander.jpg)

A step is kept only if the redrawn page measures more than 5% and 0.02 spaces straighter and still shows 90% of the lines. 1.51 became 0.20.

[![Page 92. The same band before and after levelling, with the keep/drop table](/blog/superscanner-numbers-in-pictures/p92-07-level.jpg)](/blog/superscanner-numbers-in-pictures/p92-07-level.jpg)

[![Page 92. Upright strokes kept with their lean, and rejected blobs](/blog/superscanner-numbers-in-pictures/p92-08-strokes.jpg)](/blog/superscanner-numbers-in-pictures/p92-08-strokes.jpg)

[![Page 92. The same stem before and after uprighting, with the keep/drop table](/blog/superscanner-numbers-in-pictures/p92-09-upright.jpg)](/blog/superscanner-numbers-in-pictures/p92-09-upright.jpg)

[![Page 92. Rounds 1 and 2 drawn as before, after and threshold bars](/blog/superscanner-numbers-in-pictures/p92-10-decisions.jpg)](/blog/superscanner-numbers-in-pictures/p92-10-decisions.jpg)

[![Page 92. The correction map over the perspective-only page, and the flattened result](/blog/superscanner-numbers-in-pictures/p92-11-warp-map.jpg)](/blog/superscanner-numbers-in-pictures/p92-11-warp-map.jpg)

[![Page 92. Flattened page, paper-level map, and the evened result](/blog/superscanner-numbers-in-pictures/p92-12-paper.jpg)](/blog/superscanner-numbers-in-pictures/p92-12-paper.jpg)

[![Page 92. Black-and-white: brightness histogram with both cuts, and removed specks](/blog/superscanner-numbers-in-pictures/p92-13-black-white.jpg)](/blog/superscanner-numbers-in-pictures/p92-13-black-white.jpg)

[![Page 92. The clean switch: strokes kept and faint marks removed](/blog/superscanner-numbers-in-pictures/p92-14-clean.jpg)](/blog/superscanner-numbers-in-pictures/p92-14-clean.jpg)

## What only showed up once drawn

- **A treble clef was counted as a stem**, leaning +0.115. A later step drops strokes that lean unlike their neighbours, but it only compares when four strokes are nearby. This one had too few, so it was not dropped and went into the correction. I first wrote that the step caught it; measured, two strokes in three had too few neighbours and passed unchecked. The core now compares those against the whole page.
- **10–24 line candidates are rejected per page**, by the neighbour rule, not by the thickness cut. Real text measures 0.28–0.30 and passes the 0.39 cut.
- **Six photos never exercised several thresholds.** The staff space was 14 px on all six, so the enlarge step never ran; print level was 1.00 on all six.

## 80 of 112 numbers have no recorded reason

| Basis | Count |
|---|---|
| Follows from notation or physics | 10 |
| Tried on photos, recorded | 7 |
| Changed after a photo broke it, recorded | 9 |
| Tuned on synthetic images only | 3 |
| Standard technique | 3 |
| No record | 80 |

Most of the 80 were carried over from a prototype script. That does not make them wrong; it means nobody can say yet whether they are overfit.

## The six pages in one table

Each page has fourteen pictures in step order; click one to open it large. The table under each picture says what every number looks for, the value on that page and the verdict. The marks come from a copy of the core with dump code added; the decision logic was not touched. Collected per page:

| Page | Staff space | Line thickness ÷ space (limit 0.39) | Staff lines (5 or more) | Length covered (2.5 or more) | Typical line's wander (spaces), start → end |
|---|---|---|---|---|---|
| 92 | 14px | 0.167 | 55 | 43.7 | 1.51 → 0.09 |
| 91 | 14px | 0.182 | 57 | 43.4 | 1.11 → 0.07 |
| 90 | 14px | 0.190 | 58 | 45.4 | 1.38 → 0.08 |
| 89 | 14px | 0.180 | 59 | 50.3 | 2.80 → 0.10 |
| 88 | 14px | 0.181 | 71 | 56.2 | 1.07 → 0.10 |
| 87 | 14px | 0.166 | 54 | 43.6 | 1.46 → 0.07 |

| Page | Vertical strokes (30 or more) | Mean lean | Print level | Specks removed | Verdicts |
|---|---|---|---|---|---|
| 92 | 134 | 0.0149 | 1.00 | 65 | Round 1 level kept, round 1 upright kept, round 2 level kept, round 2 upright kept |
| 91 | 99 | 0.0172 | 1.00 | 16 | Round 1 level kept, round 1 upright kept, round 2 level kept, round 2 upright kept |
| 90 | 143 | 0.0206 | 1.00 | 35 | Round 1 level kept, round 1 upright kept, round 2 level kept, round 2 upright kept |
| 89 | 179 | 0.0208 | 1.00 | 30 | Round 1 level kept, round 1 upright kept, round 2 level kept, round 2 upright kept |
| 88 | 160 | 0.0159 | 1.00 | 46 | Round 1 level kept, round 1 upright kept, round 2 level kept, **round 2 upright dropped** |
| 87 | 117 | 0.0182 | 1.00 | 19 | Round 1 level kept, round 1 upright kept, round 2 level kept, round 2 upright kept |

About half of the "specks removed" were not dust but the dots of an 8va line. That was found after these figures were drawn, and the filter now keeps blobs that are black inside: [half of what was removed as dust was a dotted line](/en/blog/2026-12-28-superscanner-bw-specks/). The figure 13s below show the filter before that fix.

All six are the same book under the same light. The staff space is 14px and the print level 1.00 on every page, so these photos cannot test the thresholds on those two numbers.

## The other five pages

Page 88 is the only one where a step (round-2 uprighting) was dropped.

### Page 91

[![Page 91. Page finding and perspective: Vision's quad in green, the core detector's in orange, and the squared result](/blog/superscanner-numbers-in-pictures/p91-01-page-finding.jpg)](/blog/superscanner-numbers-in-pictures/p91-01-page-finding.jpg)

[![Page 91. Ink mask: the grey trace image and the pixels judged to be ink](/blog/superscanner-numbers-in-pictures/p91-02-ink.jpg)](/blog/superscanner-numbers-in-pictures/p91-02-ink.jpg)

[![Page 91. Staff space: pair heights marked on a zoomed staff, and the histogram peaking at 14 px](/blog/superscanner-numbers-in-pictures/p91-03-staff-space.jpg)](/blog/superscanner-numbers-in-pictures/p91-03-staff-space.jpg)

[![Page 91. Dots where lines cross each vertical strip](/blog/superscanner-numbers-in-pictures/p91-04-strip-peaks.jpg)](/blog/superscanner-numbers-in-pictures/p91-04-strip-peaks.jpg)

[![Page 91. Chains accepted as staff lines in green, rejected ones in red](/blog/superscanner-numbers-in-pictures/p91-05-chains.jpg)](/blog/superscanner-numbers-in-pictures/p91-05-chains.jpg)

[![Page 91. The page with each line coloured by its wander, and two lines plotted](/blog/superscanner-numbers-in-pictures/p91-06-wander.jpg)](/blog/superscanner-numbers-in-pictures/p91-06-wander.jpg)

[![Page 91. The same band before and after levelling, with the keep/drop table](/blog/superscanner-numbers-in-pictures/p91-07-level.jpg)](/blog/superscanner-numbers-in-pictures/p91-07-level.jpg)

[![Page 91. Upright strokes kept with their lean, and rejected blobs](/blog/superscanner-numbers-in-pictures/p91-08-strokes.jpg)](/blog/superscanner-numbers-in-pictures/p91-08-strokes.jpg)

[![Page 91. The same stem before and after uprighting, with the keep/drop table](/blog/superscanner-numbers-in-pictures/p91-09-upright.jpg)](/blog/superscanner-numbers-in-pictures/p91-09-upright.jpg)

[![Page 91. Rounds 1 and 2 drawn as before, after and threshold bars](/blog/superscanner-numbers-in-pictures/p91-10-decisions.jpg)](/blog/superscanner-numbers-in-pictures/p91-10-decisions.jpg)

[![Page 91. The correction map over the perspective-only page, and the flattened result](/blog/superscanner-numbers-in-pictures/p91-11-warp-map.jpg)](/blog/superscanner-numbers-in-pictures/p91-11-warp-map.jpg)

[![Page 91. Flattened page, paper-level map, and the evened result](/blog/superscanner-numbers-in-pictures/p91-12-paper.jpg)](/blog/superscanner-numbers-in-pictures/p91-12-paper.jpg)

[![Page 91. Black-and-white: brightness histogram with both cuts, and removed specks](/blog/superscanner-numbers-in-pictures/p91-13-black-white.jpg)](/blog/superscanner-numbers-in-pictures/p91-13-black-white.jpg)

[![Page 91. The clean switch: strokes kept and faint marks removed](/blog/superscanner-numbers-in-pictures/p91-14-clean.jpg)](/blog/superscanner-numbers-in-pictures/p91-14-clean.jpg)

### Page 90

[![Page 90. Page finding and perspective: Vision's quad in green, the core detector's in orange, and the squared result](/blog/superscanner-numbers-in-pictures/p90-01-page-finding.jpg)](/blog/superscanner-numbers-in-pictures/p90-01-page-finding.jpg)

[![Page 90. Ink mask: the grey trace image and the pixels judged to be ink](/blog/superscanner-numbers-in-pictures/p90-02-ink.jpg)](/blog/superscanner-numbers-in-pictures/p90-02-ink.jpg)

[![Page 90. Staff space: pair heights marked on a zoomed staff, and the histogram peaking at 14 px](/blog/superscanner-numbers-in-pictures/p90-03-staff-space.jpg)](/blog/superscanner-numbers-in-pictures/p90-03-staff-space.jpg)

[![Page 90. Dots where lines cross each vertical strip](/blog/superscanner-numbers-in-pictures/p90-04-strip-peaks.jpg)](/blog/superscanner-numbers-in-pictures/p90-04-strip-peaks.jpg)

[![Page 90. Chains accepted as staff lines in green, rejected ones in red](/blog/superscanner-numbers-in-pictures/p90-05-chains.jpg)](/blog/superscanner-numbers-in-pictures/p90-05-chains.jpg)

[![Page 90. The page with each line coloured by its wander, and two lines plotted](/blog/superscanner-numbers-in-pictures/p90-06-wander.jpg)](/blog/superscanner-numbers-in-pictures/p90-06-wander.jpg)

[![Page 90. The same band before and after levelling, with the keep/drop table](/blog/superscanner-numbers-in-pictures/p90-07-level.jpg)](/blog/superscanner-numbers-in-pictures/p90-07-level.jpg)

[![Page 90. Upright strokes kept with their lean, and rejected blobs](/blog/superscanner-numbers-in-pictures/p90-08-strokes.jpg)](/blog/superscanner-numbers-in-pictures/p90-08-strokes.jpg)

[![Page 90. The same stem before and after uprighting, with the keep/drop table](/blog/superscanner-numbers-in-pictures/p90-09-upright.jpg)](/blog/superscanner-numbers-in-pictures/p90-09-upright.jpg)

[![Page 90. Rounds 1 and 2 drawn as before, after and threshold bars](/blog/superscanner-numbers-in-pictures/p90-10-decisions.jpg)](/blog/superscanner-numbers-in-pictures/p90-10-decisions.jpg)

[![Page 90. The correction map over the perspective-only page, and the flattened result](/blog/superscanner-numbers-in-pictures/p90-11-warp-map.jpg)](/blog/superscanner-numbers-in-pictures/p90-11-warp-map.jpg)

[![Page 90. Flattened page, paper-level map, and the evened result](/blog/superscanner-numbers-in-pictures/p90-12-paper.jpg)](/blog/superscanner-numbers-in-pictures/p90-12-paper.jpg)

[![Page 90. Black-and-white: brightness histogram with both cuts, and removed specks](/blog/superscanner-numbers-in-pictures/p90-13-black-white.jpg)](/blog/superscanner-numbers-in-pictures/p90-13-black-white.jpg)

[![Page 90. The clean switch: strokes kept and faint marks removed](/blog/superscanner-numbers-in-pictures/p90-14-clean.jpg)](/blog/superscanner-numbers-in-pictures/p90-14-clean.jpg)

### Page 89

[![Page 89. Page finding and perspective: Vision's quad in green, the core detector's in orange, and the squared result](/blog/superscanner-numbers-in-pictures/p89-01-page-finding.jpg)](/blog/superscanner-numbers-in-pictures/p89-01-page-finding.jpg)

[![Page 89. Ink mask: the grey trace image and the pixels judged to be ink](/blog/superscanner-numbers-in-pictures/p89-02-ink.jpg)](/blog/superscanner-numbers-in-pictures/p89-02-ink.jpg)

[![Page 89. Staff space: pair heights marked on a zoomed staff, and the histogram peaking at 14 px](/blog/superscanner-numbers-in-pictures/p89-03-staff-space.jpg)](/blog/superscanner-numbers-in-pictures/p89-03-staff-space.jpg)

[![Page 89. Dots where lines cross each vertical strip](/blog/superscanner-numbers-in-pictures/p89-04-strip-peaks.jpg)](/blog/superscanner-numbers-in-pictures/p89-04-strip-peaks.jpg)

[![Page 89. Chains accepted as staff lines in green, rejected ones in red](/blog/superscanner-numbers-in-pictures/p89-05-chains.jpg)](/blog/superscanner-numbers-in-pictures/p89-05-chains.jpg)

[![Page 89. The page with each line coloured by its wander, and two lines plotted](/blog/superscanner-numbers-in-pictures/p89-06-wander.jpg)](/blog/superscanner-numbers-in-pictures/p89-06-wander.jpg)

[![Page 89. The same band before and after levelling, with the keep/drop table](/blog/superscanner-numbers-in-pictures/p89-07-level.jpg)](/blog/superscanner-numbers-in-pictures/p89-07-level.jpg)

[![Page 89. Upright strokes kept with their lean, and rejected blobs](/blog/superscanner-numbers-in-pictures/p89-08-strokes.jpg)](/blog/superscanner-numbers-in-pictures/p89-08-strokes.jpg)

[![Page 89. The same stem before and after uprighting, with the keep/drop table](/blog/superscanner-numbers-in-pictures/p89-09-upright.jpg)](/blog/superscanner-numbers-in-pictures/p89-09-upright.jpg)

[![Page 89. Rounds 1 and 2 drawn as before, after and threshold bars](/blog/superscanner-numbers-in-pictures/p89-10-decisions.jpg)](/blog/superscanner-numbers-in-pictures/p89-10-decisions.jpg)

[![Page 89. The correction map over the perspective-only page, and the flattened result](/blog/superscanner-numbers-in-pictures/p89-11-warp-map.jpg)](/blog/superscanner-numbers-in-pictures/p89-11-warp-map.jpg)

[![Page 89. Flattened page, paper-level map, and the evened result](/blog/superscanner-numbers-in-pictures/p89-12-paper.jpg)](/blog/superscanner-numbers-in-pictures/p89-12-paper.jpg)

[![Page 89. Black-and-white: brightness histogram with both cuts, and removed specks](/blog/superscanner-numbers-in-pictures/p89-13-black-white.jpg)](/blog/superscanner-numbers-in-pictures/p89-13-black-white.jpg)

[![Page 89. The clean switch: strokes kept and faint marks removed](/blog/superscanner-numbers-in-pictures/p89-14-clean.jpg)](/blog/superscanner-numbers-in-pictures/p89-14-clean.jpg)

### Page 88

[![Page 88. Page finding and perspective: Vision's quad in green, the core detector's in orange, and the squared result](/blog/superscanner-numbers-in-pictures/p88-01-page-finding.jpg)](/blog/superscanner-numbers-in-pictures/p88-01-page-finding.jpg)

[![Page 88. Ink mask: the grey trace image and the pixels judged to be ink](/blog/superscanner-numbers-in-pictures/p88-02-ink.jpg)](/blog/superscanner-numbers-in-pictures/p88-02-ink.jpg)

[![Page 88. Staff space: pair heights marked on a zoomed staff, and the histogram peaking at 14 px](/blog/superscanner-numbers-in-pictures/p88-03-staff-space.jpg)](/blog/superscanner-numbers-in-pictures/p88-03-staff-space.jpg)

[![Page 88. Dots where lines cross each vertical strip](/blog/superscanner-numbers-in-pictures/p88-04-strip-peaks.jpg)](/blog/superscanner-numbers-in-pictures/p88-04-strip-peaks.jpg)

[![Page 88. Chains accepted as staff lines in green, rejected ones in red](/blog/superscanner-numbers-in-pictures/p88-05-chains.jpg)](/blog/superscanner-numbers-in-pictures/p88-05-chains.jpg)

[![Page 88. The page with each line coloured by its wander, and two lines plotted](/blog/superscanner-numbers-in-pictures/p88-06-wander.jpg)](/blog/superscanner-numbers-in-pictures/p88-06-wander.jpg)

[![Page 88. The same band before and after levelling, with the keep/drop table](/blog/superscanner-numbers-in-pictures/p88-07-level.jpg)](/blog/superscanner-numbers-in-pictures/p88-07-level.jpg)

[![Page 88. Upright strokes kept with their lean, and rejected blobs](/blog/superscanner-numbers-in-pictures/p88-08-strokes.jpg)](/blog/superscanner-numbers-in-pictures/p88-08-strokes.jpg)

[![Page 88. The same stem before and after uprighting, with the keep/drop table](/blog/superscanner-numbers-in-pictures/p88-09-upright.jpg)](/blog/superscanner-numbers-in-pictures/p88-09-upright.jpg)

[![Page 88. Rounds 1 and 2 drawn as before, after and threshold bars](/blog/superscanner-numbers-in-pictures/p88-10-decisions.jpg)](/blog/superscanner-numbers-in-pictures/p88-10-decisions.jpg)

[![Page 88. The correction map over the perspective-only page, and the flattened result](/blog/superscanner-numbers-in-pictures/p88-11-warp-map.jpg)](/blog/superscanner-numbers-in-pictures/p88-11-warp-map.jpg)

[![Page 88. Flattened page, paper-level map, and the evened result](/blog/superscanner-numbers-in-pictures/p88-12-paper.jpg)](/blog/superscanner-numbers-in-pictures/p88-12-paper.jpg)

[![Page 88. Black-and-white: brightness histogram with both cuts, and removed specks](/blog/superscanner-numbers-in-pictures/p88-13-black-white.jpg)](/blog/superscanner-numbers-in-pictures/p88-13-black-white.jpg)

[![Page 88. The clean switch: strokes kept and faint marks removed](/blog/superscanner-numbers-in-pictures/p88-14-clean.jpg)](/blog/superscanner-numbers-in-pictures/p88-14-clean.jpg)

### Page 87

[![Page 87. Page finding and perspective: Vision's quad in green, the core detector's in orange, and the squared result](/blog/superscanner-numbers-in-pictures/p87-01-page-finding.jpg)](/blog/superscanner-numbers-in-pictures/p87-01-page-finding.jpg)

[![Page 87. Ink mask: the grey trace image and the pixels judged to be ink](/blog/superscanner-numbers-in-pictures/p87-02-ink.jpg)](/blog/superscanner-numbers-in-pictures/p87-02-ink.jpg)

[![Page 87. Staff space: pair heights marked on a zoomed staff, and the histogram peaking at 14 px](/blog/superscanner-numbers-in-pictures/p87-03-staff-space.jpg)](/blog/superscanner-numbers-in-pictures/p87-03-staff-space.jpg)

[![Page 87. Dots where lines cross each vertical strip](/blog/superscanner-numbers-in-pictures/p87-04-strip-peaks.jpg)](/blog/superscanner-numbers-in-pictures/p87-04-strip-peaks.jpg)

[![Page 87. Chains accepted as staff lines in green, rejected ones in red](/blog/superscanner-numbers-in-pictures/p87-05-chains.jpg)](/blog/superscanner-numbers-in-pictures/p87-05-chains.jpg)

[![Page 87. The page with each line coloured by its wander, and two lines plotted](/blog/superscanner-numbers-in-pictures/p87-06-wander.jpg)](/blog/superscanner-numbers-in-pictures/p87-06-wander.jpg)

[![Page 87. The same band before and after levelling, with the keep/drop table](/blog/superscanner-numbers-in-pictures/p87-07-level.jpg)](/blog/superscanner-numbers-in-pictures/p87-07-level.jpg)

[![Page 87. Upright strokes kept with their lean, and rejected blobs](/blog/superscanner-numbers-in-pictures/p87-08-strokes.jpg)](/blog/superscanner-numbers-in-pictures/p87-08-strokes.jpg)

[![Page 87. The same stem before and after uprighting, with the keep/drop table](/blog/superscanner-numbers-in-pictures/p87-09-upright.jpg)](/blog/superscanner-numbers-in-pictures/p87-09-upright.jpg)

[![Page 87. Rounds 1 and 2 drawn as before, after and threshold bars](/blog/superscanner-numbers-in-pictures/p87-10-decisions.jpg)](/blog/superscanner-numbers-in-pictures/p87-10-decisions.jpg)

[![Page 87. The correction map over the perspective-only page, and the flattened result](/blog/superscanner-numbers-in-pictures/p87-11-warp-map.jpg)](/blog/superscanner-numbers-in-pictures/p87-11-warp-map.jpg)

[![Page 87. Flattened page, paper-level map, and the evened result](/blog/superscanner-numbers-in-pictures/p87-12-paper.jpg)](/blog/superscanner-numbers-in-pictures/p87-12-paper.jpg)

[![Page 87. Black-and-white: brightness histogram with both cuts, and removed specks](/blog/superscanner-numbers-in-pictures/p87-13-black-white.jpg)](/blog/superscanner-numbers-in-pictures/p87-13-black-white.jpg)

[![Page 87. The clean switch: strokes kept and faint marks removed](/blog/superscanner-numbers-in-pictures/p87-14-clean.jpg)](/blog/superscanner-numbers-in-pictures/p87-14-clean.jpg)

## Where it stands

No code has changed. Next is a sweep: one score at varying size, blur and line weight, to find where each decision flips.
