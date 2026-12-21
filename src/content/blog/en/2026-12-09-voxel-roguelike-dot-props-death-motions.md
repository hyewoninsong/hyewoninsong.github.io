---
title: "Trees and the exit gate redrawn as pixel models, and enemies that burst instead of lying down"
date: 2026-12-09T02:29:27+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "The characters were authored pixel by pixel; the scenery was smooth meshes cut into blots, and a dying enemy was a flat board tipping over. Eleven props and the gate are now drawn the way the cast is, and a death is staged by kind of body before it breaks into pieces of its own colours."
---

The trees, rocks, lanterns and the gate to the next room are now pixel pictures at the same pixel size as the characters. Enemies no longer lie down to die: they are thrown back, splat or crumble, break into pieces of their own colours, and the cell is empty within half a second.

## The scenery was a different kind of picture

A character in this game is a small 3D model drawn one texel to one pixel of the screen, 16 pixels to a cell. The scenery was smooth meshes of balls and tubes, turned by a random angle per cell. Cut a turned smooth mesh into pixels and nobody has chosen a single one of them: the lantern and the obelisk were blots, the banner a dark line.

Before above, after below, on a map that holds all eleven props on the floors they stand on.

![The eleven props before and after. Above, smeared lumps; below, pixel pictures: a berry bush, mossy rocks, a gold-banded column, a lit stone lantern, a banner with a red emblem](/blog/voxel-roguelike-dot-props-death-motions/props-before-after.png)

- **Props are pixel models.** The front is written as rows of characters and the builder cuts it out and gives it thickness. Ids and rules did not change, so no map did.
- **Never turned, never resized.** Either puts texels between pixels. One prop in two is mirrored instead, and bush, rock and bamboo have a second picture, picked by the cell.
- **The shadow has its own caster.** A picture 3–5 pixels deep throws the shadow of a board, so an invisible copy 2.5 times as deep casts it.
- **Nothing is the colour of its floor.** The grey rock became warm and mossy, the white column got gold bands, the tan obelisk became red sandstone.

## A lock says shut

The old gate was boxes stacked in code; shut and open differed by a brown panel. Left: the old gate. Middle: the new one, shut. Right: after the room is cleared.

![Three gates: a grey slab with a brown panel; a stone arch with banded plank doors and a gold lock; a lit doorway with a gold arrow above](/blog/voxel-roguelike-dot-props-death-motions/gate.png)

A first version had lamps on its shoulders and a wide doorstep. Shut, the lamps read as ears and the step as a plinth: a tombstone with ears. They went.

## Depth is a lid on top of the picture

The camera looks down at 50 degrees, so a picture's depth shows as a lighter band above its top edge. Three things lost here:

- A crown 7 pixels deep with rounded corners from above: every row stepped back differently and the front turned into a checker pattern.
- Depth 7 without the rounding: every tree, rock and capital wore a pale lid. 3–5 reads as a lit rim; a lump is two or three shallow cut-outs at different depths.
- Bamboo with round leaf clumps read as broccoli, with a leaf at every node as a shrub. What held: three canes 3 pixels wide, a dark ring per node, one small tuft each.

A judge who did not know which picture was which preferred the new set three times (its own scores: 3.25 → 3.88, 3.00 → 4.00, 2.88 → 4.00). A separate critic went from 3.12 to 3.50, short of the 4.2 that counts as a pass.

## Lying down looked like standing

The death clip tipped the body 90 degrees onto its back. A character is close to a board 13 pixels wide and 5 deep, and from 50 degrees above a board on its back looks much like one standing. Frames every 1/15 s, time running downwards:

![The old death clip: figures tilt and end as flat boards; the humanoids seem to stand with arms spread](/blog/voxel-roguelike-dot-props-death-motions/death-before.png)

The view now stages the death by kind of body. No rule changed and no model was rebuilt.

| Style | Who | What happens |
|---|---|---|
| Knock | humanoids, beasts, player-drawn creatures | thrown back from the blow, bursts in the air |
| Splat | slimes, octopus, puffer | springs up, slams into a puddle |
| Drop | flyers | spins down and bursts on the ground |
| Crumble | skeleton, golem, boulder, bronze man | sinks in three steps, throwing rubble |
| Fade | ghosts, shadow | shrinks as it rises; no pieces, no shadow |

![The new deaths: a white flash, then each enemy is thrown, flattened or sunk and scatters into four or five blocks of its own colours](/blog/voxel-roguelike-dot-props-death-motions/death-after.png)

## What is left

The fence and the traps are still boxes built in code, a room of one prop repeats two pictures, and the pieces of three styles differ by colour only. Pieces taken from the model itself (a skull that rolls) come next.
