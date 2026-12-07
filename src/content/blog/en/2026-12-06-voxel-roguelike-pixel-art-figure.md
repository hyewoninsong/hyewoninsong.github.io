---
title: "Drawing a rough 3D character as pixel art — the smeared texture was not the generator's fault"
date: 2026-12-06T12:34:31+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "A chibi character generated from drawings looks rough up close. We tried hiding that by drawing the whole screen in coarse pixels, ran a simplified two-head figure from concept to game, and found the smeared texture came from our own colour cleanup, not from the generated mesh."
---

The [previous post](/en/blog/2026-12-05-voxel-roguelike-character-parts/) ended with a fused chibi mesh moving in the engine, rough when seen close. This time the question changed: instead of polishing it further, draw the screen as pixel art so the roughness never shows, and get a retro look with it.

## Pixel art on the character alone looks pasted on

The first try drew only the character as pixel art: render it in a small viewport of its own, show that picture on a card facing the camera, about 31 pixels per cell, with a one-pixel dark outline.

The first result was noise, because shrinking a busy texture makes each pixel's colour a matter of chance. Rendering four times larger and picking, per cell, the sample closest to the cell's mean fixed the shapes. Reducing the palette made it worse: the grey shading swallowed the red clothes.

It still looked wrong. A coarse character on a smooth floor reads as a sticker.

## Rendering the whole world small is the right way

So the whole game view is rendered small and scaled up by a whole number with hard pixels, with anti-aliasing and the thick outline off. Character, enemies and floor share one pixel size and read as one scene.

![The whole game view at two screen pixels per art pixel. Character, enemies, flowers and trees share the same pixel size](/blog/voxel-roguelike-pixel-art-figure/world-pixel.png)

To stop pixels from shimmering when the camera moves, the camera position snaps to the pixel grid. That is in, but not yet checked in motion.

One thing became clear here. The earlier character loses its face at this size, because its eyes are smaller than a pixel. Whether a figure reads as pixel art is decided at the drawing, not at the mesh.

## A figure for pixel art starts with a different drawing

The new sheet asks for two heads tall, a big head, short thick limbs, flat colour, a thick outline and large dark eyes. Its front and back views became a mesh in 14 minutes, 166,000 triangles.

Reduction did not go as before. Welding and collapsing stalled at 97,000 triangles in 103 pieces. A fresh surface (voxel remesh) followed by a collapse gave one piece of 7,978.

The generated head was far deeper than wide, so a camera looking down saw only the crown. Squashing the head depth to 0.72 and tilting it up 50 degrees showed the face. Eight bones were enough for idle, move, attack, hit and die at this size.

## The texture was ruined by the cleanup we added

The first version in the game had a smeared texture: dark blotches in the hair, saw-toothed edges on the clothes. We assumed the generator painted it that way.

![Top row: generated colour carried over. Bottom row: snapped to ten colours with speckle removal. In the side views of the bottom row the face and legs break into fragments](/blog/voxel-roguelike-pixel-art-figure/smeared.png)

Rendering the untouched output said otherwise. Its colour areas were clean; the flaws were hairline seams and a face skin painted too dark.

![The untouched generated mesh. Hair and clothes are clean; only the face skin is dark](/blog/voxel-roguelike-pixel-art-figure/untouched.png)

The damage came afterwards. Automatic unwrapping of the reduced mesh makes hundreds of tiny UV islands. Snapping the texture to ten colours and running a neighbour-majority filter on it pulled colour across island borders, and clean edges became teeth.

The fix was to do less: carry the generated colour over as it is and repair only the face. Dark skin tones on the head are recoloured to the leg skin colour, and the front drawing is projected only inside the box its face skin fills.

![The repaired texture: front, three-quarter, side, back, and two close views of the face](/blog/voxel-roguelike-pixel-art-figure/kept-colours.png)

One separate render of the intermediate result would have caught this. We looked only at the final screen and blamed the first step.

## Where it stands

At native resolution and at two-times pixels the face is clear. At three times the eyes blur, probably because the downscaled copies of the texture mix the small islands; that is not confirmed.

![The same character in the game, enlarged: native, two-times pixels, three-times pixels. The eyes blur at three times](/blog/voxel-roguelike-pixel-art-figure/three-modes.png)

Limbs are still thin, motion has only been checked as still poses, and the soft floor and shadows do not read as pixel art. When this was written the pixel view was a development option. It is now a view the player switches on and off; the [next post](/en/blog/2026-12-07-voxel-roguelike-pixel-view-blind-pair/) covers how it was tuned.
