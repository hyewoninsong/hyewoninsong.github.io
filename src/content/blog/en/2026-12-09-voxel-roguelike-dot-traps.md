---
title: "Redrawing spike plates and conveyors as pixel art: a picture you cannot turn gets one per direction"
date: 2026-12-09T13:13:00+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "The cast and the scenery were hand-placed pixels, but the six traps were still boxes and cones built in code, and they smeared in the pixel view. Each trap now has a picture per direction, step and state (34 models), and its warnings use the same zone as enemy attacks. Before-and-after shots for every trap."
---

Spikes, conveyors, arrow traps, flame vents, gates and crumbling floors are now drawn in the same pixels as the characters and props. From a single cell you can tell which way a belt carries, where an arrow trap shoots, and what goes off this turn.

## The traps were the last boxes on the map

After [the props and the exit gate were redrawn](/en/blog/2026-12-09-voxel-roguelike-dot-props-death-motions/), the traps were the only things left that looked different. They were boxes, cones and discs built in code and rotated to face their direction. The pixel view cut them into pixels by vote.

![Before: the belts merge into one dark band, and the flame warning is a flat orange square](/blog/voxel-roguelike-dot-traps/room-before.png)

![After: the same room on the same turn, with a drawn picture for each trap](/blog/voxel-roguelike-dot-traps/room-after.png)

## Trap by trap

In each pair the top is before and the bottom is after, both at 2x.

![Gates: a dark disc becomes a ring in its own colour](/blog/voxel-roguelike-dot-traps/band-portal.png)

![Spikes: a grey plate becomes rusted iron with holes; tips show the turn before](/blog/voxel-roguelike-dot-traps/band-spikes.png)

![Conveyors: one merged band becomes belts with chevrons, one per cell](/blog/voxel-roguelike-dot-traps/band-belt.png)

![Arrow traps: a red tick becomes a chevron on the lid that points where it shoots](/blog/voxel-roguelike-dot-traps/band-arrow.png)

![Flame vents: the orange squares give way to the attack zone](/blog/voxel-roguelike-dot-traps/band-flame.png)

![Crumbling floor: drawn cracks; once stepped on it turns red and trembles](/blog/voxel-roguelike-dot-traps/band-crumble.png)

## You cannot turn a pixel picture, so draw every direction

Turning or scaling a pixel picture puts its texels between the screen's art pixels. So a trap stands exactly as it was drawn. It has one picture facing the camera, one facing away and one facing east, and west is east mirrored. The camera looks down and never sees a block's sides, so the direction is drawn on top, on the lid or on the belt.

Motion is also a set of pictures shown in turn. A belt has five per direction and moves one pixel per picture, six pictures a second. All traps in a room share one clock, so a row of belts moves together. That makes 34 models in all. They differ by only a few pixels, so a script writes them from one drawing.

![One turn: belts run; spikes, flames and an arrow go off together](/blog/voxel-roguelike-dot-traps/turn.gif)

## Warnings speak the enemies' language

Arrow lanes used to be red bars, and flame cells were orange squares. Now both use the [red hatched zone that starts at the attacker](/en/blog/2026-12-08-voxel-roguelike-attack-zone/), the same zone enemy attacks use. Whether a trap or a monster is about to hit, you stay out of the red hatch.

![The warning turn, the strike, and the turn after](/blog/voxel-roguelike-dot-traps/strike-sequence.png)

## On a top face, dark comes out light

The first spike plate was grey with three dark rows, and in the game they read as grooves between bricks. Its grey also made it a third grey slab next to the stone floor and the arrow block's lid. The gate's stone rim squeezed its colour ring down to a thin line. Top faces get the full sun, so even the palette's near-black shows up as mid-grey on screen. The fixes were holes two pixels deep in the darkest colour with a lit lip in front, a rust-brown plate, and a ring coloured all the way to its edge.

![Top: first pass. Bottom: fixed. Spike holes and gate rings](/blog/voxel-roguelike-dot-traps/iteration-spikes-gate.png)

## A blind comparison

A judge who did not know which side was new compared the before and after. The new version won, 2.1 to 4.0 on the same judge's scale. The judge called two things worse: the flame hatch is busy, and the gate rings are a little large. I kept the hatch, because it is the game's one attack sign. The smooth view shows the same pictures, just with smaller pixels.

![The same room in the smooth view](/blog/voxel-roguelike-dot-traps/room-smooth.png)

## What is left

At game size the gate's swirl is only a few white pixels. The crumbling floor relies on its cracks to stand apart from marble and paper floors. The meadow's fences are the last thing on a map still built from boxes.
