---
title: "Enemies that stand on four and nine cells — and why the 3x3 ones don't charge"
date: 2026-12-09T02:41:08+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "Every enemy stood on one cell. Now four of them stand on 2x2 or 3x3: a minotaur that tramples, a sphinx that slams, a stone lion that lands on you, a tortoise that shakes the floor. Which attack each one got was decided by one question: can you leave it in a single step? A bot then redrew two rooms."
---

The campaigns now have enemies that do not fit on one cell. The minotaur and the stone lion stand on 2x2 cells, the sphinx and the black tortoise on 3x3. Until now a "big" enemy was a one-cell enemy drawn large.

## A big enemy is a square that moves as one

Its whole square is its body: hit it from any side, walk into none of it. It moves one cell at a time and only where the whole square fits on level ground, so a single pillar or a step stops it. It is too heavy for knock-back, ice or conveyor belts.

![The four big enemies and their marks: a lane two cells wide in front of the minotaur, a ring round the sphinx, a stone lion crouching at the 2x2 the player stands in, a chessboard round the tortoise](/blog/voxel-roguelike-big-enemies/four-marks.png)

| | Stands on | Attack | Way out |
|---|---|---|---|
| Minotaur (Olympus) | 2x2 | turns to you, then runs a lane 2 wide and 3 long | one step out of the lane |
| Sphinx (Duat) | 3x3 | slams the 16 cells round it | one step back |
| Stone lion (Shaolin) | 2x2 | crouches, then lands on the 2x2 you stood in | one step out of the square |
| Black tortoise (Wudang) | 3x3 | shakes every other cell, two cells out | one step, any direction |

Every attack is marked on the floor a turn ahead, as one shape joined to the enemy's feet.

## One step decided who gets what

There is no wait input and you move one cell a turn, so a marked attack must be escapable in one step. Big attacks are wide, and that rule bites at once.

- **No 3x3 charge, no 3x3 landing.** From the middle of a lane three wide, or of a 3x3 landing square, safety is two steps away. Only the 2x2 enemies trample and crush.
- **No slam two cells thick**, for the same reason.
- **The quake is a chessboard.** Fill the whole area and it cannot be dodged; mark every other cell and all four neighbours of a marked cell are safe.
- **Not four linked units.** One unit that owns a square let nearly every existing attack work unchanged; a group would have needed a special case in each.

## A bot redrew two rooms

A careful bot plays each room 16 times and we count the hearts it loses.

**A sphinx must not be able to follow you into a dead end.** In the first room the bot lost a heart every time: it backed into the entrance, the sphinx came after it, and every cell it could reach was on the ring. Narrowing the entrance did nothing. Height did: a big enemy only stands on level ground, so raising the arena one step above the entrance stops it at the edge. Loss: 0.

**A four-cell charge is a chase.** The minotaur ended three cells past a player who had stepped aside, and its rest turns were spent walking after it. Two of them cost 0.93 hearts. Three cells and a longer rest: 0.

Seven of the eight rooms now cost nothing; the two-lion room costs 0.06.

## The art is not there yet

The models went through two rounds, each judged by a reviewer who was not told what changed. Round one got the same verdict four times: a one-cell creature, enlarged. The mane was dots on a cap; the snake was a lump on a shell.

![The stone lion in round one and round two: in the second the mane blocks stand out beside the head and the teeth show](/blog/voxel-roguelike-big-enemies/lion-rounds.png)

Round two moved each signature outside the outline. In a blind side-by-side it won for the sphinx, the lion and the tortoise, and lost for the minotaur, whose new amber horns read as gold armour next to its gold belt. The minotaur went back to its pale horns.

Winning the pair is not passing: all four sit near 3 out of 5. Attack poses barely differ from standing, the mane reads as blocks rather than curls, and the sphinx's lion body hides behind its head. The rules and rooms are done; the art gets more rounds.
