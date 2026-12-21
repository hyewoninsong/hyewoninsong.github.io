---
title: "Sixteen pieces of gear in the reward cards — one per slot, and what you wear is always on screen"
date: 2026-12-09T17:14:35+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "The cards after each room were six weapons and a few heals. Now there are boots, armor and charm slots, a two-item pack, upgrades and curses — and the gear you wear is shown as pictures under the cards and in the corner while you play."
---

After every room you take one of three cards. Until now that meant six weapons, a heal, a heart and faster dashes, so the choice was obvious after a few runs. Now there are sixteen pieces of gear, one per boots / armor / charm slot: take a new one and it replaces the old.

![Under the cards, YOUR GEAR lists the weapon, boots, armor, charm, pack and upgrades with pictures and text; a curse card carries a red CURSE label](/blog/voxel-roguelike-gear-slots/reward-curse-card.png)

## Every piece has a cost

| Slot | Gear | What it does |
|---|---|---|
| Boots | Spring / Wing / Iron | climb two levels / glide over gaps and float over traps, dash rests longer / traps and pushes do nothing, no dash |
| Armor | Buckler / Thorn Mail / Cloak | blocks the first hit each room / hits back / no hits on a dash turn |
| Charm | Lantern / Magnet / Hourglass | trap countdowns / heal after a room / a wait action |
| Pack (2) | Bomb / Smoke / Recall Scroll | used up |
| Upgrades | Whetstone / Long Grip | +1 damage / +1 reach |
| Curses | Blood Pact / Greed | +1 damage for a heart / four cards for more spikes |

Swapping only means something if no pair of boots is simply best, so Wing slows the dash and Iron removes it. Iron plus Cloak is a trap the player can spot on the card screen.

![Iron Boots and a Buckler worn; a weapon card says "Replaces your Sword +1"](/blog/voxel-roguelike-gear-slots/reward-iron-buckler.png)

## See what you wear, while choosing and while playing

Each card says what it replaces (`Replaces your Wing Boots`, `Empty slot`, `Pack 1/2`), and the slot it would change lights up below. Every piece got a small pixel picture; six boxes of text all looked alike.

In play, a row of picture boxes sits under the weapon badge and updates as items are used. Tap it, or press G, for the full sheet.

![The gear row in the corner, with item buttons that show their pictures](/blog/voxel-roguelike-gear-slots/play-gear-row.png)

![The gear sheet: the same six boxes as the reward screen](/blog/voxel-roguelike-gear-slots/gear-sheet.png)

Some gear has to show on screen. Iron Boots remove the dash button, and the Lantern puts a countdown on every trap.

![No dash button in Iron Boots](/blog/voxel-roguelike-gear-slots/iron-no-dash.png)

![Lantern countdowns over arrow traps](/blog/voxel-roguelike-gear-slots/lantern-countdown.png)

## The heart card had to move

With everything added, gear almost never showed up: at full health the second card was always Heart, leaving one random slot. Now Heart joins the random draw (four times as likely as any other card). A careful bot playing 40 runs of 20 rooms cleared 19.2 rooms on average with one death, against 19.3 and one before.

## Text in 3D did not draw

The Lantern numbers started as `Label3D` nodes and never appeared. The game's outline pass is a full-screen quad that copies the screen after the opaque pass and paints it back; the semi-transparent glyphs are drawn after that copy and get covered. The numbers are now drawn in 2D, projected from the trap's position, the same way the hearts over enemies are.
