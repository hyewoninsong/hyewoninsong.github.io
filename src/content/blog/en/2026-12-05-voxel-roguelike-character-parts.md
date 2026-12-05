---
title: "Body, hair and clothes as separate parts — two that work, one that does not"
date: 2026-12-05T11:32:00+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "A character mesh generated from one picture is a single fused skin, so it cannot be rigged properly. We measured five ways of getting separate parts on one Mac. Body and hair work; clothes are still open."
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

Body and hair now have a path. What is left is a garment that looks like the concept and exists on its own. Next we dig further into garment-only generation: lifting the clothing layer straight from the concept picture, and rigging what comes out.
