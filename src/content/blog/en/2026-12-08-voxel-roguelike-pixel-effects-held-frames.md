---
title: "Dust and slashes in the pixel view are now a few held pictures"
date: 2026-12-08T03:19:49+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "Effects in our pixel-art view shrank a little every frame and ended as stray dots. They are now drawn 12 times a second on the art-pixel grid. It won a blind comparison and shipped."
---

Dash in the pixel-art view and the dust now comes as three pictures: one blob, four round dots, gone. It used to shrink a little every sixtieth of a second and end as one or two flickering pixels.

## Everything was pixel art except the effects

We read David Holland's write-up of 3D pixel-art rendering in Godot and picked eight things our view did not do yet. This is the first.

Holland draws rain, splashes and dust as looping textures so that 3D effects read as 2D. Ours are small boxes: dust is four white boxes that spread and shrink over 0.25 s. Idle poses, swaying trees and water already move in steps. The effects alone changed smoothly on every frame, and a smoothly shrinking box cut into art pixels shows edge pixels flipping, not motion. Over 12 frames the dust changed on 6, about 8 art pixels a change, and 16% of them had no changed neighbour.

![Smooth effect: twelve frames after a dash. The boxes shrink every frame and end as single dots](/blog/voxel-roguelike-pixel-effects-held-frames/dust-smooth.png)

## The game keeps tweening; only what is drawn is held

The effect code is untouched. The game moves an invisible handle as before, and the drawn box takes the handle's place and size only 12 times a second, snapped to the grid the camera stands on. Dust, slashes, strike marks, lightning, gusts, rays and projectiles all go through it.

![Held effect: the same twelve frames. One blob for six frames, four dots for five](/blog/voxel-roguelike-pixel-effects-held-frames/dust-held.png)

Now it changes on 2 of 12 frames, 25 art pixels at a time, none of them alone.

## The judge chose from twelve frames, not from a screenshot

A screenshot cannot show this, so the blind comparison got a strip of consecutive frames next to seven rooms as played. The rooms were identical; the judge picked the held version because it "holds a few clear shapes" while the other "shrinks and splits into specks".

Twelve a second fits effects that last 0.1 to 0.25 s. At 8 there is one picture; at 15 it is nearly smooth again.

## What is left

The held dust jumps from a blob to four dots, which the judge called a little abrupt. Whether it needs one more picture in between is for play to tell.
