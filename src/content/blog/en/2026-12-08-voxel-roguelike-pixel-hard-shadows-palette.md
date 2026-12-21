---
title: "A hard edge on shadows over units turned the trap's red to pink"
date: 2026-12-08T03:22:49+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "We cut the edge of shadows cast on units and props, as the ground's already is. The units barely changed, but the room's palette moved and the red frame of the trap plates went pale pink. It lost a blind comparison."
---

The edit was one line: the edge of a shadow that falls on a unit. What changed on screen was the colour of the trap plates on the other side of the room.

## The ground had it; units did not

In our pixel-art view a shadow on the ground is one flat tone with a hard edge, because a soft edge cut into art pixels is a ragged band. Shadows that fall on units and props were left soft and noted as open. David Holland's write-up also keeps shadows flat and clean, so this was the fourth of eight things we tried.

Something like it had lost before, together with hard two-step lighting ("units noisy and darker"). This time only the cast shadow's edge changed.

## The units really were almost the same

![Before above, after below: enlarged, the units and the jar are hard to tell apart](/blog/voxel-roguelike-pixel-hard-shadows-palette/units-before-after.png)

A unit is about twenty art pixels tall. A shadow edge across it is one or two pixels, which land the same way soft or hard.

## The judge chose by the traps

Blind, the judge picked the old picture, and not for its shadows: "the one visible change is the attack-warning tiles: a saturated red frame in one, a washed-out pink in the other".

![Before above, after below: the plates' frame goes from red to pale pink](/blog/voxel-roguelike-pixel-hard-shadows-palette/trap-before-after.png)

Two renders of the same code are identical to the pixel, so this is no accident. The room's 48 colours are picked from a frame. The hard edge added a few very dark pixels on units and props, the palette gave that tone an entry, and with a fixed number of entries someone loses one. It was the trap's red, a few dozen pixels on screen, now drawn in the nearest pink.

## With a palette, every change is a change to all the colours

The fix and the damage were in different corners of the screen. The author was looking at shadows and would not have found it alone, and the trap's colour is how a player knows where not to step.

The change is out. To try it again, small accents like the trap's would first need entries of their own. Until then there is nothing to gain: one or two pixels a unit.
