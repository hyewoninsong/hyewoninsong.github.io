---
title: "Add up the slopes to get a path, then read pixels along it — how a bent staff is straightened, in pictures"
date: 2026-12-28T17:47:35+09:00
app: "superscanner"
tags: ["devlog", "image-processing"]
summary: "Once the scanner has measured the slope of the staff lines everywhere on the page, how does that become a flat picture? It adds the slopes column by column into paths (Euler's method), turns the paths into a displacement map, and reads every result pixel from the source. We assumed starting from the middle column was about accuracy; measured, the starting column made no difference."
---

SuperScanner measures how much the staff lines lean at every place on a bent score — that part is in the [previous post](/en/blog/2026-12-28-superscanner-wander-level/). This one follows what comes next: how those slope values turn into a straightened picture. Two techniques do it: integrating the slopes into paths, and remapping pixels along them. The pictures come from the intermediate data of page 92 of a book of Chopin études.

## A slope is "pixels down per pixel across", and adding them gives a path

The slope map gives every place one number. Take a row of the result, start at the middle column at that row's height, move one column right (14px, one staff space), and change height by the slope there times the column step. Repeat to the right edge, then from the middle to the left edge.

```
height[middle]      = this row's height
height[next column] = height[this column] + 14px × slope(here)
```

[![The right end of the top system of page 92, enlarged. Vertical lines are columns, blue dots the height found at each. At slope -0.049 the path rises 0.7px a column; at +0.171 it falls 2.4px](/blog/superscanner-level-remap/euler-steps.png)](/blog/superscanner-level-remap/euler-steps.png)

This is Euler's method for dy/dx = slope(x, y) — the same sum that draws streamlines on a wind map. The slope is read at the height the path has reached, not the height it started from, because the top and bottom of one page bend in opposite directions. Page 92 gets 343 such paths. Each says: the content that belongs on this row of the result sat at these heights in the source.

## Starting from the middle did not change the result

A running sum gathers error as it goes, so we took the middle start for a way to halve it. Measured, it is not. Five pages flattened again with the start moved to either edge; bend left after one levelling (typical / worst line, in staff spaces):

| Page | From the middle | From the left edge | From the right edge |
|---|---|---|---|
| 88 | 0.16 / 0.37 | 0.16 / 0.34 | 0.15 / 0.34 |
| 89 | 0.21 / 0.60 | 0.21 / 0.54 | 0.29 / 0.76 |
| 90 | 0.14 / 0.34 | 0.14 / 0.33 | 0.14 / 0.34 |
| 91 | 0.12 / 0.43 | 0.12 / 0.39 | 0.12 / 0.39 |
| 92 | 0.20 / 0.52 | 0.20 / 0.43 | 0.18 / 0.44 |

Line positions are only good to about 0.02 of a space; apart from page 89 from the right, the differences sit around that.

The reason is the next step: each row's mean shift is subtracted. Moving the start slides the whole path up or down with its shape nearly unchanged, and the slide is exactly what the subtraction removes.

[![One row's path started from the middle, the left edge and the right edge. Before subtracting the mean the three are apart; after, they overlap to within 0.2px](/blog/superscanner-level-remap/start-column.png)](/blog/superscanner-level-remap/start-column.png)

Over the whole of page 92, the maps from the middle and from the left differ by 0.05px or less at half the places, and by up to 8px in a few spots where the slope changes quickly with height. Reading the slope at the starting row's height instead of the current one was tested the same way and also stayed within noise on these pages. A crumpled sheet may differ; we have not measured one.

## The paths become a map of how far up or down to look

Subtract the row's own height and the mean from a path and what is left is a displacement: how many pixels above or below this point of the result should read in the source. On page 92 it runs from -38px to +38px.

[![Left: displacement painted over page 92, blue where the result reads above, red where it reads below. Right: grid nodes on part of the result with arrows to where each reads from](/blog/superscanner-level-remap/shift-map.png)](/blog/superscanner-level-remap/shift-map.png)

The map is kept as a 193 × 193 grid, and pixels between nodes blend the four surrounding values (bilinear). Every correction that is kept — levelling and straightening upright strokes, up to two rounds — is folded into this one map.

## Pixels are pulled, not pushed

Pushing source pixels to their place in the result leaves holes. Flattening stretches some places and squeezes others (0.63× to 1.64× vertically on page 92), and where it stretches, two source rows have to fill three.

[![The same spot drawn both ways: pushed, with magenta lines where no pixel arrived; pulled, with none](/blog/superscanner-level-remap/push-vs-pull.png)](/blog/superscanner-level-remap/push-vs-pull.png)

Pushed, 68,463 of the page's 4,046,400 pixels (1.69%) stay empty. Pulled, every result pixel gets exactly one value.

## The place to read falls between pixels

[![Three staff lines of the result enlarged 12×: nearest pixel breaks the line into steps, blending two pixels is smooth but paler, a curve through four keeps the ink](/blog/superscanner-level-remap/interpolation.png)](/blog/superscanner-level-remap/interpolation.png)

- **Nearest pixel**: the line breaks into one-pixel steps.
- **Blend two (bilinear)**: smooth, but a line one or two pixels thick mixes with the paper. The darkest value along the staff lines rose from 72 to 79 on average (paper is about 195).
- **A curve through four (Catmull-Rom)**: keeps more of the peak, 75. This is what the final picture uses, over sixteen pixels.

And the final picture is read from the photo **once**: the result position goes through the displacement map, then through the perspective transform to a position in the photo. Drawing the perspective first and the flattening second would blur thin lines twice.

## Where it stands

No code changed. The start stays in the middle, but not for accuracy — subtracting the row mean erases the difference. What is left to measure is whether one-column Euler steps are enough on a crumpled sheet, where the bend changes fast.
