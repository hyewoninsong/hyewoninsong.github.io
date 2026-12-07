---
title: "We checked our pixel-art view against the research on rendering 3D as pixel art. What was missing was how we measured colour"
date: 2026-12-08T02:13:39+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "Most of what papers and shipped games agree on was already in our pixel view. Three things were not; each went into a blind comparison. Measuring colour distance in Oklab and a slightly more vivid palette stayed. Dither, on the sky and on the ground, did not."
---

A trap's frame is pink again in the pixel-art view. In the normal view it is hot pink; cut into art pixels it had been washing out to the floor's pale lavender, and nobody looking only at the pixel view could know that was wrong. The fix was one thing: how the distance between two colours is measured.

## What the research agrees on was already there

Dead Cells rendered 3D models to small sprites with no anti-aliasing. Guilty Gear Xrd dropped frames on purpose so 3D moved like drawings. t3ssel8r's 3D pixel-art renderer draws outlines from depth and normals and snaps the camera to the pixel grid. Pixelated Image Abstraction (Gerstner et al., 2012) solves downscaling and palette choice together.

| What they say | Our view |
|---|---|
| Render large, then give each art pixel a representative colour, not a mean | already (nine samples vote) |
| Limit the palette first, per screen | already (48 colours a room) |
| One-pixel outlines decided on the art-pixel grid | already |
| Snap camera and objects to the grid; animate on a low frame rate | already (8 a second) |
| A light line on convex edges | tried, lost a blind comparison |
| Measure colour distance in a perceptual space | **missing** |
| Draw the picked palette a little more saturated | **missing** |
| Dither where colour bands meet | **missing** |

![The normal view: a marble room with pink-framed trap plates](/blog/voxel-roguelike-pixel-research-oklab/smooth-view.png)

![The same room in the pixel-art view, after this change](/blog/voxel-roguelike-pixel-research-oklab/pixel-view.png)

Each of the three went in alone and was shown beside the best version so far to a judge who did not know which was new.

## Pink became lavender because distance was measured in RGB

Picking a palette and deciding which entry a sample votes for both mean finding the nearest colour. We measured that between display RGB values, where equal distances do not look equally different. Among all the shades of a marble floor, a pink frame of about forty art pixels got no entry of its own and was drawn in the floor's lavender.

![The trap in the normal view: hot-pink frame, plum centre](/blog/voxel-roguelike-pixel-research-oklab/trap-smooth.png)

![Palette by RGB distance: the frame is lavender](/blog/voxel-roguelike-pixel-research-oklab/trap-rgb.png)

![Palette by Oklab distance: the frame is red-pink](/blog/voxel-roguelike-pixel-research-oklab/trap-oklab.png)

Distances are now measured in Oklab, in both places. The judge found no other difference and picked the new one because danger squares read at a glance. An earlier attempt to fix this by weighting hue by hand had merged the two tones of the checker floor instead.

## A little more saturation stayed; the dither did not

A picked palette is a set of means, duller than colours chosen by hand, so the same paper raises its saturation slightly. We raised chroma by 10% in Oklab and left lightness alone. The judge preferred it, by a little.

![Sky bands meeting in an ordered dither](/blog/voxel-roguelike-pixel-research-oklab/sky-dither.png)

A 4×4 ordered dither where the sky's bands meet is plain to see up close. At play size the judge could not tell the two apart. A tie does not go in.

The same dither went onto the ground: the edges of the floor's light and worn patches, the path, and the cliff's two values. Two art pixels wide, it tied for the same reason as the sky. Twice as wide, it lost: "dithered speckle on the floor ... weakens the checker grid".

![The ground's tone edges in a wide dither: speckle across floor and cliff](/blog/voxel-roguelike-pixel-research-oklab/ground-dither.png)

Wide enough to see, it is clutter; narrow enough to be clean, it is invisible. On the floor of a grid game there was nothing in between.

Not tried: a smoothly scrolling snapped camera (our rooms do not scroll), and letting all 25 screen pixels of an art pixel vote (nearly three times the cost of the heaviest pass on a phone).

## You cannot see a wrong colour from the pixel view alone

The lavender trap had passed several reviews, because a lavender plate looks fine by itself. It only shows beside the normal view of the same room. After any change to colour we now put the two side by side and look for accents that changed hue.

## What is left

The frame is red-pink rather than pink, and the plate's plum centre still falls to the floor's shadow grey: one entry among 48 for a colour on forty pixels.
