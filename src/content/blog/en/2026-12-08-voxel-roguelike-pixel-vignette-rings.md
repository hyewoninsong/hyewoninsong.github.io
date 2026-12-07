---
title: "A vignette over a paletted pixel view turns into rings"
date: 2026-12-08T03:26:49+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "We darkened the corners of the pixel-art view two ways. Inside the palette the sky became rings of unrelated colours; over the palette it left a halo band round the island. Both are out."
---

A vignette is the finishing touch of the night scenes in David Holland's write-up: darker corners, eyes to the middle. In our pixel-art view it turned into rings both times.

## First: darken inside the palette

Each room has 48 colours and every art pixel takes the nearest one. To keep that rule we lowered the lightness before the match, in three rings of whole art pixels.

![No vignette](/blog/voxel-roguelike-pixel-vignette-rings/vignette-none.png)

![Darkened inside the palette: the corners of the sky became grey, teal and tan rings](/blog/voxel-roguelike-pixel-vignette-rings/vignette-in-palette.png)

This one came out on sight. A slightly darker sky blue is not in the palette; the palette holds only what is in the room, so the nearest entry is a rock's grey or a unit's teal.

## Second: over the palette

Then we darkened after the match, at 14%. The hues are right, and the picture has more than 48 colours.

![Left: none. Right: over the palette. A bright room above, the dark cave below](/blog/voxel-roguelike-pixel-vignette-rings/vignette-none-vs-rings.png)

It barely shows in the cave; in bright rooms there is an oval band round the island. It lost blind: "concentric halo rings ... banding around the island in every room".

## Soft things have no way into a pixel view

A vignette works because it is soft: you cannot say where it starts. A pixel view takes soft things in steps or in dither. Steps are rings, and dither we had already tried on the sky and the floor and taken out. Our room is also an island in the sky, so every corner is the largest, flattest gradient on screen.

The judge's note on the loser is fair: without it "the backdrop is a bit flatter". Pulling the eye in is worth doing, in how each room's sky is coloured, not in a post pass.

## After all eight

Three of the eight stayed: effects in held pictures, water in level strokes, ground decor in the ground's light. Each puts something that already existed onto the grid and the beat. What lost were the things laid over the picture: cloud shadows, a vignette, harder shadows.
