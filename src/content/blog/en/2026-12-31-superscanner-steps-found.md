---
title: "The replay showed only staff lines. Now it shows everything the correction found"
date: 2026-12-31T14:56:28+09:00
app: "superscanner"
tags: ["devlog", "design", "swiftui", "android"]
summary: "The replay of how a scan was made gains three scenes: stems and barlines, a tint over the whole page for how bent it is, and what the colour step removes (shadow, rim, show-through). Buttons step aside while it plays, and one button turns the replay off. 15 pictures."
---

When a photo goes in, the page unfolds on screen once. [This morning's version](/en/blog/2026-12-31-superscanner-result-steps/) showed staff lines and erased dust, nothing else. The feedback: "Wasn't there a step that straightens by vertical strokes? A colour map of what was found? The removal of show-through and shadows?" All of that happens in the correction. None of it was on screen.

## Seven scenes now

| # | What appears | Time |
|---|---|---|
| 1 | Staff lines (guide lines for text), coloured by how bent they are | 0.45 s |
| 2 | Stems and barlines, coloured by how far they lean | 0.4 s |
| 3 | A light tint over the whole page: how bent each spot is | 0.6 s |
| 4 | The page unfolds; lines turn green, the tint lifts | 1.5 s |
| 5 | What will be removed appears in its own colour | 0.9 s |
| 6 | Dissolve into the finished picture | 0.7 s |
| 7 | Magenta dots where dust was erased ([later a ring that closes on each speck](/en/blog/2026-12-31-superscanner-dust-rings/)) | 1 s |

Scenes 2, 3 and 5 are new.

## Vertical strokes

Staff lines level the rows. They cannot tell that the paper slid sideways, so the correction also stands stems and barlines upright. They now appear right after the staff lines, green when straight, red at about two degrees of lean.

![Stems and barlines drawn over the staff lines; only the left edge is amber](/blog/superscanner-steps-found/strokes.png)

## The bend, over the whole page

Lines only speak for where lines are. The tint covers the rest, on the same green-to-red scale.

![The page tinted green, amber and red only along the left edge and a bottom corner](/blog/superscanner-steps-found/field.jpg)

The tint is not a second detection. It is the same 33 × 33 map that moves the page, with each node coloured by how far it departs from the middle of its row and column. A region that only shifts as a whole stays green. As the page unfolds the tint lifts.

![Midway: the tint fading, lines turning green](/blog/superscanner-steps-found/unfold-mid.jpg)

![Unfolded: only green lines remain](/blog/superscanner-steps-found/unfold-done.jpg)

A curved book page makes it obvious. The four book-page pictures in this post are not app screens; they are the core's output drawn the same way on a Mac.

![A curved book page: red near the spine and a bottom corner, green in the middle](/blog/superscanner-steps-found/book-found.jpg)

## What gets removed, in three colours

- **Blue**: shadow, deeper where the paper is darker than the page's bright paper.
- **Purple**: things caught on the rim (spine shadow, the next page, the desk).
- **Orange**: show-through and faint stains, the pixels that cleaning turns white.

![Blue deepening toward the bottom, purple in the top right corner, orange stains between staves](/blog/superscanner-steps-found/book-wash.jpg)

![The finished picture of the same page: all of it plain white paper](/blog/superscanner-steps-found/book-done.png)

![A page with the reverse side showing through: the orange follows its staves and notes](/blog/superscanner-steps-found/page-wash.jpg)

In the app, on a photo with almost no shadow:

![iPhone: orange specks between the staves of the unfolded score](/blog/superscanner-steps-found/wash-faint.jpg)

![Then magenta dots where dust was erased](/blog/superscanner-steps-found/dust.png)

![Android: coloured lines and stems on the left, orange stains and a purple corner on the right](/blog/superscanner-steps-found/android-found-wash.png)

Turning colour on from Original, with the flattening unchanged, shows the same marks over the unfiltered page before the new picture arrives.

![Original to Colour: faint orange over the original, then the dust dots](/blog/superscanner-steps-found/color-on.png)

## Measured against the brightest spot, the whole page was shadow

Shadow was first measured against the brightest cell of the page. On real photos everything came out blue: one glare spot in a corner became the reference. Measuring against the page's bright paper (the 90th percentile of the cells) brought one page's average from 91 to 61 out of 255 and revealed the gradient toward the spine. The synthetic test images have no glare, so the tests passed all along. Opening the pictures is what caught it.

## Buttons step aside, and the replay can be turned off

A longer replay meant the tool card hid the bottom of the page. During a long replay the buttons hide and return when it ends. One tap brings them back early; short dissolves never hide them.

![Rendering (buttons), playing (no buttons), finished (buttons back)](/blog/superscanner-steps-found/buttons-away.png)

With everything in it the replay runs 5.75 seconds. That explains the first few times and delays the tenth page. A button next to Share turns it off: no replay, no dissolve, no dust dots, the new picture simply appears. The choice stays on the device.

![iPhone top bar: a play mark when on, a struck-through one when off](/blog/superscanner-steps-found/toggle-ios.png)

![Android with the replay off: tools stay, only a spinner over the page](/blog/superscanner-steps-found/android-off.jpg)

## Where it stands

Nothing on screen says what the colours mean yet. Smoothness still needs a real device: the emulator showed 0.4–0.9 s between frames while unfolding, the same as the build before this change, so we only know it did not get slower.
