---
title: "The pixels were changing, not moving — idle motion in whole art pixels, on one beat"
date: 2026-12-07T21:02:54+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "In our 3D-to-pixel-art view, an idle character did not look like it was moving; edge pixels just flickered. We tried five fixes one at a time and measured each frame by frame. Four stayed, one came out."
---

Leave the pixel-art view on and watch a room: the hero breathes, the pines sway. It did not read as motion. It read as pixels changing. Now everything that idles moves once every 0.4 s, by one art pixel, as a block. Before on the left, after on the right.

![The hero standing still, twice. On the left the edge pixels of the sword and scarf flicker without pause; on the right the upper body drops one pixel and comes back](/blog/voxel-roguelike-pixel-idle-motion/hero-before-after.gif)

## The motion was smaller than one art pixel

The view cuts the 3D picture into 5-pixel blocks every frame; nine samples in a block vote for a palette colour ([previous post](/en/blog/2026-12-07-voxel-roguelike-pixel-view-blind-pair/)).

An idle breath lifts the hips by 0.2 of an art pixel. A pine's top leans by about 0.4. Nothing can move 0.2 of a pixel, so the only thing that reaches the screen is the vote of an edge pixel tipping one way and back.

A screenshot cannot show this, so we first wrote a tool that reads four seconds of frames and counts three things: how often anything changes, how many art pixels change at once, and what share of them changed alone, with no changed neighbour. The map below marks every art pixel that changed. The insides are still; only the edges change.

![The hero and a pine, each next to its change map. Changed pixels sit only on the outlines, the sword and the scarf](/blog/voxel-roguelike-pixel-idle-motion/change-map.png)

Around the hero something changed on every frame, 60 times a second, about 7 pixels at a time, 59% of them alone. Hand-drawn pixel animation is the opposite: rarely, many pixels at once, by whole pixels.

## Stepping time was not enough

First we stepped time: idle clips and sway updated 8 times a second. Changes fell from 60 to 7.5 a second, but each was still a handful of edge pixels. Slower flicker is still flicker. The amount has to be a whole pixel, not only the moment.

- An idle is now two drawings, 0.4 s each. In the second, everything above the hips is the same picture exactly one art pixel lower and the legs give. A vertex shader does it; the drop is "one art pixel on screen" converted to world height.
- A tree's lean is tripled, rounded to whole art pixels, and updated on the same 0.4 s beat.

![The hero in three stages: before, time stepped, whole-pixel motion](/blog/voxel-roguelike-pixel-idle-motion/hero-steps.gif)

![A pine in three stages: before, time stepped, whole-pixel motion](/blog/voxel-roguelike-pixel-idle-motion/pine-steps.gif)

| | changes per second | art pixels per change | changed alone |
|---|---|---|---|
| before | 60 | 6.9 | 59% |
| time in 8 steps | 7.5 | 27.7 | 34% |
| one pixel on the beat | 2.5 | 151 | 1% |

## The same character was cut differently on every cell

A grid cell is 12.8 art pixels wide, so a character's offset against the pixel grid differed from cell to cell. In the top row below, facing right and facing left have different outlines. The camera already moved on the art-pixel grid; now each model is nudged by less than a pixel onto it before drawing. In the bottom row left and right are exact mirrors.

![The hero on three cells. Top row: left and right outlines differ. Bottom row: they mirror each other](/blog/voxel-roguelike-pixel-idle-motion/grid-snap.png)

We also let arms, scarf and weapon take the far pose of the original breathing clip on the second drawing, so the figure is less stiff. The numbers stay the same.

## Holding last frame's colour made it worse

The last idea was hysteresis: an art pixel keeps its colour unless another colour leads by three of the nine votes. From the diagnosis it looked like the textbook fix.

Top row without it, bottom row with it. In the middle drawing the hat drops only half way and the face outline thickens: part of the first drawing stays in the second.

![Two rows of three drawings of the hero. In the bottom row the middle drawing has a squashed hat and a thicker outline beside the face](/blog/voxel-roguelike-pixel-idle-motion/hold.png)

Once motion is whole pixels there is no near-tie flicker left to hold; the hold only stops pixels from following a clean one-pixel shift. Pixels changing alone went from 1% to 7% on the hero and from 2% to 20% on one enemy. We measured margins of three, two and one vote, none beat no hold, and it came out.

## Where it stands

Idle now reads as pixel animation. Moves and attacks still travel smoothly before landing on the grid. And none of this is visible in a still: to fix motion, extract the frames and count.
