---
title: "The dust you could erase was one pixel wide — rings round every speck, and a card that folds when you touch the page"
date: 2026-12-31T16:08:00+09:00
app: "superscanner"
tags: ["devlog", "design", "swiftui", "android"]
summary: "On the screen where you pick dust by hand, nothing you could erase or restore was visible. It was drawn — at one screen pixel. Small specks now get a ring of fixed screen size, the tool card folds to one row when the page is touched, and the dust scene of the replay uses the same ring. 12 pictures."
---

SuperScanner has a screen for choosing dust speck by speck. Specks that will be erased now carry a magenta ring and specks that stay carry a dark one, so you can see them without zooming. The tool card folds to a single row as soon as you touch the page.

## The count changed, the page did not

A tester sent a screen recording. Rubbing with the eraser took "Erased 13" to "Erased 26". Nothing on the page moved.

![A frame of the recording. The card says 26 erased; no pink anywhere on the score](/blog/superscanner-dust-rings/recording.png)

The screen paints an erased speck magenta in its own shape. It was painted. Enlarged three times, the recording shows a few magenta dots on a dotted line.

![The top right of the same frame, three times larger. One-pixel magenta dots on the dotted line](/blog/superscanner-dust-rings/recording-zoom.png)

A speck is a few pixels of a picture 3000–4000 pixels long, shown on a screen about 400pt wide. Fitted to the screen, one picture pixel is roughly 0.1pt, so a three-pixel speck is 0.4pt. At the maximum zoom of 5× it is still 2pt.

We missed it because the test picture was 200×300, where one pixel is 2pt and everything shows. The decision record had even listed "hard to see at fitted size" as a cost. Nobody had counted the points.

## A ring in screen points

A speck smaller than 10pt on screen gets a ring of 6pt radius: thick magenta with a faint fill if it goes, thin and dark if it stays.

![The page fitted to the screen. All 77 specks to be erased are ringed in magenta](/blog/superscanner-dust-rings/rings-open.png)

![The middle row was rubbed with Restore and turned dark; the rows above and below are still magenta](/blog/superscanner-dust-rings/kept-and-gone.png)

The rings are drawn on the screen, not on the page, so they keep their size as you zoom and overlapping rings come apart.

![Zoomed in three times. Same ring size, each with a small dot inside](/blog/superscanner-dust-rings/zoomed.png)

While Preview is held there are no rings: that view is the page as it will come out.

![Preview held. The page at full strength, no rings](/blog/superscanner-dust-rings/peek.png)

The first version of this screen had circles, and we removed them: along a dotted line they merged into a band that hid what was under it. That still holds, so these rings are nearly empty inside, fixed in screen size, and gone once a speck is large enough to see by itself.

What lost:

- **Drawing small specks larger.** A solid dot hides the print, and a kept speck drawn as a black dot reads as a staccato.
- **A blue ring for kept specks.** Blue pen is common on paper, and colour would then mean two things.
- **Rings that scale with the page.** The band stays a band.

## The card folds when the page is touched

The card covered a quarter of the screen. While rubbing, the only thing you use is the switch between Erase and Restore.

![The open card: hint, three tools, size, counts, Preview and Reset](/blog/superscanner-dust-rings/card-open.png)

![The folded card: Move, Erase, Restore, the erased count and an arrow](/blog/superscanner-dust-rings/card-folded.png)

It does not reopen when you lift your finger; the arrow does that. (The Move tool has since been removed, so there are two tools now; the drag and erase rules changed in the [next post](/en/blog/2026-12-31-superscanner-dust-hold-to-rub/).) And the page must not move when the card folds, because it folds at the moment a finger lands. On Android the card used to take room below the page, so it now floats over it.

## The replay erases with the same ring

The [replay](/en/blog/2026-12-31-superscanner-steps-found/) of how a scan was made ended with magenta dots that grew and faded. The request after seeing the rings: ring the dust there too, then remove it.

A growing dot says something happened here. A ring whose contents disappear says what was erased. Within the same second: the ring comes up in 0.2s, the speck inside goes between 0.4s and 0.7s, the ring leaves over the last 0.3s.

![Rings up, each with a speck inside](/blog/superscanner-dust-rings/step-ring.png)

![The specks are gone, the rings remain](/blog/superscanner-dust-rings/step-speck-gone.png)

![The rings fade](/blog/superscanner-dust-rings/step-ring-leaving.png)

![Six frames about 0.15s apart, read left to right, top to bottom](/blog/superscanner-dust-rings/step-frames.png)

The speck inside the ring is a grey dot of the speck's size, not its real pixels. The replay is drawn over the finished picture, which no longer has the dust, and drawing the page once more costs about a second.

## Where it stands

Dense clusters still overlap at fitted size until you zoom. The dark ring of a kept speck can look like a tiny whole note. We have not yet seen this on the tester's device, nor timed the rings on a page with thousands of specks.

One check added for anything drawn over a picture: mark pixels × view width ÷ picture width. Under one point it is not a cost, it is a defect.
