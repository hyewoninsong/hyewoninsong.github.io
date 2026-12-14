---
title: "A Soulslike duel: the enemy's beat cut in three, every attack on its own rhythm"
date: 2026-12-15T01:26:38+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "A new mode played to the beat: one duel in which the enemy's turn is cut into thirds and each of the boss's thirteen attacks is a little score written in those thirds. The first version lasted 22 seconds against the test bot, so the boss learned to deflect, and the parry input changed twice before it felt like pressing on the beat."
---

The main menu has a Soulslike now: one room, one opponent. Until now an enemy in the beat modes did one thing per beat. In this duel every attack has its own rhythm: two quick cuts, a gap, then the third.

![The main menu with the new Soulslike button under Boss Rush](/blog/voxel-roguelike-soulslike/menu-button.png)

## A beat in three

The player already acts three times per enemy turn in the beat modes. That third became the unit of time: a tick, 0.4 seconds at normal tempo. The player steps or strikes once a tick, and the boss plays one cell of its attack per tick.

An attack is a row of ticks. This is the triple cut:

| Tick | Boss |
|---|---|
| 1 | steps in |
| 2 | aims: every cut that follows is marked |
| 3 | rest |
| 4 | rest |
| 5 | cut |
| 6 | cut |
| 7 | steps in and aims again |
| 8 | cut |

On the aim tick every hit that follows is marked on the floor: red if it lands next tick, yellow if later. The third cut is aimed again, so you get one tick to leave or to meet it.

![Before a cut: a yellow exclamation mark over the boss, red cells landing next tick, yellow ones later](/blog/voxel-roguelike-soulslike/cut-yellow.png)

Thirteen attacks use the same grammar. A waltz cuts once per beat. A held blade waits two to five ticks, picked by dice, then thrusts one tick later, which catches anyone playing from memory. A ripple sends a ring out one cell per tick: you cannot outrun it, you step into where it has passed. One attack lands every two ticks, twos laid over the threes.

## Meet the cuts, walk out of the shocks

Cuts can be parried; shocks through the ground cannot. The floor already uses two colours to say when, so whether a hit can be met is told by the mark over the boss: yellow before a cut, blue before a shock.

![A ripple called: the mark over the boss is blue, five rings marked to land one per tick](/blog/voxel-roguelike-soulslike/shock-blue.png)

A parry does not knock the boss back, because a combo that ends at its first cut has no rhythm left. It wears down the boss's posture instead: four parries break it, leaving the boss open for six ticks with every hit counting twice.

![Two of the four posture pips lit on the boss bar](/blog/voxel-roguelike-soulslike/posture-pips.png)

## The first version lasted 22 seconds

We balance with a careful bot before a person plays. It killed the first boss in 54 ticks, unhurt, by standing next to it and striking through every wind-up. So the boss now deflects every hit while an attack of its is marked or its blade is raised, and is hurt only in the rests that end each attack and while its posture is broken. With 180 hearts the bot needs 92 seconds with parries and 148 without, unhurt both ways, which also tells us every attack can be avoided.

## The parry input changed twice

It started as the guard button of the other beat modes: press within 0.12 seconds before the beat. The report from play was that pressing on the beat did not parry, and the code gave two reasons. A press on the beat is as often slightly late as early, and late meant already hit. And the guard carried a one-tick recovery, so the second of two presses one tick apart was dropped when it came a few milliseconds early.

The fix is to wait. When a cut is due on the player and nothing was pressed, that tick's result is held for 0.12 seconds; a press in that time parries. The clock does not stop, so the next tick is on time.

Then the guard button went away. There is one attack button: it strikes the way you face, and pressed on the beat of an incoming cut the swing is the parry. A parry has no recovery, so you can meet two cuts in a row and answer at once. Any other press is a plain swing, and nothing is parried while it plays out; otherwise mashing would parry everything.

## What is left

Auto plays the duel and parries, but its parries have no timing. Whether 0.12 seconds either side of the beat is right for a hand is a number we will tune by playing.

## 2026-12-15 — The boss moves big, and the motion ends on the beat

One thing was left after widening the parry window: when to press still had to be counted off the floor's colours. The boss stood in one pose through a whole attack, and an unparried cut is shown 0.12 seconds after its beat, so pressing when you see the blade fall is always late.

Now the boss's body moves on the tick before each hit, and the motion ends on the beat.

- **A cut**: it swells to 1.22 times its size and draws back three quarters of a cell, holds, and in the last 0.1 seconds comes forward over half a cell. The blade arriving is the beat.
- **A shock**: it leaps more than a cell, hangs, and comes down in that same last stretch. Landing is the beat. What cannot be parried moves differently from what can.

![Before a triple cut: the boss drawn back and larger. Coming forward from here is the beat](/blog/voxel-roguelike-soulslike/wind-up-reared.png)

The motion lasts as long as the time left to the beat, so after a cut that waited for a late press the next one is shorter and still ends on time. A ring closing on the player would time the press more exactly, but then the eye goes to the ring and not to the boss; it stays in reserve.

Tests hold the timing. Whether the size is enough for a hand at full tempo is still something to find by playing.

### The floor warning fills up with it

With only the boss moving, the eye is split between the body and a floor that stands still. Now each marked attack fills as one shape: pale red spreads from the middle of the whole of it, deepens, and covers all its cells on the beat. A ring fills from its inner edge outwards. The red and yellow lines and hatch stay.

![A ripple called: the inner ring, landing next tick, is filling as one band; the ring beyond it has just started, pale](/blog/voxel-roguelike-soulslike/warning-fills.png)

It fills over the last three ticks and reads the beat clock every frame, so it pauses with the game and keeps time at any tempo. A see-through red was the first try and drew nothing: the pixel-art view skips see-through faces on the ground. The fill is opaque and its colour does the deepening. A version in between grew a square in each cell, which read as nine warnings instead of one; now one rectangle grows over the whole attack and each cell paints the part of itself inside it.

## History

- 2026-12-14: the Soulslike mode, attacks as rows of ticks, deflect and posture, the attack button as parry
- 2026-12-15: a big wind-up on the tick before each hit, ending on the beat
- 2026-12-15: the floor warning fills up towards the tick its hit lands on
