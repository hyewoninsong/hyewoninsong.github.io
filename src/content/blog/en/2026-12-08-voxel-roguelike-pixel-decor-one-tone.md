---
title: "Flowers and grass in the pixel view take the ground's light"
date: 2026-12-08T03:24:49+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "A petal or a tuft is two or three art pixels, and shading it round its own form left one-pixel specks. Lit as the ground under it, a flower reads as one blob. It won a blind comparison."
---

A flower on the meadow of our pixel-art view is now one colour. It used to carry a grey-blue pixel beside each white petal.

## We were shading things three pixels wide

Flowers, tufts, pebbles and shells are small 3D meshes painted by the same toon shader as units, so each has a lit side and a shaded side. In the smooth view that makes a flower round. In the pixel view a flower is three or four art pixels across, and its shaded side is one pixel: a speck of another colour stuck to it, and a field of specks over the meadow.

![Before above, after below: the grey-blue specks are gone and each flower is one blob](/blog/voxel-roguelike-pixel-decor-one-tone/decor-before-after.png)

David Holland makes grass out of billboards and lights the whole tuft from its base so that it blends into the terrain. The idea is simple: a small thing takes the light of where it stands, not of its own form.

## One normal

Our flowers are not billboards, so in the pixel view only we point the normals of ground decor straight up. Every face of a petal then gets the light flat ground gets; it still goes dark inside a cast shadow. Tree crowns are left alone: thirty pixels wide, they need their two or three tones.

![Above: where we started. Below: with all three changes that were kept](/blog/voxel-roguelike-pixel-decor-one-tone/meadow-before-after.png)

## The judge quoted the owner

The new picture won narrowly: one side "draws them as larger clustered blobs", the other "leaves tiny scattered 1-2 pixel specks", which fits "nothing crushed or left as dots" less well. That phrase is what the game's owner asked of mobs and props a few days ago. It holds for decor too.

The cost: a few flowers are now white blotches, where the yellow heart did not get a pixel. That is for the flower model's size to fix, not the shader.
