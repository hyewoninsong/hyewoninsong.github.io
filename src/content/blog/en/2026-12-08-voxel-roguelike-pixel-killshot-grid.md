---
title: "Snapping the held kill shot to the pixel grid changed nothing we could measure"
date: 2026-12-08T03:25:49+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "During the 0.3 s the camera holds on a kill, we put the camera and the units back on the art-pixel grid. Frame counts were the same with it on or off. It did not ship."
---

A killing blow swung the camera in and held it for 0.3 s. The pixel-art view's grid snap was switched off for that shot, so we switched it back on for the hold. The numbers did not move.

## Why it was off, and why we tried

Normally the view moves the camera a whole art pixel at a time and stands units on the same grid, so that still things are not cut differently every frame. The kill shot turns and zooms, and a turning camera in whole-pixel steps would judder, so the snap was off throughout. Snapping the camera is what David Holland's write-up spends the most care on, and this was the one stretch where ours was missing.

## Sixteen frames of sixteen

A bot played a room, recorded at 60 frames a second. Same seed, so the shot starts on the same frame in both recordings.

| | frames that changed | art pixels a change | lone pixels |
|---|---|---|---|
| off the grid | 16 of 16 | 473 | 4% |
| on the grid | 16 of 16 | 476 | 3% |

![Off the grid: twelve consecutive frames of the held shot](/blog/voxel-roguelike-pixel-killshot-grid/kill-off-grid.png)

![On the grid: the same twelve frames, hard to tell apart](/blog/voxel-roguelike-pixel-killshot-grid/kill-on-grid.png)

## Nothing in the held shot is still

The snap is for things that stand still. The hold is the least still moment of the game: the hero mid-swing, the enemy mid-fall, both filling the frame, in slow motion. Hundreds of pixels change every frame wherever the camera stands.

The real gap is elsewhere: attack, hit and death clips still play smoothly in the pixel view. They would need to be held in a few pictures, as the effects now are, and that is animation work, not camera work.

We did not put it to a blind judge; there is nothing to choose between. The code is out and the numbers are in the decision record.

## 2026-12-08 — Afterwards

The shot itself was removed the same day: from the swinging camera the characters read as boards. See [Our characters turned into boards in the kill shot](/en/blog/2026-12-08-voxel-roguelike-kill-shot-removed/).
