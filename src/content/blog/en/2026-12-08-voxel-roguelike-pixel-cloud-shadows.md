---
title: "Cloud shadows in the pixel view: tried twice, lost twice"
date: 2026-12-08T03:21:49+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "Cloud shadows drifting over the floor on the beat, once at 78% and once at 90%. Both lost a blind comparison for the same reason: in a nine-cell grid game the checker floor is content, not backdrop."
---

Cloud shadows looked like the cheapest, most rewarding technique in David Holland's write-up: multiply a noise into the light and the land comes alive. In our pixel-art view it lost twice.

## Built in the view's own grammar

A soft shadow cut into art pixels gets a ragged band of in-between tones at its edge, so we built the clouds like our cast shadows: one flat tone of the floor's own hue, broad shapes a few cells across cut on the art-pixel grid, drifting one pixel at a time on the 0.4 s beat the units idle on, and only on the ground. The floor under a cloud kept 78% of its light (a unit's shadow keeps 45%).

![Before above, after below (78%): a broad band of shadow at the top left](/blog/voxel-roguelike-pixel-cloud-shadows/cloud-before-after.png)

## The same reason twice

Seven rooms, blind. The judge chose the picture without shadows: "a large dark band muddies the two-tone checker and sits behind the units". At 90% the result and the reason were the same.

![On the meadow the cloud's shadow overlaps the grass's own light streaks and is hard to read as a shadow](/blog/voxel-roguelike-pixel-cloud-shadows/cloud-meadow.png)

When the reason does not change with the strength, strength is not the problem. There was no third round.

## Why it works there and not here

Holland's camera travels over a wide field: the ground is backdrop and the shadows give it depth. Our room is nine cells wide and fits on one screen. The two tones of the checker are a few percent apart, and the player counts cells by that difference. A shadow over a quarter of the room erases it and puts the enemies standing there on a dark ground.

The judge also said the floor without shadows is "slightly flatter and less atmospheric". True. What we learned is that the floor is not where atmosphere can come from; the sky and the island around the room are.
