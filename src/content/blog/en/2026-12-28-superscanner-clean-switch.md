---
title: "The Clean switch judges blobs, not pixels — five steps drawn on a real page, and a sentence in our docs that turned out wrong"
date: 2026-12-28T21:17:20+09:00
app: "superscanner"
tags: ["devlog", "data"]
summary: "How SuperScanner's Clean switch erases stains while keeping the thin end of a slur, drawn step by step on a photo of sheet music. Drawing it also showed that a claim in our own notes, that Clean leaves black-and-white strokes pixel-identical, was never true."
---

SuperScanner has a switch called Clean. Turn it on and print showing through from the back of the page and faint stains go white, while the ink stays. An [earlier post](/en/blog/2026-12-28-superscanner-numbers-in-pictures/) gave this step one picture. Here it is one step at a time.

## Brightness alone cannot tell a stain from a thin stroke

What we want gone is faint. But so is some of what must stay: the thin end of a slur, a dotted octave line, the edge of every stroke. In a photo these blend into the paper and are as light as a stain, sometimes lighter. One cut on brightness loses one or the other.

So Clean does not judge a pixel. It joins faintly dark pixels into blobs and asks whether **the blob has a surely dark place anywhere in it**. A slur's thin end hangs on a dark body. A stain has no dark place at all.

## Step one: how surely is each pixel ink

The score is the larger of how dark a pixel is and 1.6 times how coloured it is, so a light green or red pencil mark still counts. It is blurred a little against noise and sharpened again so hairlines keep their peaks.

This is the top of a page of a Chopin étude, with a shadow stain along its top edge.

[![Top of the page: the colour result and two maps of how surely each pixel is ink, with a table reading paper 0.05, stain 0.21, stroke core 0.75](/blog/superscanner-clean-switch/01-confidence.jpg)](/blog/superscanner-clean-switch/01-confidence.jpg)

Paper reads 0.05, the inside of a stroke 0.75. The stain sits around 0.21 and peaks at 0.34.

## Two cuts, and a blob needs one surely dark pixel

Above 0.20 a pixel is faintly dark. Above 0.50 it is surely ink. Reading the score down the blue line, the stain clears 0.20 but never reaches 0.50. The slur and the notes clear both.

[![Pixels above 0.50 in black and between 0.20 and 0.50 in orange, beside a profile of the score down one column](/blog/superscanner-clean-switch/02-two-cuts.jpg)](/blog/superscanner-clean-switch/02-two-cuts.jpg)

Pixels above 0.20 are joined in eight directions. A blob holding even one pixel above 0.50 is kept whole. A blob with none is erased whole.

[![Dark cores in black, faint pixels kept because they join a core in blue, the erased stain in red, next to the result and the whole page](/blog/superscanner-clean-switch/03-joined.jpg)](/blog/superscanner-clean-switch/03-joined.jpg)

This page had 319 blobs. 237 were strokes. 82 blobs, 6,213 pixels in all, were erased, and the darkest of them peaked at 0.47. A staff with its notes and barlines is one blob: the largest held 21% of all stroke pixels.

## Two pixels around every stroke are left alone

The edge of a stroke is fainter than 0.20. Cutting there leaves a staircase, so two pixels around each stroke keep what the photo has. The middle panel redraws the result without that rim.

[![One note enlarged: the two-pixel rim in blue, the result without a rim, and the actual result](/blog/superscanner-clean-switch/04-rim.jpg)](/blog/superscanner-clean-switch/04-rim.jpg)

Strokes are 14.6% of the page and the rim 10.8%. The other 74.6% becomes white, faint shade included.

## The cuts follow how dark the page's print is

0.20 and 0.50 were set for black ink. On grey print or pencil they would take thin strokes for paper. So each page measures its own print, the level its darkest 1/200 reaches against what black print reaches (0.85), and both cuts are scaled by it. Show-through is that same print seen through the paper, so it fades with the print and the gap between them holds.

[![Histogram of the score with the two cuts and the level the darkest 1/200 reaches](/blog/superscanner-clean-switch/05-print-level.jpg)](/blog/superscanner-clean-switch/05-print-level.jpg)

## The first version cut pixel by pixel and frayed thin strokes

The first Clean cut each pixel softly between 0.22 and 0.50. With black-and-white on, staff lines broke and slurs frayed. We rebuilt the last commit before the change and ran it on the same photo.

[![The same spot three ways: black-and-white, the old Clean with broken staff lines and stems, and today's Clean](/blog/superscanner-clean-switch/06-per-pixel.jpg)](/blog/superscanner-clean-switch/06-per-pixel.jpg)

The old cut kept 89.9% of the ink black-and-white draws. Lowering the cut does not fix it: thin strokes come back, and so does the show-through.

## Drawing it exposed a wrong sentence

Today's figure in that table is 101.4%, not 100. Our decision note said strokes under black-and-white plus Clean are pixel-identical to black-and-white alone. Subtracting the two showed 3.7% of the page differs.

[![One note head enlarged: black-and-white, black-and-white plus Clean, and the edge pixels that came out darker in red](/blog/superscanner-clean-switch/07-bw-edge.jpg)](/blog/superscanner-clean-switch/07-bw-edge.jpg)

The cause is order. Paper in a photo measures about 0.96, not 1. Clean pushes paper outside the rim to 1. Black-and-white then sharpens strokes against the average of their surroundings, taken four pixels out, wider than the two-pixel rim. Brighter surroundings make a darker edge. 28% of stroke pixels changed, by about 9 levels of 255.

Clean never touches a stroke. It changed what is around the stroke, and the next step looks around. The tests only checked that thin strokes mostly survive, never that the two results match. Building the commit that introduced the sentence gives the same numbers: it was written without being measured.

## Where it stands

At first we left the code and corrected the note: the difference is one grey step at the edge, and nowhere we looked did strokes thicken or merge. Later the same day we changed the order after all (below). The six pages of this book also have almost no show-through: the most Clean erased on any of them was 0.15% of the page. Thin paper with heavy show-through is the next thing to photograph.

## 2026-12-28 — Black-and-white now draws first, and Clean erases last

We had left it alone because we had not measured whether a stain near a stroke would leave a trace. On a second look that worry does not hold: if black-and-white draws the untouched page, every pixel that survives is black-and-white's own pixel. Nothing new can appear.

So under black-and-white, Clean only decides which pixels are strokes. Black-and-white finishes its blur, sharpening, cut and dust removal, and then everything outside strokes and their rim is written white. Whitening right after the sharpening was the other option, but it changes dust removal: a small stroke that survived as part of a larger grey blob could become an isolated speck and be erased.

| Six Chopin pages | Before | After |
|---|---|---|
| Pixels unlike black-and-white (per page) | 95,067–140,599 | 14–129 |
| Of those, where ink remains | nearly all | 0 |
| Ink against black-and-white (one page) | +1.4% | −0.003% |

The remaining 14–129 pixels are what Clean erased. The black-and-white cut already removes most faint things, so that is all Clean adds there.

This time "identical" went in as a test rather than a sentence: wherever cleaned black-and-white has ink, it must be black-and-white's pixel. Run against the old code, the check fails on 14,040 pixels. The difference had been there on the synthetic test page too. The first version of this post said it could not show there because the paper was exactly white. That sentence was not measured either.

## History

- 2026-12-28: Drew the five steps of Clean and measured that it was not pixel-identical under black-and-white.
- 2026-12-28: Changed the order so black-and-white draws first and Clean erases last, guarded by a test.
