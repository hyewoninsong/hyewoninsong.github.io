---
title: "Dust and slashes in the pixel view are now a few held pictures"
date: 2026-12-09T13:59:14+09:00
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

## 2026-12-09 — The Murim ink never went through this

In the Murim campaign every hit is drawn in ink: a blot on the struck cell, a brush stroke over the enemy, a big stain where it falls, sword qi as a stroke from the sky. The ink came from a different module, so the held-picture path above never touched it.

### Fading ink left grey and pink ghosts

The blots were soft 96-pixel textures, turned at random, grown every frame and faded out by transparency. The pixel view picks each art pixel's colour from a 48-colour room palette by vote, so half-transparent black over grey stone landed on whatever entry sat in between: shadow grey, rock beige, and a pale mauve when the red warning blot faded. Every blot left a ghost for half a second.

![Before, 0.2 s apart: blots and the stroke fade into grey and mauve patches](/blog/voxel-roguelike-pixel-effects-held-frames/ink-fade-before.png)

![Before, 3x: the fading ink in colours the floor does not have](/blog/voxel-roguelike-pixel-effects-held-frames/ink-zoom-before.png)

![After, 3x: one colour, breaking away from the edge in two-pixel chunks](/blog/voxel-roguelike-pixel-effects-held-frames/ink-zoom-after.png)

### Repainted one texel to an art pixel

- A texel is ink or nothing, so there is no in-between colour to match.
- Each texel stores when it appears and how long it stays. Two shader uniforms, `reveal` and `cut`, step 12 times a second: a blot lands from the middle out and soaks away from the edge in.
- The noise in "how long" is in 2x2 blocks, so no lone pixel is left at the end.
- Flat blots are stretched by 1 / sin(pitch) so texels are square on screen, mirrored rather than rotated, and snapped to the grid. Drops are 2–3 pixel squares that vanish when they land.

![After, same timing: solid ink, and the red warning blot stays red](/blog/voxel-roguelike-pixel-effects-held-frames/ink-fade-after.png)

The slash was a smudged bar that faded to grey. It is now a stroke that bows and thins, drawn in two or three pictures and dried from the thin end. A straight stroke read as a club.

![Before: the slash fades to a grey bar](/blog/voxel-roguelike-pixel-effects-held-frames/ink-slash-before.png)

![After: drawn, then dried from the thin end](/blog/voxel-roguelike-pixel-effects-held-frames/ink-slash-after.png)

Sword qi is drawn top to bottom and lifts from the top, so its foot on the cell goes last.

![Before: the qi fades to a translucent grey column](/blog/voxel-roguelike-pixel-effects-held-frames/ink-qi-before.png)

![After: drawn down, lifted from the top, a blot left behind](/blog/voxel-roguelike-pixel-effects-held-frames/ink-qi-after.png)

Gust streaks first had a round blob at the tail and read as arrows pointing backwards; they now just taper.

![Gust streaks, tapering evenly](/blog/voxel-roguelike-pixel-effects-held-frames/ink-gust.png)

With the pixel view off nothing changed.

![Smooth view: the same soft blots as before](/blog/voxel-roguelike-pixel-effects-held-frames/ink-smooth.png)

A single screenshot would not have shown any of this: the ghosts exist only while the ink fades. A dev option now loops every effect around the hero, and the review was recorded frames laid side by side.

## History

- 2026-12-08 — effects held as 12 pictures a second on the art-pixel grid
- 2026-12-09 — Murim ink repainted as dot pictures; it breaks away instead of fading
