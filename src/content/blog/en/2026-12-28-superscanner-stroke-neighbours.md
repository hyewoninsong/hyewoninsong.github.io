---
title: "The outlier check skipped 64% of the strokes — why a treble clef kept counting as a note stem"
date: 2026-12-28T20:43:00+09:00
app: "superscanner"
tags: ["devlog", "data"]
summary: "A sheet-music scanner measures a page's sideways lean from note stems, and a treble clef's stroke slips in as one. I had written that a later check removes it. Counted, that check never ran for 64% of the strokes. What was fixed, what the before and after measure, and what still gets through, in 14 pictures."
---

The scanner straightens photographed sheet music, and to measure how far a page leans sideways it collects note stems and bar lines. In an [earlier post](/en/blog/2026-12-28-superscanner-numbers-in-pictures/) I noted that a treble clef's stroke gets counted as a stem, and wrote that a later outlier filter hid it. I counted how often that filter actually runs: for 64% of the strokes it does not. The sentence was wrong, and the code is fixed.

## Thin and straight is enough, even when slanted

The stem finder accepts dark blobs that are taller than three staff spaces, thin, and straight. "Straight" is measured against the blob's own fitted line, not against vertical. A slanted stroke passes as long as it is straight: the middle stroke of a treble clef, or half of a brace.

[![Treble clef strokes on pages 91 and 92 accepted as stems leaning +0.104 and +0.115, next to a real stem at 0.000](/blog/superscanner-stroke-neighbours/01-what-passes.jpg)](/blog/superscanner-stroke-neighbours/01-what-passes.jpg)

The lean limit is 0.12, kept loose so that stems really leaning near the book's spine survive. +0.115 fits under it.

## The neighbour check needed four strokes nearby

A second check compares each stroke's lean with the strokes around it (a 3×3 block of cells, each six staff spaces wide) and drops the odd one out. It had a condition: with fewer than four strokes in the block, it compares nothing and keeps the stroke.

[![Part of page 91. The block around the clef at the left edge holds fewer than four strokes and is not compared; the dense block of notes is](/blog/superscanner-stroke-neighbours/02-neighbourhood.jpg)](/blog/superscanner-stroke-neighbours/02-neighbourhood.jpg)

Dense passages get compared. The left edge, where the clefs are, is sparse. The check was off exactly where it was needed.

[![Page 91 with compared strokes in blue (35) and uncompared in orange (70), and the uncompared share for all 11 pictures: 64% overall](/blog/superscanner-stroke-neighbours/03-unchecked.jpg)](/blog/superscanner-stroke-neighbours/03-unchecked.jpg)

Across 11 pictures (six Chopin pages, plus a different score bent five ways), 1,202 of 1,886 strokes had too few neighbours: 64%, between 41% and 76% per page. The check dropped 20 strokes in total, one of 105 on page 91.

## The verdict was reading unfiltered strokes

Every correction step is kept only if the page measures better afterwards. For stems that means the mean lean must fall by 5%. But the neighbour check lived only inside the code that builds the correction map. The verdict averaged every stroke, including the ones the map ignored.

[![Before: the verdict read 105 strokes and the map 104. After: both read the same 93](/blog/superscanner-stroke-neighbours/07-who-reads.jpg)](/blog/superscanner-stroke-neighbours/07-who-reads.jpg)

## Sparse strokes are now compared against the whole page

Two changes. The neighbour check moved to where strokes are found, so verdict and map read the same list. And a stroke with fewer than four neighbours is compared against all strokes on the page, with the same tolerance.

[![Strokes of six pages laid out by lean. Most cluster near zero; the newly dropped red dots sit near ±0.06 and +0.10](/blog/superscanner-stroke-neighbours/04-leans.jpg)](/blog/superscanner-stroke-neighbours/04-leans.jpg)

[![Page 91. Red boxes mark the 12 newly dropped strokes: three treble clefs, five brace halves, four fragments](/blog/superscanner-stroke-neighbours/05-left-out-p91.jpg)](/blog/superscanner-stroke-neighbours/05-left-out-p91.jpg)

[![Dropped strokes on all six Chopin pages: 42 of 59 are at the left edge](/blog/superscanner-stroke-neighbours/06-six-pages.jpg)](/blog/superscanner-stroke-neighbours/06-six-pages.jpg)

## Why the whole page, not something else

I built three variants and ran them on the same 11 pictures.

- **Only moving the check.** Most strokes still lack neighbours, so nothing more is dropped.
- **Widening the block until four are found.** It sounded right for crumpled paper, where lean varies by place. Measured, the mean was the same as before the fix.
- **Comparing against the whole page.** Mean lean 0.134 → 0.126°, worst tenth 0.349 → 0.316°. Chosen.

[![Mean results of the four variants. Only the whole-page variant lowers the lean](/blog/superscanner-stroke-neighbours/10-variants.jpg)](/blog/superscanner-stroke-neighbours/10-variants.jpg)

Lowering the 0.12 limit was ruled out: it would drop genuinely leaning stems near the spine. Excluding the first few spaces of each staff would fit this one book's layout.

## Slightly better, but not provably

[![The core's own lean and verdict for 11 pictures, before and after. Five of 22 verdicts changed](/blog/superscanner-stroke-neighbours/08-core-numbers.jpg)](/blog/superscanner-stroke-neighbours/08-core-numbers.jpg)

The core's numbers are the core's own eyes, so the results were scored again by a tracer that shares no code with it.

[![Before and after lean for 11 pictures: six improved, two unchanged, three worse](/blog/superscanner-stroke-neighbours/09-other-eyes.jpg)](/blog/superscanner-stroke-neighbours/09-other-eyes.jpg)

Six pictures improved, two are identical, three got worse. The score itself wobbles by about 0.03° between runs with identical verdicts, and the paired difference is -0.0075 ± 0.005°. That is not enough to claim an improvement. What is certain is structural: the strokes that should go are gone, and verdict and map agree on what they read.

[![How far the output moved sideways on four pictures. Whole rows move together](/blog/superscanner-stroke-neighbours/11-moved.jpg)](/blog/superscanner-stroke-neighbours/11-moved.jpg)

Typical movement is 0–2.4px, the top 5% is 2–12px, and the largest is 20px at the spine edge of the strongly curled page.

[![Before in red and after in cyan, overlaid. Notes and letters split sideways; staff lines do not](/blog/superscanner-stroke-neighbours/13-overlay.jpg)](/blog/superscanner-stroke-neighbours/13-overlay.jpg)

## Drawing the pictures caught two of my own claims

I had written the decision record after looking closely at three pictures. Drawing all 11 showed two errors in it. "60–71% of strokes lack neighbours" was the range of those three; over 11 it is 41–76%. And I had explained the crumpled sheet's worse score by saying real stems get dropped where lean varies by place, without ever cropping the spot.

[![The crumpled sheet. Of the newly dropped strokes, one is a piece of a slur and one a stem read as slanted because its note head is attached](/blog/superscanner-stroke-neighbours/12-crumple.jpg)](/blog/superscanner-stroke-neighbours/12-crumple.jpg)

The two newly dropped strokes were a slur fragment and a stem fused with its note head. No upright stem was dropped. On a page with uneven lean the tolerance widens by itself (±0.053 here, about ±0.03 on the Chopin pages).

## 25 still get through

The dropped strokes were all correct. Drawing the kept ones showed the same kind still sitting beside them.

[![Left edge of page 88. A treble clef stroke (+0.095) and brace halves (+0.087, -0.080) remain. Table: of 66 strokes leaning more than 0.06, 55 remained before and 25 remain now](/blog/superscanner-stroke-neighbours/14-still-through.jpg)](/blog/superscanner-stroke-neighbours/14-still-through.jpg)

A printed stem does not lean 0.06. Six Chopin pages have 66 strokes that do: 55 survived before the fix, 25 survive now, all at the left edge. Where two brace halves, a clef, a bar line and key-signature strokes sit together, they add up to four neighbours of each other. They are then compared among themselves, their leans are scattered, the tolerance widens, and all of them stay.

## Where it stands

The rule stays as fixed. The next candidate is to also require the whole-page tolerance even when four neighbours exist, and it goes in only after it is measured. Three checks came out of this: count how often a "too little data, let it pass" branch is taken on real photos; after changing a filter, draw what it keeps, not only what it drops; and write next to every number how many pictures it came from.
