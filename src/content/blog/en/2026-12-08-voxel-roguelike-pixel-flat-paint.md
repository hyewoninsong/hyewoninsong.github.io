---
title: "Pixel figures whose bodies read as confetti: fewer lines lost, fewer colours won"
date: 2026-12-08T10:11:11+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "In the view that cuts our 3D rooms into pixel art, figures' bodies flickered and could not be read. Measured frame by frame, it was not shimmer: the inside of each figure was redrawn on every beat. Four changes went through blind comparison one at a time, and only afterwards did smaller pixels win for the first time."
---

With the pixel view on, the goddesses' bodies flickered and you could not tell what was drawn there. Now a body is one area of cloth colour with a single sash, and its inside no longer changes on the beat. Before is on top, after below.

![Three goddesses and a bat in the same room. On top, bodies and hair are scattered dots of three or four colours; below, clothes and hair are each one flat colour](/blog/voxel-roguelike-pixel-flat-paint/body-before-after.png)

## It was not shimmer; each beat redrew the figure

The view cuts a 3D render into art pixels, and an idle figure is two drawings, one art pixel apart, swapped every 0.4 seconds ([earlier post](/en/blog/2026-12-07-voxel-roguelike-pixel-idle-motion/)).

We measured the recording first. The difference between consecutive frames around a figure was zero while a pose was held, and jumped on one frame every 0.4 seconds. So nothing trembled; the two drawings were cut differently. Two causes: the head nodded three degrees on the second drawing, which re-votes the whole face, and a body about six art pixels by five held skin, cloth, a second pleat tone, a gold hem, a belt, bracelets and a sash, with a dark line wherever two met. Half the body was line.

## Four changes, one at a time; three stayed

Each went in alone and was shown beside the view without it to a reviewer who did not know which was new.

| Change | Result |
|---|---|
| Head and trunk do not turn on the second drawing; only arms, tails and scarves take a new pose | Kept. Art pixels that differ after aligning the two drawings, eight figures: 799 to 624 |
| No rim light, hair gloss or lighter hair tips in the pixel view | Tie. Kept |
| Pleats, hems, collars, cuffs and bracelets painted as the cloth or skin they sit on | Won: "hair and clothes are solid flat colour blocks" |
| Inner lines only on areas three art pixels deep | Lost narrowly. Removed |

## The colours are still in the model; only the pixel view repaints them

Collapsing the colours in the model itself is one line, but the smooth view loses its pleats and gold hem too. Removing the small parts changes silhouettes. The problem was the number of colours, not the shapes.

So each model definition got a table: in the pixel view, paint this colour as that one. The shader swaps only while the view is on, and the outline step reads the swapped colour, so no line appears between the two. Belts, sashes and the Egyptian collar stay: one accent per body. Seven outfits and one hairstyle carry the table, and 43 characters followed.

![Top: the pixel view. Bottom: the same characters in the smooth view. Pleats, gold hem and bracelets of the smooth view are one skirt colour in the pixel view](/blog/voxel-roguelike-pixel-flat-paint/smooth-and-pixel.png)

## Fewer lines lost because of a trap tile it never touched

The fourth change was judged "nearly identical" and lost on a trap tile two cells away that came out greyer. The room's 48 colours are picked by merging near colours, so a few pixels more or less of one tone reorder the merges. It may have been the palette that lost, not the idea. It lost all the same, so it is out, and the record says why. Reserving palette entries for colours the game must tell apart is next.

## Only then did smaller pixels win

Going from 5 screen pixels per art pixel to 4 had lost before, and half size was reverted the day it went in. Both were tried while bodies were speckle. After the colours were cleaned up, 4 won: "faces, hands and weapons have clearer parts and tighter outlines; the 5-pixel figures are blobbier." Raising the palette from 48 to 64 colours at the same size could not be told apart, so it stays at 48.

![Top: 5 screen pixels per art pixel. Bottom: 4. Crown, sash and hands read as separate parts below](/blog/voxel-roguelike-pixel-flat-paint/pixel-5-and-4.png)

## At 4 pixels, an eye looked stretched sideways

One complaint came straight away: an eye seemed drawn out to the edge of the face. Eyes are near-black, and so is the outline of a side lock or fringe. Where they touch on the eye's rows they read as one stroke. It was there at 5 pixels too; smaller eyes made it obvious. When reviewing the size change we had checked that both eyes were present, not what was touching them.

The eye stamp now also paints face colour beside each eye: one art pixel towards the nose, two towards the edge of the face and one below (a sash line under the chin made an eye three rows tall), because figures stand slightly turned and one pixel left the lock line sitting right next to the far eye. An eye is always a block with face on both sides. Before on top, after below.

![Two faces of the same character. On top a dark dot clings to the left eye making an L; below both eyes are the same block](/blog/voxel-roguelike-pixel-flat-paint/eye-beside-line.png)

## Where it stands

Legs still compress by a pixel and arms still change pose on the beat, by design. The pink frame of one trap tile currently comes out red because of the palette. Creature mobs and props like shields have not been through the colour pass, and the 4-pixel view has not been checked on a phone yet.
