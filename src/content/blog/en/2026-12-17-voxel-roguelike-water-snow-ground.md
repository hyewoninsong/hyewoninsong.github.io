---
title: "Water splashes underfoot, and snow keeps every dent until the room ends"
date: 2026-12-17T11:49:05+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "We added shallow water you can wade through and snow that keeps footprints and dents. The depth lives in a small picture the shader reads, and no game rule changed."
---

The ground now answers you. Shallow water splashes when you step or strike, and snow keeps your footprints and the marks of every blow. Until now the floor was the same flat board wherever you walked.

## Ponds have a shore you can walk into

Deep water still stops anyone on foot. The new shallow water is ordinary floor that looks wet: you stand a tenth of a cell lower, so your feet go under.

![Before above, after below: the grass round the pond became a shore you can wade through](/blog/voxel-roguelike-water-snow-ground/pond-before-after.png)

Every step throws drops and sends out a ring. A dash or a blow throws more of them, further. Flying enemies disturb nothing.

![Landing a dash in the water. The white ring under the slime, top left, is a ripple](/blog/voxel-roguelike-water-snow-ground/splash-frames.png)

Six rooms have a shore now, all on cells that were plain floor before.

![Trident Quay on Olympus, with shallow water beside and in front of the marble path](/blog/voxel-roguelike-water-snow-ground/trident-quay.png)

![Nile Crossing in Duat: the near row of the river can be walked](/blog/voxel-roguelike-water-snow-ground/nile-crossing.png)

## Snow remembers the fight

Steps leave left and right prints in turn. A blow digs a hollow and throws snow, and a second blow on the same spot digs deeper.

![Snow flies where an attack landed; older hollows are still there](/blog/voxel-roguelike-water-snow-ground/snow-flying.png)

![Footprints, dark on the far edge and light on the near one so they read as pressed in](/blog/voxel-roguelike-water-snow-ground/footprints.png)

Nothing fades until the room ends, so the floor shows where you fought.

![The snowfield after a long fight](/blog/voxel-roguelike-water-snow-ground/snow-after-fight.png)

![The same effect in the Murim campaign's Mount Hua](/blog/voxel-roguelike-water-snow-ground/murim-snow.png)

## The depth is a picture, not geometry

Carving the mesh would mean rebuilding the whole room on every step, because the terrain is a single mesh. Instead each room has a small greyscale picture, 24×24 pixels to a cell, holding how deep each spot is worn. Steps and blows stamp ovals into it, and the terrain shader paints a blue floor, a darker far wall and a light near lip. The snow is flat; it only looks dented.

The contrast is low on purpose. Enemy attacks are announced on the floor, and the warning has to be read before the dent.

![A strike warning over older hollows: the red still reads first](/blog/voxel-roguelike-water-snow-ground/hollow-under-zone.png)

## No rule changed

Water could have slowed you and snow could have made you slip. In a game where one turn costs a heart, that means rebalancing every room with that floor, so this time it is looks only. A bot played the same rooms a few times before and after, and lost the same hearts in the same number of turns.

## The first drops looked like pebbles

They had a black outline.

![First version above, current one below: no outline, smaller drops](/blog/voxel-roguelike-water-snow-ground/drop-outline.png)

The material setting that keeps outlines off floor marks did nothing here. Our outline is also drawn wherever depth jumps, and a drop in the air is at a different depth from the ground. Making the drops transparent moved them after the outline pass: when the lines are drawn, the drops are not on screen yet.

## It works in the smooth view too

![The pond with the pixel-art view off](/blog/voxel-roguelike-water-snow-ground/smooth-water.png)

![The snowfield with the pixel-art view off](/blog/voxel-roguelike-water-snow-ground/smooth-snow.png)

We have not run it on a phone yet, so the cost of updating that picture there is still to be checked. Splash and snow sounds are still missing.
