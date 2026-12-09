---
title: "Attack warnings are one zone that starts under the attacker, not a square per cell"
date: 2026-12-09T12:14:39+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "The red floor warnings were messy, their frames were uneven, and nothing said whose attack they announced. Now one line goes round every cell an enemy will hit and round the enemy's own cell. The uneven frames came from a 1.4-pixel border; a see-through fill failed in two places and became a hatch."
---

The cells you will be hit on next turn are now one shape per enemy. A spear thrust is a single bar that starts under the enemy holding the spear. Before, every cell had its own red frame with a dark middle, and a tester called the result "a game of dodging indicators".

## Three squares became one bar

Before: Athena, on the left, is about to thrust three cells to the right. The hero hides the middle one. Nothing ties the squares to her, and the top of each frame is thicker than its bottom.

![Pixel-art marble floor. A red square with a dark middle on each side of the hero; the top border is thicker than the bottom](/blog/voxel-roguelike-attack-zone/before.png)

The same turn now.

![The same scene. One red line runs from Athena's cell across three cells to the right; the three cells are filled with a light diagonal hatch and the floor shows through](/blog/voxel-roguelike-attack-zone/after.png)

- **One zone per enemy.** One line goes round all the cells it will hit, joined where they touch.
- **The line also takes in the attacker's cell**, with no fill there. A thrust reads as coming out from under the one who thrusts.
- **Hit cells get a light diagonal hatch.** The dark middle read as a pit, and it was the loudest thing on screen.

With two enemies announcing at once: the lower zone is lightning that Zeus, top centre, called onto the hero's cell. A zone that lands far away does not touch its caster, so the caster stands in a ring of the same red.

![Athena's bar starts under her; the lightning zone below is a separate shape, and Zeus at the top stands in a red ring](/blog/voxel-roguelike-attack-zone/two-attackers.png)

## We did not announce less

The game has no "wait" input, so an attack that is not announced is simply a lost heart. The information stayed; the drawing got quieter. A corrected frame per cell would have fixed the thickness but not the scatter. A dotted line from a far caster to its zone would have put more ink on the floor, which was the complaint.

## The frames were uneven because they were 1.4 pixels wide

A frame was 0.09 of a cell. A cell is 16 art pixels across, so that is 1.4 pixels, and 1.1 along the depth axis because the camera looks down at 50 degrees. The pixel-art view cuts a full-size render into blocks and lets each block vote for its colour, so a 1.4-pixel stripe comes out as one row or two depending on where it falls.

The fix: sizes in whole art pixels (margin 1, line 1; a pixel along depth is 1 / sin(50°) longer on the ground) and edges snapped to the grid in screen space. The camera already moves a whole art pixel at a time, so a snapped mark stays snapped.

## A see-through fill failed twice

- **The outline pass paints over it.** It copies the screen before anything transparent is drawn, then redraws the whole frame.
- **The colour is not in the palette.** The room's 48 colours are picked from a frame with no warnings on it; marble tinted red maps back to marble.

So the fill is a hatch in the line's own red, one art pixel in four. It also looked broken at first: the dev flag used for screenshots runs at 13 art pixels per cell, the player's view at 16, and a 16-pixel pattern on a 13-pixel grid is moiré. Check in the player's configuration.

## What is left

The dash landing marks still use the old nested squares. And the real answer to "too many indicators" is on the enemies, not the floor: a pose that announces the attack would let the floor say less.

## 2026-12-09 — Zones now run down steps and cross gaps as a line

The one-piece zone was only one piece on flat ground. Every cell was drawn flat at the top of its column, which broke in two places.

**Steps.** Athena's thrust reaches a cell one level down. Nothing was drawn on the face of the step between, so the frame stopped at the edge and started again lower. Now a zone that steps down towards the camera runs down the face with its line and hatch. Before on the left, now on the right.

![Pixel-art Phalanx Stair. Left: the step face between the upper hatch and the lower notch is empty. Right: the red side lines and hatch run down the face into the notch](/blog/voxel-roguelike-attack-zone/step-face.png)

On the face the pattern is drawn flatter, so it reads as a wall and not as more floor: each row moves one or two pixels sideways (1.5 on average) instead of the floor's one. The pink chevrons of a pull or a gust follow the same rule.

**Gaps.** Medusa's gaze crosses the empty cells between the piers. An empty column has height 0, so that part of the zone lay at the bottom of the gap, a hatched floor floating halfway down the piers. Now a gap is drawn at the height of the floor the attack lands on beyond it, as the line alone: nobody can stand there, so there is nothing to fill. An attack that drops to a lower floor runs down the cliff first, then crosses.

![Top, before: a dark blue hatched slab floats low between the piers. Bottom, now: a red outline crosses between the pier tops at Medusa's height](/blog/voxel-roguelike-attack-zone/gap-line.png)

A projected decal was the first idea, since it follows the ground by itself. But it is a texture, not geometry on the pixel grid, and it cannot write the ink channel the outline pass reads. The ground only changes between turns and the marks are rebuilt every turn, so geometry that follows steps and gaps was enough.

### Four things that got in the way

- **The face mark was hidden.** The terrain mesh rounds cliff tops outwards by up to about 0.14. Moving the mark 0.25 along the camera's view takes it out of the rim without moving it on screen.
- **Lines over the gap came out black.** The outline pass inks a ground pixel whose neighbour is sky. A one-pixel line with sky on both sides is all edge.
- **Turning off depth let the sky cover it.** The sky is drawn after opaque geometry, wherever depth is empty. The gap part is now marked as a prop instead, which the outline pass rings in deep red and leaves red inside.
- **Chevrons broke at the fold.** The flatter face pattern first had its own 6-pixel period and met neither floor (left). It now keeps the floor's 4-pixel period, starts where the floor above ends, and advances a whole number of periods so it meets the floor below too (right).

![Close-up of pink chevrons on a step face. Left: they do not line up with the floor above or below. Right: the arms run from the upper floor down the face into the lower floor](/blog/voxel-roguelike-attack-zone/fold-chevron.png)

Still open: a step along x is seen edge-on by this camera, so it gets no face, and a sideways attack that changes level shows one break.

## History

- 2026-12-08 — one zone per attacker instead of a square per cell
- 2026-12-09 — zones run down steps and cross gaps at the landing height
