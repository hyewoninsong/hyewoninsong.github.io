---
title: "Body, hair and clothes as separate parts — two that work, one that does not"
date: 2026-12-05T23:30:28+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "A character mesh generated from one picture is a single fused skin, so it cannot be rigged properly. We measured five ways of getting separate parts on one Mac. Body and hair work; clothes lifted from the concept as layers now read as the concept at rest. By evening we switched to a fused short-limbed SD character and fixed its texture by projecting the drawings."
---

The [previous post](/en/blog/2026-12-04-voxel-roguelike-picture-to-mesh/) ended with a good-looking character mesh from a single picture. It could not move: body, clothes and hair are one skin, so raising an arm drags the whole lump. This time we measured ways of getting the parts separately. Nothing here is in the game yet.

## A rig needs the surfaces the picture hides

Game characters are usually built on one base body that is rigged once. Clothes and hair are separate meshes made on top of it; clothes inherit the body's weights, and the body under them is deleted. A generated mesh has none of that, because the inside of a garment and the body beneath it never exist. So the question became where the hidden surfaces come from.

## Cutting clothes off the fused mesh failed

The cheapest idea first: keep a clean base body, cut the clothes off the generated mesh, and put them over it. Separation already failed. 97% of the faces are one connected piece, and by texture colour shaded white cloth and silver hair are the same grey.

![Clothes cut from the fused mesh over a base body. With the arms raised the sleeves stick out like boards](/blog/voxel-roguelike-character-parts/cut-from-fused.png)

With weights copied from the body, the clothes did not move like clothes. In a crouch only 43% of the body that should be hidden stayed hidden.

## Body and hair can be made separately

The body was solved by changing the picture: the same character drawn bald, in a tight sleeveless base layer, in an A-pose. That picture becomes a mesh in about eight minutes, with a closed skull and limbs free of the torso. We did not rig it by hand. A CC0 base body that ships with bones and weights lent its skeleton: bones moved to the new mesh's joints, weights copied from the nearest face. Elbows, knees and hips bend without collapsing.

The picture decides the result. A loose T-shirt came out welded to the skin, and proportions follow the drawing, so measure heads-tall on the picture before meshing.

Hair came from a dedicated model: 73 hair cards from one picture in ninety seconds. Scaled to the skull, fewer than 1% of its vertices ended up inside the head, three runs out of three.

![Hair from the dedicated model: fringe and long back hair as cards; the fox ears are dropped](/blog/voxel-roguelike-character-parts/hair-cards.png)

Animal ears and ribbons are not hair, so they are dropped.

## Clothes: what looks right does not fit, what fits does not look right

Two more routes for clothes.

Generating a garment from a garment-only picture gives a thin hollow shell with an inside. Drawing the garment onto the body picture and erasing the body even places it with no hand scaling. But 25–37% of the covered body pokes through, sleeves come out as flat sheets, and a skirt ran out of memory three times out of four.

![A generated garment shell on the body. The sleeves are flat, and bending the elbows flips the stained inner side outward](/blog/voxel-roguelike-character-parts/generated-shell.png)

Sewing patterns go the other way. A pattern is made from the body's measurements and sewn around it by cloth simulation. It fits: 0.4–3.6% of garment vertices inside the body, and a clean mesh. It does not look like the concept, because the stock parts have no wrap front, no pleats and no hakama.

![A pattern draped by cloth simulation. The skirt reads as a skirt; the top is wrinkled and unlike the concept](/blog/voxel-roguelike-character-parts/pattern-drape.png)

| Route | Fits the body | Looks like the concept |
|---|---|---|
| Cut from the fused mesh | No | Yes |
| Garment-only generation | No | Mostly |
| Pattern and cloth simulation | Yes | No |

One thing held for every route: a skirt and sleeves break in a crouch or a raised arm on body weights alone. They need bones of their own.

## Where it stands

Body and hair now have a path. What was left when this post was first written: a garment that looks like the concept and exists on its own. The section below was added the same afternoon.

## 2026-12-05, afternoon — clothes are lifted from the concept as layers

Instead of drawing the clothes again, we lifted them from the concept picture. A model that decomposes an illustration into layers returns the top, the sleeves and the hakama as separate pictures in their original positions, with the parts hidden behind hair and arms filled in. It takes 43 minutes and nearly all the memory.

![Garment layers lifted from the concept. Hidden areas are filled in; the hands came along on the sleeve layer](/blog/voxel-roguelike-character-parts/garment-layers.png)

The first meshes from those layers were poor: the right shape, white cloth painted as dark blotches, and a top 1.38 times too wide. The model that follows a picture well ran out of memory on garments; the low-resolution setting that fits does not keep colour.

So we threw the mesh's colour away and projected the layer picture straight onto it from the front. The layer is the reference, so the colour is right, and fitting the mesh outline to the picture outline removed the width error too (1.38 to 1.00). Then the skirt got eight bone chains from waist to hem and each sleeve one.

![Top row: the mesh's own colours. Bottom row: the layer picture projected, and bones in the garments. With the arms raised the sleeves hang instead of standing like boards](/blog/voxel-roguelike-character-parts/layers-dressed.png)

Standing, it reads as a white top and a red hakama, and the skirt follows a leg in one piece. What is left is just as clear: in a crouch the skirt balloons forward and shows its inside, the body shows through a gap at the waist, and half of the body the clothes should cover is still uncovered. The chains were driven by simple rules; real spring bones in the engine come next.

Redrawing a body inside the concept picture failed twelve times out of twelve: the model draws a second head behind the face it was told to keep. The body comes from its own picture, and only the garments' placement is carried over.

## 2026-12-05, evening — no parts: the small character is made whole

We changed direction. What the game shows is a short-limbed SD character, and that weakens the case for separate body, clothes and hair. The plan now is one sheet with a large illustration and the SD character's front and back beside it; the front and back become one fused mesh, which is reduced and rigged. The game only needs idle and attack.

Measured, the path holds end to end. Front and back together gave a better back than the front alone. At 2.8 and at 4.5 heads, a figure drawn with its limbs clear of the body posed cleanly as one skin, and the clips played in the engine.

The trouble was the texture after reduction. We blamed the mesh first; there were three causes.

- **UV layout.** Auto-unwrapping the reduced mesh makes 7,000–8,500 islands that use 4–5% of the map. Repacking them and taking colour from the nearest surface removed the black patches on the legs.
- **The source texture.** The high-poly face already differed from the drawing. The generator paints a new texture instead of using the picture, and a face that is 60–100 px tall comes out wrong. Projecting the front and back drawings onto the mesh brought the face back.
- **Triangle count.** With that clean texture, the face still broke at 14,500 triangles. There the limit was the mesh.

![From the top: the input drawing, the generator's texture, the drawing projected, reduced to 44,000 triangles, reduced to 14,500. The second row's face is already off; the bottom row breaks even with the good texture](/blog/voxel-roguelike-character-parts/sd-texture-projected.png)

So the reduction now protects the face: about 3,800 of 18,000 triangles stay there, and the eyes and mouth survive. Reducing with the original UVs kept stops at 44,000 but gives the cleanest face, and padding each island by 16 px beforehand removes most of the dots that reduction left.

![Top: 44,000 triangles. Middle: 18,000 with the face protected. Bottom: 20,000. The face reads in all three; the ears are rough on the reduced ones](/blog/voxel-roguelike-character-parts/sd-lowpoly-face.png)

What did not work: the 12,000 target was not reached, a sash the drawings never see stays dark, and an upscaled face crop did not project any sharper. The weakest link is still the first one: getting an SD sheet of the designed character at the asked proportions takes more than a prompt.

## History

- 2026-12-05, morning — five ways of getting separate parts measured. Body and hair worked; clothes were open.
- 2026-12-05, afternoon — garment layers lifted from the concept, meshed, coloured from the layer picture, and given bones.
- 2026-12-05, evening — switched to making the SD character whole, without parts. Found three causes of the broken texture and fixed them with projection and a protected face.
