---
title: "Black outlines in the pixel-art view: the same lines that lost before won this time"
date: 2026-12-08T00:00:52+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "Units and props in the pixel-art view now get a one-pixel black outline. Deciding the line per art pixel, instead of drawing it and cutting it, is what won. Of five ideas read from reference screenshots, two stayed; of three more from sharper shots, the shadows, and outlines in the thing's own deep colour, which lost its blind pair but went in."
---

In the pixel-art view every unit, pillar, rock and door is now closed by a black line one art pixel wide. In a phone recording the hero had no line at all and white pillars melted into the white floor.

## One line closes every unit and prop

Before on top, after below. The line closes at the feet too, and parts of a different colour (hood and face, robe and sash) get a line between them.

![Three enemies and a pot in a temple room. On top the outlines are patchy and the pot sinks into the floor. Below, everything is closed by a black line one art pixel wide](/blog/voxel-roguelike-pixel-outline/room.png)

## Decide the line per art pixel, don't draw it and cut it

In the [previous post](/en/blog/2026-12-07-voxel-roguelike-pixel-view-blind-pair/) a thicker unit outline and crease lines both lost a blind comparison. What won now is the same line, made in a different place.

Before, a 5-pixel line was drawn at full resolution and left to survive the cut into art pixels. Each art pixel votes over nine samples, so a line covering part of a block is in or out block by block: broken lines, stray dots in faces, and no line at all where feet touch the floor (no depth step).

Now the outline pass knows the art-pixel grid and decides once per art pixel, painting the whole block in one ink.

- **What a surface is goes into a channel nothing reads.** The toon shader ignores roughness, so units and props write their unlit colour there as one number; the ground stays at 1. Screen colour cannot be used: every shadow edge would become a line.
- **The outer line goes outside the figure**, on the ground pixel next to it. A figure is about 13 art pixels wide; an inside line costs it two columns.
- **An inner line only where a part has a pixel to spare.** The line between two colours takes one pixel of the darker one, and only if the same part continues on the other side of that pixel.

Without the last rule (top) the blue of the sword turned into line. With it (bottom) the blade keeps its colour.

![Close-up of the hero's sword. On top it is only white and black with stray purple dots. Below, the blue of the blade and the yellow of the hilt are still there](/blog/voxel-roguelike-pixel-outline/sword.png)

Pebbles and petals are written as ground. At first every pebble got a ring.

## Of five ideas from reference screenshots, two stayed

Reading how a well-made top-down pixel-art game uses lines: black only on characters, props lined in a deep shade of their own colour, inner lines in a shade of the paint, little or no line on things lying on the floor, a light row on the top edge of blocks. Each went in alone and was compared blind against the current view.

| Tried | Result | The judge's reason |
|---|---|---|
| A deep shade of the paint where colours meet | 2 losses, 2 ties, kept | The losses came from the palette, not the lines (below). Fixed: "hard to tell apart at play size, a little less busy up close" |
| Props lined in their own deep shade | lost | Reads as several inks; units separate less from the floor |
| A light row on block tops | removed before judging | The terrain shader already draws that band |
| No line round slabs lying on the floor | won | Black frames round trap plates drew the eye before the units did |

Tinted inner lines, top to bottom:

![A slime and a cactus in a desert room. On top every line is black. Below, the cactus is lined in dark green and there are maroon and brown pixels beside the enemy's head](/blog/voxel-roguelike-pixel-outline/tint.png)

Props in their own shade (bottom). To the author the units stood out more; the judge read it the other way.

![White pillars on an island. Black lines on top, dark grey lines below; the floor edge is black in both](/blog/voxel-roguelike-pixel-outline/props.png)

The one that won outright: a trap plate lying flat is a mark on the ground, not a thing.

![A room with trap plates. On top each pink plate has a heavy black frame. Below there is only the pink border and the characters carry the darkest line](/blog/voxel-roguelike-pixel-outline/traps.png)

## Line colours were taking palette entries

The second loss was not about lines. The judge called the pictures "nearly identical" and pointed at red trap plates. They should be pink.

Each room gets 48 colours. Five new dark line shades meant five more merges of the closest pair, and the closest pair left was the traps' pink and a scarf's red. Picking the palette from frames where every line is still black, and tinting afterwards, lets the shades fall on darks the room already has. That version tied.

## Black outside, a deep shade where colours meet

The tie went back in. In sharper reference shots only a character's outer line is the darkest thing; inside, a tunic is lined in dark green and hair in dark brown. So the rule splits: ink for outlines and overlapping parts, a deep shade of the darker paint where two paints meet inside one thing.

The palette problem is solved by giving the shades room of their own. The room's 48 colours are picked from frames where every line is black; then the pixels that were black and are now a colour are collected and up to eight line shades are picked from them. A shade can no longer push out a colour of the room.

All ink on top, split below: the black bar across the face is brown now.

![Close-up of a bandit and a pot. On top every inner boundary is black. Below, the line under the headband, the beard and the collar are dark brown and only the outer line is black](/blog/voxel-roguelike-pixel-outline/deep.png)

The blind pair tied again: indistinguishable at play size, a little less busy up close. Not worse, and the intended direction, so it stays.

It also shows why the reference does not carry over as is. Its characters are 24–32 pixels tall on hand-picked tiles; a tree differs in hue from the grass and a soft line is enough. Ours are about 20, and a white marble pillar stands on a white marble floor. The black line is what separates them.

## Sharper references gave three more ideas, and two stayed

Enlarging sharper shots of the same game showed three more differences.

| Read from the reference | Result here |
|---|---|
| A cast shadow is one hard-edged shape in one tone, the floor's colour at about half | tie, kept |
| The outer line is a very deep shade of the thing's own colour, not one black | lost, kept anyway |
| The top edge of a prop, just inside the outline, is a tone lighter | removed on sight |

**Shadows.** Ours had a soft edge, which becomes a ragged band of in-between tone once cut into art pixels, and were barely darker than the floor because the ambient light is strong. In the pixel view the edge is now hard and the shadowed floor is 45% of the lit floor. Subtracting sunlight below zero with one number turned shadows on white marble navy, since what remains is the ambient colour; the amount is now worked out per channel from the room's ambient and sun colours so the hue stays.

Before on top, after below.

![Close-up of a goddess and the hero. On top the shadows are faint with in-between tones at the edge; below they are one deeper, hard-edged tone](/blog/voxel-roguelike-pixel-outline/shadow.png)

The blind pair tied: no difference found at play size. Up close it is one clean shape and nothing got worse, so it stays.

**Outer lines in the thing's own hue.** Every outer line took the hue of what it surrounds at one fixed darkness. A first build that simply multiplied the colour left pale things with pale lines.

One ink on top, own hue below.

![The same scene. On top every outline is black; below the teal body has a dark teal line, the red scarf a maroon one, brown hair a dark brown one](/blog/voxel-roguelike-pixel-outline/outer.png)

It lost: "an even one-pixel line with fewer stray dark dots" for the ink, "heavier, more broken dark clusters" for the tinted one. Outer line, inner line and overlap line became three different darks inside a 20-pixel figure.

It went in anyway. The judge also called the full rooms nearly identical; the difference is a matter of taste up close, and a line that belongs to what it surrounds is closer to the look we were after. The line round a part in front of another now takes that part's colour too, which removes one kind of dark. Only lines that belong to no thing, the island's edge and steps, are still black. Line shades get twelve palette entries instead of eight.

**A light top edge.** One row under the outline, a tone lighter. The lighter tone has no palette entry and lands on an unrelated one: the top of a cactus turned pink.

![Close-up of a cactus on a rock. In the lower picture its top row has turned pink](/blog/voxel-roguelike-pixel-outline/toplight.png)

All three turned on the same thing: a new tone first has to land somewhere in the palette, and a figure has no pixels to hold it. The floor does.

## Where it stands

Lines are the deep colour of what they surround; only terrain edges are black. Characters with many small parts are still busy inside: more boundaries than pixels, which is a job for the models. The pass now reads fifty texels per screen pixel instead of ten in this view, and frame time on a phone has not been measured yet.
