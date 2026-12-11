---
title: "Boss Rush: one god a room, fifty times the hearts, eleven new attacks"
date: 2026-12-11T03:06:24+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "A new mode played to the beat: six big arenas, one boss each, 150–240 hearts and five phases. Eleven new attacks: dive-bombs, ambushes from underground, alternating grids and rings, a pull followed by a delayed blast. The first version was unwinnable for the test bot, which gave us two rules about letting a boss catch its breath."
---

The main menu has a Boss Rush now: six rooms played to the beat, and each room holds a single boss. We wanted a mode where all you do is learn one opponent.

![The main menu with the new Boss Rush button under Pantheon Beat](/blog/voxel-roguelike-boss-rush/menu-button.png)

## Six arenas, six bosses

Every arena is bigger than the screen, so the camera follows you both ways, and each one's terrain changes how you fight.

| # | Arena | Boss | Hearts | Ground |
|---|---|---|---|---|
| 1 | Sky Citadel | Zeus | 150 | a raised island in a void moat, four bridges |
| 2 | Sunken Necropolis | Anubis | 160 | two sand belts, a crumbling floor in the middle |
| 3 | Eye of the Gale | Fujin | 170 | a hill in a ring of ice; the edge drops away |
| 4 | Court of Riddles | Sphinx (3x3) | 200 | terraces, two pairs of gates, spikes |
| 5 | Burning Ghat | Kali | 200 | lava channels, crumbling crossings, vents |
| 6 | Forge Heart | Ember Colossus (2x2) | 200 | belts into the anvil floor, lava pools |

![Sky Citadel: Zeus on a floating marble island; the boss bar reads x30 with five phase pips](/blog/voxel-roguelike-boss-rush/citadel.png)

![Court of Riddles: the 3x3 Sphinx in a sunken sand court](/blog/voxel-roguelike-boss-rush/riddles.png)

Each boss has about fifty times its god's hearts and changes phase at 80, 60, 40 and 20%. Each new phase brings a new pattern and a bigger boss. The sky darkens, and usually the floor changes colour too.

![The moment Zeus enters phase 2](/blog/voxel-roguelike-boss-rush/phase-2.png)

![Phase 5: the citadel's marble has turned to slate under a night sky](/blog/voxel-roguelike-boss-rush/phase-5.png)

## Eleven new attacks

Most of them work the same way: the boss picks cells, shows them at once, and a set number of beats later hits whatever stands there.

- **Soar**: the boss flies out of reach and marks the 3x3 around you. On the next beat it crashes down, and a ring of shock follows two cells out.
- **Dig**: the boss bursts up under you, then sends spikes out in four lines.
- **Grid, stripes, rings, star**: these alternate. One time the blast takes half the board, the next time the other half. So getting hit once shows you where to stand next.
- **Wave, pull, nova, bombs, cage**: a ring moving outward one cell per beat; a drag three cells toward the boss; a blast all around the boss three beats later; delayed bombs around you; a square of blasts that only spares the inside.

![Zeus soars; the 3x3 under the hero is marked](/blog/voxel-roguelike-boss-rush/soar-mark.png)

![He lands, and the shock ring for the next beat is shown](/blog/voxel-roguelike-boss-rush/soar-land.png)

![Anubis bursts up beside the hero; the spike lines are marked](/blog/voxel-roguelike-boss-rush/dig-spikes.png)

![Zeus's grid: lightning on every other cell](/blog/voxel-roguelike-boss-rush/grid-bolts.png)

![Fujin's stripes: every other row bursts into flame](/blog/voxel-roguelike-boss-rush/stripes.png)

![The Sphinx's inner ring](/blog/voxel-roguelike-boss-rush/rings-inner.png)

![...then its outer ring](/blog/voxel-roguelike-boss-rush/rings-outer.png)

Delayed blasts got a colour of their own. Red still means the cell lands on the next beat; yellow means it lands later.

![The Colossus's nova: yellow for later, red for the next beat](/blog/voxel-roguelike-boss-rush/nova-warning.png)

## Full hearts every room

Dying restarts the boss room, not the run, with every heart back and your cards kept. Each fight takes minutes, and sending you back to Zeus after one death would leave no time to practise the later bosses. A boss that falls through crumbling floor no longer dies. It climbs back out eight hearts down, so luring it there still pays off.

## The first version was unwinnable

We ran each boss three times with our careful bot.

- **Kali and the Colossus never ended.** The bot barely got hit, but it also barely landed hits: 17 of Kali's 200 hearts in 300 beats. With a blast around her every beat, there was never a safe beat to stand next to her.
- **Anubis killed it four times in four runs.** A pull into a nova was followed by a ring that landed on the only way out.

That gave us two rules. After a big move (a landing, a slam, calling a nova), a boss gets a beat to catch its breath. And after a pull and a nova, the boss only walks or waits until the nova lands. With those rules, every fight takes 240–390 beats (2.5–4 minutes), and only the final boss cost a death (one in three runs).
