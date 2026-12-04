---
title: "From one picture to a high-poly mesh, on one Mac with local models only"
date: 2026-12-04T21:02:24+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "We stopped drawing four-view concept sheets as SVG, took one front picture from a local image model as the concept, and generated the high-poly mesh with a local image-to-3D model. The cracked meshes turned out to be an export problem, not a model problem."
---

We are trying adult proportions for the game's characters. This is the first stretch of that work, concept art to high-poly mesh, done with models that run on a single 32 GB Mac. Nothing here is in the game yet; it is a record of how far it goes.

## The exact sheet was flat

The first plan was a studio in miniature: a concept artist draws a four-view sheet, a modeler builds from it, and a separate reviewer session scores every stage. The sheet was drawn as SVG, so heights and outlines matched to the pixel.

![The four-view sheet drawn as SVG: front, back, left and right agree exactly, but lines and fills are plain](/blog/voxel-roguelike-picture-to-mesh/svg-sheet.png)

Measurements never failed in four rounds. Review scores moved from 3.25 to 3.50 and stopped. Accurate and flat: more rounds do not add the line and the face of an illustration.

## The image model does the face

A local image model is the opposite: one picture with real finish, and no way to keep four views the same character. We picked Animagine XL 4.0 because its licence allows commercial use of generated pictures; NoobAI-XL does not, so it was a comparison only.

![One front picture from the image model: a silver-haired fox-eared shrine maiden with her arms apart](/blog/voxel-roguelike-picture-to-mesh/look-front.png)

Two things about prompts. The text encoder reads 77 tokens, so a long tag list cuts off the character, not the layout. And naming a plant or a place brings scenery: a "rice ornament" grew a rice field.

## One picture instead of four views

A four-view sheet exists so the modeler does not invent the back. If an image-to-3D model builds the volume from the front picture, the sheet is not needed. The picked picture is the concept, and the high-poly stage becomes cleaning up a generated mesh.

| Model | Time | Peak memory | Result |
|---|---|---|---|
| TRELLIS.2 | 6–7 min | about 21 GB | Reasonable shape; silver hair came out brown-mauve, soft face |
| Pixal3D | 10–15 min | about 29 GB | Follows the picture: hair colour, face and costume stripes as drawn |

Pixal3D projects the picture's pixels onto the shape, so what the picture shows is exact and what it does not show has no colour. Hunyuan3D was left out: its licence does not cover South Korea.

## The cracks came from the export

The first meshes from both models were cracked and speckled. They were real holes: more than 30,000 open edges after welding. The Mac port skipped the remesh step and cut the 4.78M-face raw mesh straight down to 200k.

| Export (200k faces) | Open edges |
|---|---|
| Decimate directly, 1024 texture | 30,609 |
| Keep 600k faces instead | 25,835 |
| Remesh the raw mesh, then decimate, 2048 texture | 581 |

![Top: decimated directly, with torn hair and skirt. Bottom: remeshed first, smooth, with a clean waist bow](/blog/voxel-roguelike-picture-to-mesh/mesh-before-after.png)

The original remesh ran fine on this Mac once it ran in a fresh process after the model was unloaded. It adds 90 seconds.

![The remeshed mesh in colour, front and back](/blog/voxel-roguelike-picture-to-mesh/mesh-colour.png)

## Front plus back was worse

Feeding a back picture as well should have fixed the empty back. It made the result worse: the back followed the back picture, and the front lost its hair and split the skirt.

![Front and back input: the tail appears, but the front hair is gone and the skirt is split](/blog/voxel-roguelike-picture-to-mesh/two-views.png)

A back view generated separately is another drawing of the character. The mesh tears where the two disagree.

## Where it stands

One picture to an uncracked 200k-face mesh works. What is left is the game model: removing floaters, painting the unseen side, rebuilding inside 12,000 faces and rigging it.
