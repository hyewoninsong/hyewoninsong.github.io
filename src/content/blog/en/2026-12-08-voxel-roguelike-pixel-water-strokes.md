---
title: "Water in the pixel view, redrawn as level strokes"
date: 2026-12-08T03:23:49+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "A smooth wave cut into art pixels became L-shaped blobs and blinking dots. We place one-pixel-high strokes on the grid and slide them a pixel a beat. It won a blind comparison and shipped."
---

Ponds and lava in our pixel-art view now carry level strokes: one art pixel high, three or four long, each row sliding left or right one pixel a beat.

## The water kept time but kept its 3D shape

Our water is a product of sines: light and dark streaks running at a slant. The pixel view already updated it only 8 times a second, but the shapes were untouched, and a slanted streak cut into art pixels is an L-shaped blob, a two-pixel square or a lone dot.

![Before above, after below: blobs and squares become level strokes one pixel high](/blog/voxel-roguelike-pixel-water-strokes/water-before-after.png)

In David Holland's write-up water has refraction, planar reflections and wave lines aligned to the screen. The first two are too much for our screen size and for a phone. We took the third idea: wave lines follow the screen, not the world.

## Placing strokes instead of cutting streaks

The strokes are placed on the art-pixel grid from the start. The surface is tiled 9 by 3 art pixels; one random number a tile decides whether there is a stroke, where, and whether it is 3 or 4 long. About one in five is light and one in seven dark. Each row has a direction and moves one pixel when the beat passes, the same 0.4 s beat the units idle on. The water's own 8-a-second clock is gone in this view; the whole room moves on one beat.

## A narrow win

Seven rooms plus close-ups of water and lava, blind. The judge picked the new one by a small margin: "thin level strokes", against "stubby stepped blobs that read closer to specks".

The old one did one thing better: its marks varied more seen from afar. Our strokes are all one pixel high. Mixing in two-pixel strokes risks blobs again, so they stay as they are. With the view off the water is the flowing streaks it was.
