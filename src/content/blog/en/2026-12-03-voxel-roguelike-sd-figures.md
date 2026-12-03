---
title: "43 campaign enemies rebuilt as SD figures — a body, a hairstyle and an outfit, stacked"
date: 2026-12-03T19:44:22+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "Ten more enemies in each campaign, and all 43 of them on a new body: a seven-layer eye, a fringe of curved locks, six outfits. The models still come out of JSON; the builder needed one new part, a tube that bends."
---

The Pantheon and Murim campaigns each have ten more enemies, and every enemy in both — 43 of them — has a new look: irises and lashes, hair that falls in locks, clothes that differ by culture.

## From six balls to a figure

The old body was six balls, a hair cap and two flat ovals for eyes. Cute from far away, a doll blank up close.

![Four of the old models. The hair is one lump and each eye is a dark oval with one orange dot](/blog/voxel-roguelike-sd-figures/before.png)

![The new models from the same angle: Amaterasu, Anubis, the Arhat. The eyes have shading and highlights, the fringe splits into pointed locks](/blog/voxel-roguelike-sd-figures/after.png)

Three things make a figure read as finished.

- **The eye.** Rim, iris, a darker upper iris, pupil, a light crescent below, two highlights: seven layers, each a few millimetres further off the head than the one under it, with a lash and a brow on top.
- **Hair.** Locks, not a helmet. The fringe is five curved locks that end in points.
- **Clothes.** A collar, a hem and a belt. The skirt has pleats.

## It needed a tube that bends

Blender builds these models from JSON, and the only parts were balls, straight tubes and boxes. All three things above are pieces that curve and taper. A straight tube cannot say a lock of hair or a drape from shoulder to hip.

So the builder got one new part: give it three or four points and it runs a tube smoothly through them, changing thickness on the way. It can be flattened, and the flat side follows the curve. Locks, tails, horns, ribbons, blades and feathers are all this one part.

Two smaller additions: a wavy cross-section, which became the pleats, and colours that refer to other colours. The body file says the brow is "70% of the hair colour"; a character sets the hair and the brow follows.

Sculpted meshes lost because they cannot be edited as text, which would kill the "rebuild" button in the in-game editor. Face textures lost because the shader has one flat colour per material, and a texture would be a second pipeline next to it.

## Hair over the body, clothes over the hair

43 characters share seven hairstyles and six outfits, so a character file stacks layers: the body, then a hairstyle (long, twin tails, ponytail, buns, topknot, braid, short), then an outfit (hanfu, kimono, toga, Egyptian, Indian, a martial-arts gi). A part with the same name replaces the one below. What is left in the character's own file is colours and what only that character has — a crown, ears, a weapon. About a dozen lines.

![The five of Egypt: Bastet, Sekhmet, Anubis, Isis, Horus. Same broad collar and apron; hair, ears and wings differ](/blog/voxel-roguelike-sd-figures/duat.png)

One thing went wrong on the way: a headband came out blotchy. It was narrower than the roots of the fringe, so hair poked through it. A band has to be wider than the fringe.

## Twenty new enemies, no new rules

No new pattern step was added. The twenty-four existing steps and the drawn attack shapes still had unused pairings.

| Enemy | What it does |
|---|---|
| Tsukuyomi | Cuts a crescent two cells out. Standing next to her is safe |
| Poseidon | Pushes you down the lane, then thrusts a trident shape |
| Taiji Twin | Copies your step, mirrored |
| Ink Ghost | Sinks into the ground, comes up where you stood, splashes a ring |
| Jiangshi | Hops two cells straight, over whatever is in between |
| Corpse Herder | Raises jiangshi and backs away |

![The Demon Cult's five: a bomber with a bomb, a jiangshi with a talisman on its forehead, the ink ghost on a puddle, the corpse herder with a bell, the horned Heavenly Demon](/blog/voxel-roguelike-sd-figures/demon-cult.png)

A new step costs an engine rule, an effect in two styles and a rule for the balance bot. Every pattern keeps one turn of rest: the game has no "wait" input, so an enemy that never rests always costs a heart.

The ink ghost was first in the Demon Cult's cast too. That put ten enemies in the last boss room; the bot lost 1.12 hearts there and stalled once in sixteen runs. It now lives only on Wudang Peak. Murim clears all 20 rooms at 0.69 hearts in the last one; Pantheon loses at most 0.62 in any room.

## Where it stands

![In the game: eight enemies in a room of the red Demon Cult stage](/blog/voxel-roguelike-sd-figures/in-game.png)

This is how far the game camera is. What reads from here is the eyes and the silhouette; the rest shows in the kill-shot close-up. There are no fingers or cloth folds — that is the limit of assembling balls and tubes.

It has a price: a model went from 6 thousand vertices to 10–15 thousand and from 15 materials to 20–25. A room holds nine enemies at most, but it has not been measured on a phone yet. The hero and the plain run's slimes and bats are unchanged.
