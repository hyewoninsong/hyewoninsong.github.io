---
title: "Finding the fold of an open book — one line that never breaks from top to bottom"
date: 2026-12-31T20:44:48+09:00
app: "superscanner"
tags: ["devlog", "image-processing"]
summary: "Scanning one page of an open book, the outline went around both. A mask of the paper cannot tell two pages apart, so the scanner now finds the fold in the photo and cuts the mask there. Each step, in pictures."
---

Point the scanner at one page of an open book and the outline used to go around both. On iOS it now finds the fold first and keeps the page the middle of the screen is on.

[![Two views of an open textbook, one page centred in each. The blue outline spans both pages every time](/blog/superscanner-book-fold/before-both-pages.png)](/blog/superscanner-book-fold/before-both-pages.png)

These frames are rebuilt from screenshots, with buttons removed and names and faces blurred.

## Yesterday's check did the widening

Apple Vision returns four corners and a mask of page pixels. [The check added yesterday](/en/blog/2026-12-30-superscanner-vision-mask-check/) redraws the corners around the mask when they keep less than 90% of it.

[![Left: the green mask covers both pages and the orange corners hold only the left one. Right: the check widened them to both](/blog/superscanner-book-fold/mask-holds-two-pages.png)](/blog/superscanner-book-fold/mask-holds-two-pages.png)

The orange corners are right: one page. But the facing page is paper too, so the mask holds both, one page is only 62% of it, and the check read that as a page cut off. Turning the check off does not help, because Vision's own corners often ran diagonally across both pages here. What was missing is the line between them.

## 1. Turn the photo into "how suddenly does it change"

The photo is shrunk to 320 pixels on its long side, fine print is removed, and each pixel is scored by how much brightness and colour change around it.

[![The photo and its steepness map. Page edges and the fold are bright, the text is nearly gone](/blog/superscanner-book-fold/steepness-map.png)](/blog/superscanner-book-fold/steepness-map.png)

Text nearly vanishes. The shadow across the left page is faint, because shadows change slowly.

## 2. Draw a line and read along it

Bright spots are not enough: the illustrations have edges as bright as the fold. What sets the fold apart is that it **runs from top to bottom**. So lines are compared, not points.

[![Three lines on the photo and the map: blue through the page, green beside the fold, orange starting at the fold and leaning away](/blog/superscanner-book-fold/three-lines.png)](/blog/superscanner-book-fold/three-lines.png)

[![Values along the three lines. Blue spikes in a few places, green stays near 0.15 throughout, orange is high only in its first third](/blog/superscanner-book-fold/along-the-lines.png)](/blog/superscanner-book-fold/along-the-lines.png)

A line's score is the value it exceeds along 85% of its length, not its average, which a few very bright spots could win. Blue and orange score 0.003, green 0.147.

## 3. Try every line, keep the strongest

Both ends move a pixel at a time, leaning lines included. The graph shows the best score for a line starting at each position.

[![The best score at each position, below the photo. A lower peak at the left edge, the highest at the fold, a dashed line at 0.075](/blog/superscanner-book-fold/best-line.png)](/blog/superscanner-book-fold/best-line.png)

The left peak is the page's own edge and a printed frame. To keep edges out, a fold must have at least 10% of the paper on either side. The winning line here is really the edge of a sheet tucked in beside the fold. It separates the pages just as well.

## 4. Cut the mask there and keep the page in the middle

[![The mask cut at the white line: the page under the centre cross is green, the facing page grey. Right: the outline around the page that stays](/blog/superscanner-book-fold/cut-at-the-fold.png)](/blog/superscanner-book-fold/cut-at-the-fold.png)

The rest is yesterday's check, on one page instead of two. At first 6 of 20 frames still took both pages: the fold was found, but the mask also held a bag of chips below the book.

[![A frame with the bag in the mask, in red, and the outline once only the middle blob counts](/blog/superscanner-book-fold/bag-in-the-mask.png)](/blog/superscanner-book-fold/bag-in-the-mask.png)

An outline around the book alone could not reach 90% of book plus bag. Counting only the blob in the middle fixed all six.

## 0.075 is there so a single sheet is not cut in half

Every photo has a strongest line. To decide how strong a fold must be, 96 wide single sheets were made up, some with creases and half-page shadows.

[![Four made-up wide sheets: plain, lightly creased, deeply creased, half in shadow](/blog/superscanner-book-fold/one-wide-sheet.png)](/blog/superscanner-book-fold/one-wide-sheet.png)

| | Strongest line |
|---|---|
| 96 single sheets | 0.001–0.059 |
| 34 textbook frames where a fold was found | 0.126–0.159 |

The bar sits between, at 0.075. In the other 6 of the 40 textbook frames the mask held almost none of the facing page, so there was nothing to cut. Six folds of a score book with nothing tucked in measured 0.088–0.154.

[![A score book and its map. The bare fold on the right is one unbroken line](/blog/superscanner-book-fold/bare-fold.png)](/blog/superscanner-book-fold/bare-fold.png)

All six pass, without much room. In one textbook view the fold alone, without the tucked-in sheet, measures 0.0746, just under. A book pressed flat may be missed.

## Good one-page outlines went from 9 frames to 37

Each view was shaken into 20 frames. Red is before, green after.

[![Eight frames with the left page centred. Red spans both pages, green holds the left one](/blog/superscanner-book-fold/shaken-left-page.png)](/blog/superscanner-book-fold/shaken-left-page.png)

[![Eight frames with the right page centred. Red reaches the facing page or jumps; green mostly stays on the right page, a few askew](/blog/superscanner-book-fold/shaken-right-page.png)](/blog/superscanner-book-fold/shaken-right-page.png)

| View (20 frames each) | Took both pages | One page, well |
|---|---|---|
| Right page centred | 6 → 0 | 9 → 17 |
| Left page centred | 20 → 0 | 0 → 20 |

Yesterday's 160 test frames and the 96 sheets came out exactly as before.

## What lost

- **Leave well-shaped corners alone**: 16 of 20 left-page frames still took both pages.
- **Erode the mask until the pages separate**: they are joined too widely; 15–20 frames stayed wrong.
- **Use the app's own edge finder instead**: perfect on the right page, both pages in 14 of 20 on the left, and wrong on 33 of 40 frames of yesterday's workbook.
- **Set the bar from the middle of each photo**: the first version. Here the fold is in the middle, so it raised its own bar to 0.26 and failed it.

## What it cannot do yet

A book lying sideways is not handled: its horizontal fold looks like the crease in a folded upright sheet. A wide flyer with a strong vertical edge down the middle may pass for a book. Android has no page mask, so it does not have this yet. Everything was measured on a Mac, the textbook views come from two screenshots, and it has not been checked on a device.
