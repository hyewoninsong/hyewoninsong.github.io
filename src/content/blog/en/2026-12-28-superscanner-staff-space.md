---
title: "Sheet music or text? The scanner decides by line thickness — one stage in pictures, and one step moved"
date: 2026-12-28T12:26:28+09:00
app: "superscanner"
tags: ["devlog", "image-processing"]
summary: "Before it flattens a score, the scanner measures how many pixels one staff space is and decides whether the page is music at all. We drew where it looks, why the cut is 0.39 and the floor 14px, on real photos. On the way we found small staves being rejected before the step that enlarges them, and fixed the order."
---

Almost every number SuperScanner uses to flatten a bent score is written as a multiple of one staff space. So the first job is to measure that space in pixels, and while it is at it, decide whether the page is music or text. Three questions came in about this stage: where the scanning column goes, whether a single 0.39 can tell music from text, and whether 14px and its cap should be fixed numbers. Here are the answers on real photos, and the ordering bug they turned up.

## There are 209 columns, not one

The scanner walks down a column every 1/200 of the width. On this page of Chopin's études the working picture is 1707×2400, which makes 209 columns.

[![Left: the page with 209 blue columns. Right: a staff enlarged, with each black run plus the white run below it marked as a pair](/blog/superscanner-staff-space/columns.png)](/blog/superscanner-staff-space/columns.png)

Down each column, a black run and the white run under it make a pair, and the pair's height is counted. From one staff line to the next is one pair, so a column crossing a staff gives four pairs of the same height (green). Note heads, accidentals and beams give other heights (red).

All columns vote into one table. This page produced 11,683 pairs, 47% of them at 13–15px.

[![The top two systems of the page and the votes cast by each of the 209 columns](/blog/superscanner-staff-space/votes-per-column.png)](/blog/superscanner-staff-space/votes-per-column.png)

Each column casts about 26 votes for 13–15px, whether it runs through crowded notes or sparse ones. Only the 19 columns in the margins cast none. A badly placed column cannot spoil the count.

What remains is that the page has one table. Two staff sizes on one page, or a page that is half text, are decided by whichever has more votes. We have not measured those yet.

## 0.39 does not filter text

The mean black run of the winning pairs is the line thickness. If thickness divided by pitch is above 0.39, the page is taken for text.

[![Four pictures measured the same way: a Chopin page, a string quintet score, printed text, and the synthetic text rows from the tests](/blog/superscanner-staff-space/score-vs-text.png)](/blog/superscanner-staff-space/score-vs-text.png)

| Picture | Pitch | Line | Line ÷ pitch | Verdict |
|---|---|---|---|---|
| Chopin, page 92 (photo) | 13.8px | 2.4px | 0.18 | pass |
| String quintet score (scan) | 14.0px | 4.1px | 0.29 | pass |
| Printed text, 40pt | 10.0px | 3.2px | 0.32 | pass |
| Synthetic text rows | 67.0px | 28.1px | 0.42 | fail |

Real type passes. The commonest pair in text is not line-to-line but stroke-to-stroke inside the letters, and strokes are thin. Fifteen printed pages gave 0.20–0.37; none was stopped here.

Text still does not get flattened as music, because later checks stop it: each line needs three to five neighbours a whole space away, there must be enough such lines, and the flattened page has to measure straighter. What 0.39 stops is the fourth row, thick bars at an even pitch, which those later checks let through. Raise the cut to 0.45 and the crumpled text page in the tests comes out like this:

[![A crumpled page of text rows: perspective only, flattened with the current rule (straight), and with the cut at 0.45 (read as music, rows still wave)](/blog/superscanner-staff-space/text-taken-as-score.png)](/blog/superscanner-staff-space/text-taken-as-score.png)

Flattened as text the rows end at 0.00px of waviness; read as music, 3.57px. So the cut is a guard for one case, and its two mistakes cost differently: text let through is caught later, music rejected here has no second chance.

## Small staves look thick

To see whether the expensive mistake happens, we tiled the same page inside the frame so the staves come out smaller, with the real bend and light intact.

[![The same staff at full, half and a third of the size: the space shrinks from 13.8 to 4.8px while the line stays near 1.5px](/blog/superscanner-staff-space/shrink-series.png)](/blog/superscanner-staff-space/shrink-series.png)

[![Left: line thickness stops near 1.5px as the space shrinks. Right: the ratio climbs from 0.18 to 0.32, while the ratio with one pixel taken off stays at 0.09–0.12](/blog/superscanner-staff-space/line-floor.png)](/blog/superscanner-staff-space/line-floor.png)

A line never gets thinner than about 1.5px, because the lens and the redrawing soften its edges. So the same page climbs from 0.18 to 0.32 as it shrinks. Take one pixel off the line first and the ratio stays at 0.09–0.12 at every size.

## The thickness check ran before the enlarging

The scanner already enlarges small staves: it draws the page 2400px long, measures the space, and redraws larger if the space is under 14px. But the function that measured the space also ran the thickness check, so a page over 0.39 on the first picture was rejected before it was enlarged.

[![Before: draw, measure and check thickness, enlarge, trace. After: draw, measure only, enlarge, check thickness less one pixel, trace](/blog/superscanner-staff-space/order.png)](/blog/superscanner-staff-space/order.png)

Two changes. The first look only measures. And one pixel of blur comes off the line before it is compared with 0.39, which loosens the check for small staves only (0.49 at a 10px space, 0.41 at 60px) and still stops the thick bars.

[![The same spot of a score shrunk to a third: 0.40 on the first picture, 0.34 on the enlarged one](/blog/superscanner-staff-space/first-vs-grown.png)](/blog/superscanner-staff-space/first-vs-grown.png)

## Not one result picture changed

On 36 pictures (21 scores at three sizes, 15 pages of printed text), one more page is now read as music, and no output differs. That one page is a flat scan with nothing to flatten. The Chopin pages passed before as well, even at a 4.8px space. The hole was narrower than we first thought; the change closes it for thick-printed small staves rather than improving the photos we have.

## 14px is a floor, and the cap is elsewhere

Pages are enlarged up to 14px and never shrunk. The limit that bites is the size cap. When this was written the working picture was at most 4096px long, 1.7 times the first one, so a space under 8.2px on the first picture could not reach 14px. The cap now comes from memory measured on each device (2400–6144px, see [reading photos at full size](/en/blog/2026-12-28-superscanner-photo-size-device-limit/)).

[![Space on the first picture against space on the traced picture: raised to 14px from 8.2px up, short of it below](/blog/superscanner-staff-space/grow-and-cap.png)](/blog/superscanner-staff-space/grow-and-cap.png)

At the other end, a space is looked for only up to 1/8 of the picture's height. This close-up has a 38px space in a 1351px picture, a quarter of that limit, and flattens fine.

[![A close-up of two systems: perspective only, and flattened as music](/blog/superscanner-staff-space/closeup.png)](/blog/superscanner-staff-space/closeup.png)

## Where it stands

Both changes are in. Still unmeasured: real photos of text, a real photo of a thick-printed full score taken from far away, and pages that mix staff sizes or mix text with music. The next fix is there, not in the cut.
