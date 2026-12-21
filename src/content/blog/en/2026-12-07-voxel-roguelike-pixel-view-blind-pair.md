---
title: "Ten rounds on the pixel-art view, and the starting picture won three times"
date: 2026-12-07T09:05:00+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "We tried to raise our 3D-to-pixel-art view to the level of a well-made pixel game, in ten rounds of review and change. Five plausible improvements lost a blind comparison; what stayed is marks on the floor and joints on the cliff."
---

Press P during a run and the room turns into coarse square pixels in 48 colours. The pixel view from the [previous post](/en/blog/2026-12-06-voxel-roguelike-pixel-art-figure/) is now something the player switches on and off, and this time we tried to make it look better. Ten changes went in. Most came back out.

## Only the floor and the cliff changed

Before on top, after below. The floor has sparse small marks (tufts, cracks, pebbles) and the blocks show stone joints. Units and the checker that marks the cells are as they were.

![A desert room, before above and after below. The lower floor has small pebbles and cracks, and the stone blocks have joints](/blog/voxel-roguelike-pixel-view-blind-pair/dunes.png)

![A temple room, before above and after below. Short cracks are scattered on the grey floor and the checker still shows](/blog/voxel-roguelike-pixel-view-blind-pair/temple.png)

![The cliff under the island at twice the size. Above, a plain brown band; below, upright joints offset from course to course](/blog/voxel-roguelike-pixel-view-blind-pair/cliff.png)

The marks are drawn on the screen's pixel-art grid, one art pixel at a time. The floor shader is told how many art pixels a world unit covers, and a hash per six-pixel tile picks a tuft, a scratch or a pebble. Marks at any other scale are averaged away or turn into noise when the picture is cut into blocks.

## Five plausible improvements all lost

The target was five screenshots of a well-made top-down pixel game. Each round a fresh reviewer compared those with ours and ranked the gaps, and we fixed from the top. After five rounds we put the result beside the starting picture and asked a judge who did not know which was new. The starting picture won. Two more rounds, two more losses.

| What went in | Why it lost |
|---|---|
| Hard steps of light and hard-edged shadows | With a colour limit the steps land on unrelated colours; units turned dark and noisy |
| Outlines tinted by their surroundings, lines on creases | The line takes a different colour on every surface and breaks up |
| A unit outline one art pixel thick | Stray dark and red pixels in the face |
| Weighting hue over lightness when picking colours | The two tones of the checker merge and the grid disappears |
| Art pixels of 4 screen pixels in place of 5 | No gain a judge could name |

(The two outline rows went back in later, built differently, and won: the line is decided per art pixel instead of drawn and cut. See the [next post](/en/blog/2026-12-07-voxel-roguelike-pixel-outline/).)

Left is before; right is the hero in round ten with all of these in. To the author the right one looked "more like pixel art".

![The hero at twice the size. Left: clean areas of teal cloak and skin. Right: dark red pixels mixed into the face and hair](/blog/voxel-roguelike-pixel-view-blind-pair/unit.png)

Every losing change added information where there were no pixels to hold it. The floor has thousands of pixels and one job; a unit has about four hundred and must show a face, clothes and a weapon. Detail wins on the ground and loses on the figures. Even the floor marks lost at first, at one mark in four tiles, because they buried the checker; at one in seven they won. With the five changes removed, the fourth comparison was the first the new view won.

## The reviewers' score rose while the picture got worse

The gap reviewers scored us 5, 5, 5, 6, 6 out of 10. Over the same rounds the blind judge chose the starting picture three times in a row. A gap list only asks for more, and following it raises its own score, not the quality. Running five rounds without a comparison was the mistake. The loop now keeps one best picture, makes one change, compares it blind, and keeps or reverts; gap lists only supply ideas.

## Where it stands

Still far from the target. What reviewers named to the end: small characters with a readable face and pose, hand-made tiles and dense props, shadows as one flat shape. The first two cannot be reached by the step that cuts the screen into pixels. They are model and map work, and characters come first.
