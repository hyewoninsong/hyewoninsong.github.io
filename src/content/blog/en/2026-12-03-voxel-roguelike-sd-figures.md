---
title: "43 campaign enemies rebuilt as SD figures — a body, a hairstyle and an outfit, stacked"
date: 2026-12-04T09:49:32+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "Ten more enemies in each campaign, and all 43 of them on a new body: a fringe of curved locks, six outfits, still built from JSON. A day later the face became a painted picture and the limbs got elbows and knees — the texture idea we had rejected, reversed for faces only."
---

The Pantheon and Murim campaigns each have ten more enemies, and every enemy in both — 43 of them — has a new look: irises and lashes, hair that falls in locks, clothes that differ by culture.

## From six balls to a figure

The old body was six balls, a hair cap and two flat ovals for eyes. Cute from far away, a doll blank up close.

![Four of the old models. The hair is one lump and each eye is a dark oval with one orange dot](/blog/voxel-roguelike-sd-figures/before.png)

![The new models from the same angle: Amaterasu, Anubis, the Arhat. The eyes have shading and highlights, the fringe splits into pointed locks](/blog/voxel-roguelike-sd-figures/after.png)

Three things make a figure read as finished.

- **The eye.** Rim, iris, a darker upper iris, pupil, a light crescent below, two highlights: seven layers, each a few millimetres further off the head than the one under it, with a lash and a brow on top. (A day later these layers became one painted picture; see the 4 December section.)
- **Hair.** Locks, not a helmet. The fringe is five curved locks that end in points (nine now).
- **Clothes.** A collar, a hem and a belt. The skirt has pleats.

## It needed a tube that bends

Blender builds these models from JSON, and the only parts were balls, straight tubes and boxes. All three things above are pieces that curve and taper. A straight tube cannot say a lock of hair or a drape from shoulder to hip.

So the builder got one new part: give it three or four points and it runs a tube smoothly through them, changing thickness on the way. It can be flattened, and the flat side follows the curve. Locks, tails, horns, ribbons, blades and feathers are all this one part.

Two smaller additions: a wavy cross-section, which became the pleats, and colours that refer to other colours. The body file says the brow is "70% of the hair colour"; a character sets the hair and the brow follows.

Sculpted meshes lost because they cannot be edited as text, which would kill the "rebuild" button in the in-game editor. Face textures lost too, at this point: the shader has one flat colour per material, and a texture would be a second pipeline next to it. That call was reversed a day later, for faces only.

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

This is how far the game camera is. What reads from here is the eyes and the silhouette; the rest shows in the kill-shot close-up. At this point there were no fingers and no joints. Knuckles, elbows and knees came a day later, but a closed fist is still a ball — that is the limit of assembling balls and tubes.

It has a price: a model went from 6 thousand vertices to 10–15 thousand and from 15 materials to 20–25. A room holds nine enemies at most, but it has not been measured on a phone yet. The hero and the plain run's slimes and bats are unchanged.

## 2026-12-04 — The face became a painting, and the limbs got joints

We put photos of finished chibi figures next to ours and had a reviewer score the gap: 4 out of 10. A face made of stacked balls, grey shadows, 43 characters standing the same way. So the fix went into what all 43 share, not into 43 files.

![Plum Sword, Athena, Inari and the Heavenly Demon. Irises with rays and lashes, a fringe in separate locks, pleats in a second colour](/blog/voxel-roguelike-sd-figures/painted-faces.png)

### Stacked ovals cannot draw an eyelash

The face is now one painted picture. A character file gives numbers — eye size, tilt, lid, one of eight mouths — and the builder paints the picture and lays it on the front of the head. It still comes out of JSON, so the rebuild button survives.

This reverses yesterday's "no textures". More ovals lost: no gradients, no thin lines, and every expression is a new set of parts. A figure is judged on its face first, so the face is the one exception; body and clothes are still one flat colour per material.

Alongside it: a 2.3-head body instead of 2, shadows in a deeper, violet-leaning shade of each colour instead of grey, a fringe of nine unequal locks with alternate locks one step lighter (same-coloured locks read as one mass on dark hair), and a head tilt, a turn and an expression per character.

### The face did not show at all

The picture was on the head and nothing was on screen. Winding, texture and skinning all checked out. The cause was the outline: a full-screen pass that reads the picture of opaque things and repaints the screen from it. A transparent material is not in that picture, so the face was drawn and then covered by a frame without it. Raising the face material's `render_priority` above the outline's fixed it.

We had hit this once before, on an effect, and written it down — under "effects", where nobody making a character material looked. The note now starts with "a transparent material on a unit".

### One complaint stood for twenty rounds

Through twenty rounds on hair and cloth, every fresh reviewer said the same thing: at game size the face is a few pixels under the fringe. It was never the round's subject, so it waited. The fix was a shorter fringe, the head leaned back 17 degrees instead of 11, and eyes 6% larger.

![Eight characters from the game camera. Top, before: eyes dark under the fringe. Bottom, after: eyes and brows visible](/blog/voxel-roguelike-sd-figures/game-camera-face.png)

Until then Athena was losing the blind comparison to her older version (4.00 against 3.62). After it she won the same comparison, 3.50 against 4.00. What every reviewer names every round is the thing to fix first.

### Bones, without touching a character file

Elbows, knees and the skirt got bones. The problem was 43 characters' sleeves and weapons: a held sword has to follow the forearm, and a sleeve has to bend across the joint. Instead of splitting parts per character, the body file carries a rule — a joint bone takes over its parent's parts, and a part that crosses the joint is skinned softly across both. No character file changed.

Elbows bend at rest, knees fold in the walk, the arm folds and extends in a strike. Brows now show over the fringe by being pulled forward in depth only, so they pass through hair but not through a hat brim.

### What went in and came back out

Each change was shown blind against the version before it, and what lost was removed: a darker under-tone on long back hair ("a translucent grey panel"), a ring of light on the back of the head, a short over-jacket and an overfold that hid the collar and the pleats under them.

### Where it stands

Against the reference photos the score went from 4 to 6 and stayed at 6 for twenty rounds. The remaining notes repeat: hair mass, hands, layers of clothing, shading finish. Assembling shapes from a few numbers has given most of what it can.

A weapon still passes through a ball-shaped fist, and a walk under a long skirt is hard to read from above. The model folder went from 28 MB to 55 MB; it has not been measured on a phone.

## History

- 2026-12-03 — 43 enemies on a new body: the bending tube, stacked character files, twenty new enemies.
- 2026-12-04 — Painted faces, 2.3 heads, tinted shading, elbow, knee and skirt bones, a face that reads from the game camera.
