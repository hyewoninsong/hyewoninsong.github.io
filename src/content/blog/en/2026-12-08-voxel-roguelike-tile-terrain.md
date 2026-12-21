---
title: "There is no tile sheet — how each cell reads its neighbours to build the terrain, and the skill we wrote from it"
date: 2026-12-08T18:05:56+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "The terrain in this game has no tile atlas. Each cell gives its four edges and four corners a code from its neighbours, and a mesher plus one shader turn the codes into round corners, grass rims and cliffs. The full set of rules, the one meeting we fixed three times, and the skill that now holds it all."
---

The map is a grid of stacked blocks, but on screen it reads like a hand-drawn tileset. No tile was drawn. Each cell looks at the cells around it, decides "cliff here, round corner there, grass spills over stone on this side", and shape and paint follow from that alone. After fixing one meeting three times, the rules are solid enough to reuse, so we wrote them down as a skill.

This room holds every way two cells can meet. Every picture below is cut from it.

![A room with every case: a lone block, a 2x2 plateau, an L, two blocks touching diagonally, a two-level step, a stone floor, a stone block, a pond, blocks standing at the cliff edge](/blog/voxel-roguelike-tile-terrain/overview.png)

## Draw outlines, not cells

Draw a grid cell by cell and the grid shows: a line at every cell boundary, a right angle at every corner, one colour on every wall. A tileset artist draws outlines instead — the edge of a plateau, the bank of a pond, grass hanging over a cliff. So the first rule: where the same block continues on the same level, nothing is drawn at the cell line.

## One code per edge

| Code | When | What is drawn |
|---|---|---|
| none | same block, same level | nothing |
| cover change | another material on this level, and this cover wins | a strip of cover lying on the neighbour, with a tufted edge |
| drop | the neighbour is empty on this level | a wall, and a rim wrapped over its top edge |
| rise | a block stands on the neighbour | a contact shadow on this top |

Soft covers (grass, snow) win over hard ground; between two soft covers the lower block id wins. Only the winner draws, so no boundary is drawn twice or not at all.

## Three cells decide a corner

| Both sides | Diagonal | Shape |
|---|---|---|
| both empty | any | outer corner: a quarter circle |
| both solid | empty | inner corner: a concave fillet in the empty diagonal cell |
| one solid | solid | inner corner: the fillet goes in the empty side cell |
| otherwise | | the outline runs straight through |

![Left to right: a lone block, a 2x2 plateau with one outline, an L whose inner corner is filled round, two blocks touching diagonally that stay separate](/blog/voxel-roguelike-tile-terrain/corners.png)

Read the same table with "cover change" for empty and "same cover continues" for solid, and you get the outline of grass against stone on level ground. One table makes both outlines.

## A cover lies on top

Grass is not the block's colour; it is something laid over the block. It hangs over a cliff and spills a little over the neighbouring material, and the shader cuts the hanging edge into tufts. A hard block gets a light lip and nothing hangs.

![Left: a stone floor in the grass, grass spilling over it in tufts, corners round. Right: a stone block with only a light lip round its top](/blog/voxel-roguelike-tile-terrain/covers.png)

Water counts as a cell one level lower. Banks round their corners as usual, and the water fills what the rounding cuts off.

![A pond in the grass with a round bank and an unbroken grass rim](/blog/voxel-roguelike-tile-terrain/pond.png)

## Everything along an outline comes from world position

Two cells join without a seam because both compute from the same facts, not because they know each other. The wobble that keeps outlines from being ruler-straight is one function of world position, shared by the mesher and the shader. Tufts and rock strata are drawn by distance along the wall, in world coordinates. When south and west walls once counted that distance from each cell's own corner, tufts and strata restarted at every cell line facing the camera.

## One face must be one face

Raise a block on the edge cell of a cliff and its front stands in the same plane as the cliff below. The block was judged "both sides empty, so round", while the cliff under it ran on straight, and the rounding uncovered a crescent of the lower block.

![Before: the plateau's lower corners are round, and grass from the lower ground pokes into the brown wall as a spike on both sides](/blog/voxel-roguelike-tile-terrain/flush-before.png)

We first hid the gap by carrying the neighbour's grass rim on under the block, thinning out — a green spike in a brown wall. A round end and a wall-coloured patch were tried next. The third fix removed the cause with one more line in the corner table: even with both sides empty, **if one level down one side is solid and the other empty, the corner stays square**, because the wall below continues past it.

![After: the plateau's front and the cliff below are one straight brown face; the neighbour's grass rim ends at the plateau's side](/blog/voxel-roguelike-tile-terrain/flush-after.png)

Two leftovers went with it. The block's side wall stuck out past the cell line because of the wobble, so its push now fades to zero at that corner. And a grass block and the dirt block beside it had slightly different wall colours, drawing a vertical line down the cliff; walls now take the colour of what lies under the cover.

Wall tone changed too. The cliff used to be two flat values split at a fixed height. Now tone depends on world height only: lightest at the highest block, darkening toward the foot of the island, the same at the same height in every cell.

![A two-level block beside a one-level block: the higher wall continues the lower as one face, darkening downward](/blog/voxel-roguelike-tile-terrain/step.png)

In the pixel-art view the same slope is stepped, one tone per course, because a smooth gradient cut into art pixels turns into noisy bands.

![The plateau at the cliff edge in the pixel-art view: its front and the cliff are one face, one tone darker per course going down](/blog/voxel-roguelike-tile-terrain/pixel.png)

## Why we stopped defending round corners

Squaring that corner was on the table from the first fix and was turned down for leaving the only hard vertical edge in the terrain. Three layers of patches were built to protect that reason. The person looking at the screen preferred the hard edge to grass or gaps on a wall. When a rule gives an awkward result in one case, the rule is wrong there; a line in the table is cheaper than a device that hides the result.

## What the skill holds

- **The tables**: edges, corners, the flush rule, everything that runs along a wall, and what was built and removed, with reasons.
- **A build order**: nine steps from level height to water, each with what must be visible when it is done.
- **The case map**: a script that writes the room above and lists, per case, the cells and what to look for. Shoot it before and after every rule change; one line in the corner rule touches every case.

It also has a symptom table — nine entries from this round, such as "pattern restarts at every cell line: distance counted per cell".

## What is left

The lower ground's grass rim still ends in a straight cut at the block's side. When a meeting turns up that the case map does not hold, the case goes into the map first.
