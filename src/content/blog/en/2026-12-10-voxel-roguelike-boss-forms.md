---
title: "A boss that changes form as you wear it down — and the room burns with it"
date: 2026-12-10T22:50:45+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "Bosses now have phases. At up to three hit-point thresholds the pattern, the model, the sky and light, and the floor blocks change together. The first one is the Ember Colossus, a 2x2 boss with 16 hit points. Its first patterns cost the balance bot 2.6 hearts a room, so every unannounced attack went."
---

The floor-20 boss fight no longer stays the same from start to finish. Each time the Ember Colossus drops below 12, 8 and 4 hit points, it cracks, melts, and then burns, and its attacks, the floor and the sky change with it. Until now, a boss was an ordinary enemy with more hit points. It repeated one pattern and kept one look until it died.

## Four looks, one spec

![The Ember Colossus in its four forms: mossy stone, glowing cracks, horned basalt, burning core](/blog/voxel-roguelike-boss-forms/four-forms.png)

| Phase | Hit points | What it adds | The room |
|---|---|---|---|
| 1 Dormant | 16–13 | crush, slam | the ember cave as it is |
| 2 Cracked | ≤ 12 | quake | floor to slate, red sky |
| 3 Molten | ≤ 8 | trample | brick pillars to crimson lacquer, darker sky |
| 4 Core | ≤ 4 | fewer rests | scorched floor, burning sky |

All four models come from one spec. Three variants swap the palette and add or drop parts.

![Phase 1: a grey stone giant on a 2x2 square](/blog/voxel-roguelike-boss-forms/phase1-dormant.png)

## It rests for one turn while it changes

When a hit takes it past a threshold, the screen shakes and `PHASE 2` appears. The model is swapped in place, the sky and light blend over 0.9 s, and the terrain is redrawn if the floor blocks changed. The boss skips that turn, and its new pattern starts from the first step. The game has no wait input, so a boss that attacks the moment it changes almost always costs you a heart.

![The moment of the change: "PHASE 2" across the room, the new model in place, the sky still turning](/blog/voxel-roguelike-boss-forms/phase-change.png)

![Phase 2: darker floor, red light](/blog/voxel-roguelike-boss-forms/phase2-cracked.png)

![Phase 3: a two-cell-wide trample lane is marked in front of the horned colossus](/blog/voxel-roguelike-boss-forms/phase3-molten.png)

![Phase 4: the burning core, scorched earth, an orange sky](/blog/voxel-roguelike-boss-forms/phase4-core.png)

## The room changes by swapping blocks

- **A colour overlay** was cheap, but it looked like a tint, not a different room.
- **Loading a different map** was dramatic, but it could turn the cell you stand on into a wall.
- **Swapping block types in place** is what shipped: stone becomes slate, brick becomes lacquer, and heights stay as they are.

Solid ground only turns into other solid ground. Nothing turns into ice or lava, so wherever you could stand before, you still can.

Two traps on the way. First, the balance bot plays ahead on copies of the engine, and those copies shared the map, so a phase change in the bot's lookahead repainted the real floor. A boss with repaints still ahead now makes the copy take its own map. Second, the pixel view picks its 48 colours when the room opens, so it picks them again once the new sky has blended in.

![Pixel view, phase 2](/blog/voxel-roguelike-boss-forms/pixel-phase2.png)

![Pixel view, phase 4, with the palette picked again](/blog/voxel-roguelike-boss-forms/pixel-phase4.png)

## The first draft cost 2.6 hearts a room

The first pattern had a `chase` step. A 2x2 body that chases while it is already next to you hits with no warning. Over 20 runs the bot lost 2.6 hearts a room on average and died twice. With only telegraphed attacks left in every phase (crush, slam, quake and trample), it lost 0.05 hearts over 40 runs. In the full-run simulation the room cost 0.17, and no run died.

## Where it stands

A phase is a few lines in the enemy file: a threshold, a pattern, a model, a sky, a block swap. The campaign gods are next in line.
