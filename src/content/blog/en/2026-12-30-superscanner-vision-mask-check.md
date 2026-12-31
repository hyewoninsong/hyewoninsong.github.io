---
title: "Vision's page mask was right and its four corners were wrong — why the live outline cut the page diagonally"
date: 2026-12-30T13:18:59+09:00
app: "superscanner"
tags: ["devlog", "image-processing"]
summary: "Pointing the scanner at an open workbook, the live outline lost the corner at the fold and cut the page diagonally. It looked like dark and bright areas were dropping out of the page, but the mask Apple Vision returns with its corners covered the whole page. The corners are now checked against that mask. Three open segmentation models were measured on the same scene."
---

Point the scanner's camera at a workbook lying open on a white desk and the blue outline lost the bottom corner at the fold, cutting the page diagonally. On iOS the four corners from Vision are now checked against the page mask Vision returns with them, and corners that cut the page are drawn again from the mask.

## The outline threw away a third of the page

[![Two capture screens. On the left the bottom-left corner sits halfway up the side; on the right the left side bends into the page](/blog/superscanner-vision-mask-check/before-two-frames.png)](/blog/superscanner-vision-mask-check/before-two-frames.png)

Two frames of the same book, seconds apart. The first reading was brightness: the lost corner is in the shadow of the fold, and the bottom right is white paper on a white desk. "Too dark or too bright falls out of the page" fitted the picture.

The bent line on the right was a separate matter. A "Smooth" toggle drew the outline along the page's curved sides between the corners. On wrong corners it only made the mistake look more deliberate, and the crop screen after the shot is a straight quadrilateral anyway. The toggle is gone; the outline is always straight.

## The mask covered the whole page

The first corners on iOS come from `VNDetectDocumentSegmentationRequest`. Besides four corners it returns a 144×256 mask of page pixels (`globalSegmentationMask`). Only the corners had been used.

[![The same frame. Left: Vision's mask covers the whole page. Right: Vision's four corners cut it diagonally](/blog/superscanner-vision-mask-check/mask-vs-corners.png)](/blog/superscanner-vision-mask-check/mask-vs-corners.png)

Green is the mask's edge, orange the corners from the same request. The mask took both the dark fold and the bright bottom as page. The step that failed was getting four corners out of the mask: the wrong corner sits on the mask's side at the fold, at a slight bend. How Vision picks corners from its mask is not documented, so why there is unknown. Confidence was 0.74–0.78, above the 0.5 bar. That number describes the mask, not the corners.

## Redraw only when the corners keep less than 90% of the mask

| What | Where | What it does |
|---|---|---|
| Mask check | iOS, live outline and the first corners after a shot | If Vision's quadrilateral keeps 90% of the mask's page pixels, it stays. Otherwise the mask's convex hull is reduced to four sides, and used when it keeps at least 5 points more |
| Shape check | both apps, live outline | A quadrilateral whose facing sides differ by more than 0.7× is dropped for that frame |
| Median of three | both apps, live outline | The outline draws the median of the last three finds |

First, count how much of the mask Vision's quadrilateral keeps. Red is the page it left out: 77% and 79% kept on these two frames, against 93% or more on frames Vision got right. The bar is 90%.

[![Two frames with the part of the mask outside Vision's quadrilateral in red. It keeps 77% and 79%](/blog/superscanner-vision-mask-check/kept-share.png)](/blog/superscanner-vision-mask-check/kept-share.png)

## The new quadrilateral is a convex hull with sides dropped one at a time

No new code draws it. The app's old bright-blob page finder runs on the mask as if it were a picture. Two steps.

A convex hull goes around the mask's edge, like a rubber band: dents are skipped, and corners remain only where the mask bends outward.

[![Green is the mask's edge, white the hull around it. Right: the bottom-left corner enlarged, with Vision's corner in orange](/blog/superscanner-vision-mask-check/hull.png)](/blog/superscanner-vision-mask-check/hull.png)

Then sides are dropped until four are left. Dropping a side and extending its two neighbours until they meet adds a small triangle of area; each time, the side whose triangle is smallest goes. This hull started with 19.

[![The hull with 19 corners, and reduced to 8](/blog/superscanner-vision-mask-check/drop-sides-1.png)](/blog/superscanner-vision-mask-check/drop-sides-1.png)

[![Reduced to 6, and the final 4](/blog/superscanner-vision-mask-check/drop-sides-2.png)](/blog/superscanner-vision-mask-check/drop-sides-2.png)

Short sides around the rounded corners and shallow bends along the long sides go first. The bend Vision chose as a corner goes too, because removing it costs almost no area.

The method only ever adds area, so it cannot cut the page. When it is wrong, it takes in too much.

## 35 cut frames became none

[![Left: Vision's orange quadrilateral cuts the page and the green one goes around it. Right: a frame Vision got right, left untouched](/blog/superscanner-vision-mask-check/checked-corners.png)](/blog/superscanner-vision-mask-check/checked-corners.png)

[![The second frame. Left: Vision's corners cut the page. Right: the checked corners go around it](/blog/superscanner-vision-mask-check/second-frame.png)](/blog/superscanner-vision-mask-check/second-frame.png)

Eight scenes (the two workbook frames and six score-book photos Vision had got right), each jittered into 20 preview frames. A frame is wrong when its worst corner is more than 5% of the frame's height off.

| Scene | Vision | Checked | Checked + median |
|---|---|---|---|
| Workbook frame 1 | 19 | 0 | 0 |
| Workbook frame 2 | 16 | 0 | 0 |
| Six score-book photos | 24 | 24 | 19 |
| All 160 | 59 | 24 | 19 |

Eight of the jittered frames from each workbook scene. Where orange cuts the page, green goes around it; where Vision was right, they coincide.

[![Eight jittered versions of the first frame. Orange is Vision's corners, green the checked ones](/blog/superscanner-vision-mask-check/shaken-1.png)](/blog/superscanner-vision-mask-check/shaken-1.png)

[![Eight jittered versions of the second frame. On two of them Vision was right and the lines coincide](/blog/superscanner-vision-mask-check/shaken-2.png)](/blog/superscanner-vision-mask-check/shaken-2.png)

## Two more nets on the live outline

The shape check compares facing sides. A page's facing sides are similar from any angle; a quadrilateral that cuts the page has one side about half the other. Left is 0.56, the checked one on the right 0.87. Below 0.7 the frame counts as not found.

[![Facing sides of the cut quadrilateral are in a ratio of 0.56; the checked one, 0.87](/blog/superscanner-vision-mask-check/shape-check.png)](/blog/superscanner-vision-mask-check/shape-check.png)

The median of three removes a single jump. Three score-book frames in a row: the second jumps onto the facing page, but what is drawn on the third (green) is the median of the three.

[![Three frames in a row and the median drawn on the third. Only the second jumped onto the facing page](/blog/superscanner-vision-mask-check/median-of-three.png)](/blog/superscanner-vision-mask-check/median-of-three.png)

## What lost

- **Checking against the edge map**, the original plan: on these frames the app's own edge finder could not see the bottom side on the white desk, so it had no side to offer.
- **Always redrawing from the mask**: the same on the workbook, worse on the score book (36 wrong against Vision's 24 of 120). A hull wraps every bump of the mask.
- **The shape check alone**: it dropped 31 of 34 cut quadrilaterals and no good one, but it only discards. On Android, which has no mask, it is the only net.

[![A score-book frame Vision got right. Left: Vision's corners keep 93% of the mask. Right: the quadrilateral redrawn from the mask runs onto the facing page](/blog/superscanner-vision-mask-check/always-redraw-worse.png)](/blog/superscanner-vision-mask-check/always-redraw-worse.png)

Always redrawing, on a frame Vision got right: the mask (green) holds a little of the facing page, so the hull quadrilateral (white) runs down onto it. Vision's corners keep 93% of the mask, so the check leaves this frame alone.

## Other mask models did worse than Vision's mask

[![Three models' masks on the same frame, each with a quadrilateral around it. Vision hugs the page; small U2-Net takes some of the facing page; large U2-Net takes desk above](/blog/superscanner-vision-mask-check/open-models.png)](/blog/superscanner-vision-mask-check/open-models.png)

| Mask | Size | Worst corner on the two workbook frames |
|---|---|---|
| Vision's corners (before) | — | 0.32 |
| Vision's mask | in the system | 0.006 |
| U²-Net small | 4MB | 0.07–0.08 |
| U²-Net | 176MB | 0.07–0.16 |
| IS-Net | 170MB | no quadrilateral (it painted the whole frame) |

Distances are a share of the frame's height. The workbook's true corners were set by eye over Vision's mask, so 0.006 flatters Vision; the order is the same in the picture. Even the small model beats Vision's original corners. But these models were trained to find the salient object, not paper, and take a little of the facing page and the desk. A mask model would have to be trained on paper to be the answer on Android; that has not been measured.

## A wrong mask cannot be checked

[![A score-book photo at preview size. Mask and orange quadrilateral reach across the fold onto the facing page; the white line is the real page](/blog/superscanner-vision-mask-check/mask-takes-facing-page.png)](/blog/superscanner-vision-mask-check/mask-takes-facing-page.png)

One score-book photo was wrong in 18 of 20 frames at preview size, before and after. The mask itself reaches over the fold, so corners and mask agree. The facing page is paper too. Books with an upright fold were fixed the next day by [finding the fold in the photo and cutting the mask there](/en/blog/2026-12-31-superscanner-book-fold/). A book lying sideways, like this one, still fails.

The failing scene is two frames of one book on one desk, rebuilt from screenshots rather than original photos, and the four thresholds were chosen on it and the six score-book photos. None of this has run on a device yet; what is confirmed is that Vision on a Mac returns the same request's mask at the same size.

How the app's own edge finder works on one photo is in [the six-step walkthrough](/en/blog/2026-12-28-superscanner-page-finder/).
