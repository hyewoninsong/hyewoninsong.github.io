---
title: "Bolts, foul ground and statuses: three enemy skills that outlast the turn"
date: 2026-12-11T13:17:04+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "Enemies now throw bolts that fly one cell a beat, leave ground that hurts on entry and every second beat, and inflict slow, root, burn, poison and blind. All three work in the turn-based games, to the beat and in Boss Rush. The game has no wait input, so every number is short, and the combinations that killed the bot were removed."
---

Until now every enemy skill was over in the turn it was played. This change adds three things that stay on the board: a bolt in flight, ground that stays foul for a while, and a status that follows you after the hit. The rules are the same in the turn-based campaigns, to the beat and in Boss Rush.

## A bolt comes one cell a beat

The old shot hit you the same turn if you stood in its row. A bolt appears on the cell in front of the thrower and then flies one cell for each turn you take (one beat in beat mode). Bolts move before the enemies do.

![Two archers in Rock Fort, each with an orange bolt one cell in front of them](/blog/voxel-roguelike-bolts-zones-statuses/bolt-archer.png)

The cell a bolt enters next is marked like any strike. Standing there gets you hit, and so does walking onto the bolt. Bolts pass over other enemies and end at a prop, a wall or the edge.

![The Sword Saint's bolt, with the red mark on the cell right below it](/blog/voxel-roguelike-bolts-zones-statuses/bolt-mark.png)

To the beat, Artemis, Zeus and Fujin throw three at once: one straight, two at a slant. In Boss Rush, Zeus and Fujin throw four along rows and columns, then four along the diagonals the next time.

![Beat mode: bolts from both balconies come down straight and at a slant](/blog/voxel-roguelike-bolts-zones-statuses/fan.png)

## Foul ground hurts on entry, then every second beat

Three rules. It hurts once when you step in. It hurts again every second beat you stay. It goes away after a set number of beats. It stays after its maker dies, and enemies walk over it unharmed.

![Fire Altar: the diagonal cells round each Agni keep an orange frame and embers](/blog/voxel-roguelike-bolts-zones-statuses/fire-ground.png)

| How it is laid | Shape | Who |
|---|---|---|
| A strike leaves its cells foul | The strike's shape | Agni, Kali to the beat |
| Marked under you, lands next turn | Your cell and its four corners | Anubis, Heavenly Demon, King Slime |
| Boss Rush only, from anywhere | The nine cells round you | Anubis, Kali, Ember Colossus |

Ground is drawn in the colour of the status it leaves. The King Slime's slime does no damage and only slows, so it is blue.

![Slime Court: blue slime round the hero and 'slow 1' beside the hearts](/blog/voxel-roguelike-bolts-zones-statuses/slime-slow.png)

## Five statuses

| Status | Effect | From |
|---|---|---|
| Slow | Every other step is lost | Big Slime, Poseidon's trident, the King Slime's slime |
| Root | No step or dash; strikes still work | Medusa's gaze, the Taoist's talisman |
| Burn | A heart every two beats | Kali's fire |
| Poison | A heart every three beats | Snake, the Tang needle |
| Blind | Your strikes miss | Octopus, Tsukuyomi, Ink Ghost |

Statuses are listed beside the hearts with the beats left, each in its own colour, and frame your cell.

![Slow 4, poison 6 and blind 3 beside the hearts in blue, green and purple](/blog/voxel-roguelike-bolts-zones-statuses/status-row.png)

![Rooted: a brown 'held 3' beside the hearts](/blog/voxel-roguelike-bolts-zones-statuses/status-held.png)

A hit you blocked, dodged or parried leaves nothing. A second dose replaces the first if it is longer; it never adds.

## Why every number is short

There is no wait input, so a turn you cannot take back is close to a heart. Generous durations turned one hit into two or three hearts. Now one hit costs one thing: slow for 2 beats is one lost step, root for 1 is one held turn, blind for 2 is one missed swing, poison for 3 is one heart.

Shapes changed for the same reason. The ground under you was first a plus, which no single step leaves in turn mode. Your cell and its corners can be left in any direction. Agni first burned the four cells next to him, which left nowhere to strike him from, so only his diagonal strike leaves fire.

## What the bot's deaths removed

A careful bot played the rooms before and after the change.

- Raijin's slowing lightning killed it to the beat: removed.
- The Assassin's poison killed it twice in 16 runs: removed.
- Agni's fire went from 3 beats to 2 (hearts lost in one room: 0.06, then 0.62, now 0.19).
- Anubis's ground moved to the end of his pattern (0.75 to 0).
- Boss Rush ground: Anubis 6 beats to 4, the Colossus 5 to 3.

The bot itself needed a fix: it counted only hearts, so it walked through slowing slime for free. A newly taken status is now a cost.

The pixel view picks a palette per room and snaps other colours to the nearest one, which would lose poison's green in grass. The six status colours are now always in the palette, like the strike marks.

## What is left

Only the hero carries statuses. Boss Rush Anubis got a little harder over three runs (3.33 to 4.00 hearts), which needs more runs to judge.
