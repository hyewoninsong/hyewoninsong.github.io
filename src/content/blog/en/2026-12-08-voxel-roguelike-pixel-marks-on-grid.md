---
title: "We put HP pips and the alert mark on the pixel grid and nobody could tell"
date: 2026-12-08T03:20:49+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "The marks over enemies were rebuilt in whole art pixels and snapped to the grid. Crisper when enlarged, a tie at play size in a blind comparison. The code came back out."
---

The exclamation mark over an enemy became a plate four art pixels wide with a two-pixel bar and dot. Enlarged, it is clearly cleaner. It did not ship.

## The last two things off the grid

Our pixel-art view stands the camera, the units and the clouds on the art-pixel grid. An old note said the HP pips and the alert mark were not on it yet. This was the second of eight things we tried after reading David Holland's write-up.

A pip was a box 0.14 of a cell wide: 1.8 art pixels, so some pips were cut to two pixels and some to one. The bar of the alert was 1.5 wide. In the pixel view we rebuilt them in multiples of an art pixel (pips 2×2 with a gap of one, the alert a 4×8 plate with a 2×3 bar and a 2×2 dot) and snapped them each frame, as units are.

![Before above, after below: the bar and the dot of the alert separate cleanly](/blog/voxel-roguelike-pixel-marks-on-grid/marks-before-after.png)

## A tie counts as a loss

Seven rooms and three enlarged crops, blind. The judge said tie: "at play size the two are practically the same", and on the crops even preferred the other side to the one we did.

So the question was whether to ship something that looks better to its author and that a stranger cannot see. It comes with 60 lines and a rebuild of the marks whenever the view is switched. We left it out. The rule of this loop is that only a win stays; once ties pass, the author's taste is the measure again.

## Where it went

The change sits in the history as a commit and its revert, with one line in the decision record. It is worth another look if units are ever drawn larger. At this size a mark is about five pixels and there is nothing to fix.
