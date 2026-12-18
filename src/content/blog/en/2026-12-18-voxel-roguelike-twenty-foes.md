---
title: "Twenty new enemies, and not one new skill"
date: 2026-12-18T10:12:00+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "Ten creatures of myth joined the Pantheon and ten fighters joined Murim. The engine got no new attack: twenty fights came out of new orders of the moves it already had, plus a strike shape for each. Fifty rooms were drawn, and the bot walked 38 of the 40 campaign rooms without losing a heart."
---

Both campaigns have ten more kinds of enemy. The Pantheon gets the monsters that belong to its gods; Murim gets two or three more fighters for every sect.

![The twenty new enemies. Top two rows are Murim, bottom two are myth](/blog/voxel-roguelike-twenty-foes/lineup.png)

## The Pantheon was all gods, so it got monsters

Nearly every enemy in the Pantheon was a god. The ten new ones are creatures of the same stories.

| Stage | New | What the player has to solve |
|---|---|---|
| Olympus | Harpy, Cerberus | a knight's jump, then talons to both sides / three bites in three lanes, then a charge |
| Duat | Mummy, Sobek | a bandage that drags you in / every cell of shallow water struck at once |
| Takamagahara | Tengu, Kappa, Oni | a gust and a leap / a pull, then the water / a slam, then the floor splits |
| Mount Meru | Naga, Garuda, Hanuman | a lane of poison / your cell is marked and she drops on it / a three-cell jump and a mace |

![Olympus: two Harpy rooms above, two Cerberus rooms below, with the three-lane bite marked](/blog/voxel-roguelike-twenty-foes/olympus.png)

![Duat: the lanes a Mummy will throw along, and all the shallow water Sobek is about to strike](/blog/voxel-roguelike-twenty-foes/duat.png)

For Sobek and the Kappa the room is the pattern. All shallow water is marked and struck a turn later, so their rooms lay water and dry cells side by side: one step always reaches dry ground.

![Takamagahara: a Tengu, the Kappa creek, the Oni bridge, three Kappa round a pond](/blog/voxel-roguelike-twenty-foes/takamagahara.png)

![Mount Meru: two Nagas, Garuda two levels up, two Hanuman rooms](/blog/voxel-roguelike-twenty-foes/meru.png)

## Murim: two or three for every sect

| Stage | New | What the player has to solve |
|---|---|---|
| Shaolin Temple | Tiger Fist, Escort Guard | a pounce, the left claw, the right claw / a run behind a shield |
| Wudang Peak | Bagua Palm, Fan Dancer | the eight knight-move cells, then the four sides / a gust, then a widening cone |
| Mount Hua | Wandering Blade, Emei Needle, Snow Maiden | a far cut, then a near one / diagonal needles / snow that slows |
| Demon Cult | Five Poisons Witch, Moon Rings, Puppeteer | poisoned ground / a thrown ring, then the diagonals / strings that pull you in, then a cross |

![Shaolin: Tiger Fist and Escort Guard rooms; on the long road the guard's run is marked](/blog/voxel-roguelike-twenty-foes/shaolin.png)

Bagua Palm is safest up close. The first strike covers the eight cells a knight could reach, which leaves the cells next to her empty; then she walks in and hits all four sides. The Wandering Blade is the reverse: far row first, near row second.

![Wudang: the eight marked cells of Bagua Palm, and the lane a Fan Dancer will blow down](/blog/voxel-roguelike-twenty-foes/wudang.png)

![Mount Hua: the Wandering Blade's far cut, Emei Needles, a Snow Maiden's lane of frost](/blog/voxel-roguelike-twenty-foes/hua.png)

![Demon Cult: the venom cellar, Moon Rings, the lane a Puppeteer's strings reach](/blog/voxel-roguelike-twenty-foes/demon-cult.png)

## Order and shape instead of new moves

No new move went into the engine. Pulls, gusts, leaps, splitting floors and striking water all existed. What is new is the order, and a strike shape drawn for each enemy.

- **Adding a few new moves** lost: one move has to be right in the engine, in the floor warning, in the bot and in the editor players build their own enemies with. Twenty enemies on top of that is where warnings start to lie.
- **Recolours of existing enemies** lost: if you dodge it the same way, it is the same enemy.
- **Order as the puzzle** stayed. Far then near, near then far, a pull then a cross: the same parts ask for different footwork.

![Attack poses of all twenty](/blog/voxel-roguelike-twenty-foes/attack.png)

The ten creatures also got a room and a beat pattern each in Pantheon Beat, without the water strike: its bigger rooms have deep water, where one step is not always enough.

![Two of the new Pantheon Beat rooms](/blog/voxel-roguelike-twenty-foes/beat.png)

## Two things that had to be fixed

**A single Tengu cost almost a heart every time** (0.9 on average over twelve bot plays). Starting on the first step of its pattern, its leap landed on the exact turn the player arrived at the top of the stair. A wider room changed nothing; starting the Tengu one step into its pattern took the loss to zero. The problem was timing, not placement.

**Enemies in the far corners stood under the buttons.** In a seven-row room the ends of the top row sit behind the HUD. Every test passed; it only showed in screenshots. They now start a row or more nearer.

## Where it stands

Forty campaign rooms and ten beat rooms are new. The careful bot lost nothing in 38 of the 40 and a quarter of a heart on average in the other two. A stage now has seven or eight lessons and a run still draws two, so any one kind comes round less often. The art has only been looked at by its author so far.
