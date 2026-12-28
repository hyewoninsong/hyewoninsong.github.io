---
title: "Finding the page by its rim instead of its brightness — a scanner's page finder in six pictures"
date: 2026-12-28T11:03:00+09:00
app: "superscanner"
tags: ["devlog", "image-processing", "android"]
summary: "Photograph an open book on a desk and the Android scanner drew a triangle instead of the page. A new finder looks for the page's rim, not its brightness. Android now uses it for everything and iOS uses it when Vision has no answer. Six steps, shown with the real in-between pictures."
---

On Android, the first corners on a photo of an open score landed on a near-triangle, and every photo had to be fixed by hand. Android now finds the page by its rim, and iOS falls back to the same finder when Vision has no answer.

Every picture below is an in-between result the core actually computed.

## A bright blob is not a page when the book is open

The old finder shrank the photo to 256px, split it into bright and dark, and took the bright blob in the middle as the page. The facing page is just as bright, so it joined the blob; a shadow on the paper fell on the dark side. Reducing that shape to four sides gave this.

[![Page 92 with the brightness finder's red, triangle-like answer](/blog/superscanner-page-finder/p92-1-bright.jpg)](/blog/superscanner-page-finder/p92-1-bright.jpg)

It was wrong on all six photos of an open book on a desk. The new finder ignores brightness. It removes the print and looks for long lines where brightness or colour changes suddenly. A shadow changes slowly; a gutter and a paper edge do not.

## Step 1: shrink to 320px, keeping the brightest pixel

Each small pixel takes the brightest of the pixels it covers, per channel. A mean turns dense print into a grey block whose border looks like a paper edge. The brightest value makes thin print vanish into the paper.

[![The photo shrunk by mean and by brightest pixel](/blog/superscanner-page-finder/p92-2-small.jpg)](/blog/superscanner-page-finder/p92-2-small.jpg)

Left is the mean (for comparison only), right is what the finder uses. The blue box, enlarged:

[![The blue box at five times, mean against brightest pixel](/blog/superscanner-page-finder/p92-2-zoom.jpg)](/blog/superscanner-page-finder/p92-2-zoom.jpg)

Staff lines and stems are gone; only note heads remain as dots. The faint bright halo around print looks like the camera's sharpening (not confirmed).

## Step 2: remove the remaining print, then blur

Grow the bright side by 3px (1% of the long side), then shrink it back. Anything dark and thinner than 6px disappears: note heads, beams, pencil marks. The gutter is wider and stays. Then a light blur, twice. The order matters: blurring first smears print into the paper between lines and leaves nothing clean to grow from.

[![The picture with print removed, before and after the blur](/blog/superscanner-page-finder/p92-3-noprint.jpg)](/blog/superscanner-page-finder/p92-3-noprint.jpg)

## Step 3: measure how steeply brightness and colour change

Two things are added: the change in log brightness (so the dim side of a shadow counts like the bright side) and the change in each channel's share of the colour, counted three times. Paper and a wooden desk differ more in colour than in brightness.

[![Steepness of brightness, of colour, and the sum](/blog/superscanner-page-finder/p92-4-steep.jpg)](/blog/superscanner-page-finder/p92-4-steep.jpg)

Brightness, colour (times three), and the sum. The vertical line on the right is the gutter.

## Step 4: keep what is three times steeper than the page, and long

The bar is measured on each photo: the 90th percentile of steepness in the middle third of the frame, times three (0.092 here). Connected runs shorter than 8% of the long side are dropped. Print leftovers are short; a paper edge is long.

[![Pixels over the bar: long runs green, short runs red](/blog/superscanner-page-finder/p92-5-rim.jpg)](/blog/superscanner-page-finder/p92-5-rim.jpg)

Green is kept (1,258 pixels), red is dropped (80), the yellow box is where the bar was measured. There is no rim on the left: the paper's left edge is outside this frame.

## Step 5: rays from the middle stop at the first rim

From the centre line, each row sends a ray left and right and each column up and down. A ray stops at the first rim, or runs to the frame.

[![Rays from the centre and where they stop](/blog/superscanner-page-finder/p92-6-rays.jpg)](/blog/superscanner-page-finder/p92-6-rays.jpg)

Share of rays that stopped on a rim: left 0%, right 78%, top 85%, bottom 50%.

## Step 6: one line per side; corners where the lines meet

Each side gets one line through its stopping points, using the median slope of 400 point pairs (Theil–Sen), so rays that leaked through a gap do not pull it. Three passes: the middle third first, then twice along the whole side minus 10% at each end. If fewer than two sides have more than half their rays on a rim, the answer is "not found" and the whole photo is used.

[![The four lines and corners, with Vision's answer](/blog/superscanner-page-finder/p92-7-corners.jpg)](/blog/superscanner-page-finder/p92-7-corners.jpg)

Magenta is this finder, green is iOS Vision. The farthest corner is 3.4% of the frame away.

## A photo with all four sides: page 90

Same steps. The bar is 0.079, 84–100% of rays stop on a rim on every side, and the farthest corner is 2.3% from Vision's.

[![Page 90: the brightness finder's answer](/blog/superscanner-page-finder/p90-1-bright.jpg)](/blog/superscanner-page-finder/p90-1-bright.jpg)

[![Page 90: the rim that was kept](/blog/superscanner-page-finder/p90-5-rim.jpg)](/blog/superscanner-page-finder/p90-5-rim.jpg)

[![Page 90: the rays](/blog/superscanner-page-finder/p90-6-rays.jpg)](/blog/superscanner-page-finder/p90-6-rays.jpg)

[![Page 90: corners in magenta, Vision in green](/blog/superscanner-page-finder/p90-7-corners.jpg)](/blog/superscanner-page-finder/p90-7-corners.jpg)

## A picture that is already the page gets "not found"

[![A scan of a score with no paper edge in it](/blog/superscanner-page-finder/scan-1-bright.jpg)](/blog/superscanner-page-finder/scan-1-bright.jpg)

The middle of this scan is so clean that three times its steepness is 0.0055, so the floor of 0.02 is used instead. Without a floor, paper grain would become a rim.

[![The scan with print removed: blank paper](/blog/superscanner-page-finder/scan-3-noprint.jpg)](/blog/superscanner-page-finder/scan-3-noprint.jpg)

[![The scan's rim picture: nothing](/blog/superscanner-page-finder/scan-5-rim.jpg)](/blog/superscanner-page-finder/scan-5-rim.jpg)

No pixel is over the bar, no side is seen, and the whole picture is used as it is.

## Seven numbers

| Number | Of what | What it does | On page 92 |
|---|---|---|---|
| 320 | long side of the small picture (px) | every later length is measured on it | 240×320 |
| 1% | radius, of the long side | darker things thinner than twice this are print | 3px |
| 3× | colour change against brightness change | colour counts more | – |
| 3× | of the middle's 90th percentile | the bar for a rim | 0.092 |
| 0.02 | about 2% change per pixel | floor of the bar | not used |
| 8% | of the long side | shorter runs are dropped | 25.6px |
| 50% | of a side's rays stopping on a rim | the side counts as seen; two are needed | 3 sides |

## Against Vision on six photos

Distance from Vision's corner at the worst corner (0…1 coordinates).

| Page | Brightness | Rim |
|---|---|---|
| 87 | 0.074 | 0.009 |
| 88 | 0.110 | 0.014 |
| 89 | 0.169 | 0.029 |
| 90 | 0.483 | 0.023 |
| 91 | 0.098 | 0.019 |
| 92 | 0.545 | 0.034 |

About 20ms a photo on a Mac. Not yet measured on a phone.

## What lost

- **Google's ML Kit document scanner** brings its own capture and crop screens and, as far as its documentation shows, does not return corners for a photo of ours.
- **A small model (UVDoc) in the app** was tried on Android. It was off by 3–6% on three of the six photos, trimmed already-cropped scans by 8–9%, and took the debug APK from 17.5MB to 113.7MB.
- **A chooser on the corner screen** was useful for comparing for a day, and gave users a choice they have no reason to make.
- **This finder on iOS too**: Vision is closer to the paper's edge on the same photos, so iOS keeps Vision first.

## Limits

- The seven numbers were chosen on six photos of one book and two made-up pictures. Other desks, other books and loose sheets are untested.
- Page 92's bottom side passed at 50.3% against a bar of 50%.
- A gutter thinner than 2% of the long side is removed with the print.
- The middle of the frame is assumed to be page.
- Sides are straight lines, so a curved page edge can leave a corner slightly off, as at the top right of page 92.

Where this scanner's other numbers came from is in [the post that drew its thresholds in 84 pictures](/en/blog/2026-12-28-superscanner-numbers-in-pictures/).
