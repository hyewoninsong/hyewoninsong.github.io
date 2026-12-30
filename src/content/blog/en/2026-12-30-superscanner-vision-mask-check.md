---
title: "Vision's page mask was right and its four corners were wrong — why the live outline cut the page diagonally"
date: 2026-12-30T10:43:36+09:00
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

Green is the mask's edge, orange the corners from the same request. The mask took both the dark fold and the bright bottom as page. The step that failed was getting four corners out of the mask: a small notch in the mask's edge, where a blue band meets the fold, was picked as a corner. Confidence was 0.74–0.78, above the 0.5 bar. That number describes the mask, not the corners.

## Redraw only when the corners keep less than 90% of the mask

| What | Where | What it does |
|---|---|---|
| Mask check | iOS, live outline and the first corners after a shot | If Vision's quadrilateral keeps 90% of the mask's page pixels, it stays. Otherwise the mask's convex hull is reduced to four sides, and used when it keeps at least 5 points more |
| Shape check | both apps, live outline | A quadrilateral whose facing sides differ by more than 0.7× is dropped for that frame |
| Median of three | both apps, live outline | The outline draws the median of the last three finds |

[![Left: Vision's orange quadrilateral cuts the page and the green one goes around it. Right: a frame Vision got right, left untouched](/blog/superscanner-vision-mask-check/checked-corners.png)](/blog/superscanner-vision-mask-check/checked-corners.png)

Eight scenes (the two workbook frames and six score-book photos Vision had got right), each jittered into 20 preview frames. A frame is wrong when its worst corner is more than 5% of the frame's height off.

| Scene | Vision | Checked | Checked + median |
|---|---|---|---|
| Workbook frame 1 | 19 | 0 | 0 |
| Workbook frame 2 | 16 | 0 | 0 |
| Six score-book photos | 24 | 24 | 19 |
| All 160 | 59 | 24 | 19 |

## What lost

- **Checking against the edge map**, the original plan: on these frames the app's own edge finder could not see the bottom side on the white desk, so it had no side to offer.
- **Always redrawing from the mask**: the same on the workbook, worse on the score book (36 wrong against Vision's 24 of 120). A hull wraps every bump of the mask.
- **The shape check alone**: it dropped 31 of 34 cut quadrilaterals and no good one, but it only discards. On Android, which has no mask, it is the only net.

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

One score-book photo was wrong in 18 of 20 frames at preview size, before and after. The mask itself reaches over the fold, so corners and mask agree. The facing page is paper too.

The failing scene is two frames of one book on one desk, rebuilt from screenshots rather than original photos, and the four thresholds were chosen on it and the six score-book photos. None of this has run on a device yet; what is confirmed is that Vision on a Mac returns the same request's mask at the same size.

How the app's own edge finder works on one photo is in [the six-step walkthrough](/en/blog/2026-12-28-superscanner-page-finder/).
