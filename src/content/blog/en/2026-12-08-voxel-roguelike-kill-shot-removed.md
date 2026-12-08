---
title: "Our characters turned into boards in the kill shot — three fixes later, we removed the camera"
date: 2026-12-08T23:15:49+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "The kill shot swung the camera to the side, and the dot figures showed up as boards standing on edge. We tried turning them to the camera, thickening them during the shot, and rebuilding every model deeper. Then we took the camera move out. Why each one lost."
---

The camera no longer moves when you finish an enemy or when you fall. The side-on kill shot is gone: from that angle the characters looked like flat boards, and fixing that cost more than the shot gave.

## The figures were made for one camera

A dot figure is 13 texels wide and 5 deep. The play camera looks down from 50 degrees, so depth is the top of the head: five texels of depth are five rows of hair over nine rows of face. Deeper means a top bigger than the face. So they are thin.

The kill shot is older than the dot figures. It swings 62 degrees round for a blow along the depth axis, 24 for a sideways one, and drops to a pitch of 24. From there the missing depth is all you see.

![The camera 62 degrees round. Figures facing forward read as boards on edge](/blog/voxel-roguelike-kill-shot-removed/boards-on-edge.png)

## First: turn them to the camera

Units followed the camera and showed whichever of their four sides was nearest. No more edges.

![Units snapped to the camera's four directions. No boards, but nobody faces anybody](/blog/voxel-roguelike-kill-shot-removed/turned-to-camera.png)

Refused. A flat thing aimed at the viewer is still flat. The thin side was hidden, not fixed.

## Second: thicker only during the shot

While the camera swung, the model grew 1.6 times deeper and was rounded row by row. Units kept facing where they faced. The low camera can afford the depth the play camera cannot.

Also refused: a body that goes thin again when the shot ends is a trick, not a model.

## Third: rebuild all 66 models deeper

One texel of depth became 1.4 rows of top, and every model was rebuilt. Depth went from half the width to 0.7. We compared 1.0, 1.4 and 1.6 on screen first; at 1.6 hoods and tall hats became most of the figure in the play view.

![The rebuilt models from the same 62 degrees. Heads and bodies read as solids](/blog/voxel-roguelike-kill-shot-removed/built-deeper.png)

This looked best in the shot. The play view pays: five rows of top become seven, and every figure is two pixels taller.

![Play view, original depth](/blog/voxel-roguelike-kill-shot-removed/play-before.png)

![Play view, 1.4 times deeper. The tops are taller](/blog/voxel-roguelike-kill-shot-removed/play-deeper.png)

And it stretches each texel instead of adding texels, so steps and patterns on a top land on one row or two, unevenly. Doing it properly means seven texels of depth, every part repositioned, and every top-down picture redrawn. For 66 characters.

## So the camera went

The shot plays a few times a room, half a second each. Paying for it meant changing the proportions of the view you look at the whole time, or redrawing 66 sets of pictures. That is backwards. The camera move is out, and the slow motion with it: it was the hold of the shot, and alone it is just a slower game. A kill now takes 0.1 seconds, like any hit.

One thing stayed. A unit left facing diagonally, after a blink for instance, used to stand as a slab turned 45 degrees. It now stands as the side it leans to. That was a play-view bug all along.

## Why nobody saw it

Twelve rounds of review on these figures were all rendered from the play camera. The shot only happens on a kill, and nothing could hold that angle for a screenshot. One of the notes even said the side view "is not what a free camera would see". The limit was written down; nobody counted how many cameras the game has.

It has one now. If a camera move comes back, the whole cast gets shot from that angle first. The deeper models remain a draft, to be judged on the play view.
