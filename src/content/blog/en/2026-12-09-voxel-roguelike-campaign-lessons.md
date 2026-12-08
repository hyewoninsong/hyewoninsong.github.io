---
title: "One kind of enemy per room — we rebuilt the campaign stages as lessons"
date: 2026-12-09T00:27:49+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "Campaign rooms were 9x7 rectangles with a random mix of enemies. Now a room holds one kind, and the next room holds more of it in a harder formation. Rooms are spirals, rings, piers and long corridors, with height. A bot decided how many of each kind a room can take."
---

A campaign room now holds one kind of enemy. You meet two Athenas, then three in the next room. You learn a pattern from the enemy that has it, not from one figure among three others.

## A stage is two lessons and a boss room

Each stage has four or five lessons. A lesson is one kind of enemy and two hand-placed rooms; the second has more of them on harder ground. A run draws two lessons per stage and plays the simpler one first: rooms 1–2, rooms 3–4, then the boss.

![The two Medusa rooms. Two at the ends of piers on the left; three in a ring-shaped room on the right, the middle one already showing its alert](/blog/voxel-roguelike-campaign-lessons/lesson-pair.png)

| | Before | Now |
|---|---|---|
| Enemies in a room | Bought at random from the stage's 6–8 kinds | One kind |
| Where they stand | Shuffled onto free slots | Placed by hand, the same every time |
| Room shape | 9x7 rectangle | 3x9 to 17x5; 76 of 78 are not a rectangle |
| Height | 5 of 56 rooms | 37 of 78 |

Only the left-right mirror is left to chance, so a room you lost is the same room next time.

## The shape sets the problem

A fox that blinks behind you stands on a path that spirals upward. Bandits that drop from two levels up stand on ledges at both sides. Eight one-hit cultists stand at the four ends of a cross, and you start in the middle.

![Six rooms: a spiral path, a stair three cells wide, five platforms joined by planks, a ring, a cross, a yard with ledges](/blog/voxel-roguelike-campaign-lessons/room-shapes.png)

The screen is 16:9 and most rooms were taller than wide, so ten of them now run sideways: 15–17 cells wide, 4–5 deep, with you at one end and the gate at the other.

![Nine wide rooms, the player at the left end and the gate at the right](/blog/voxel-roguelike-campaign-lessons/wide-rooms.png)

We also removed the rock that hung under every room. Under a ring or a cross it read as scaffolding, even when it followed the outline.

## A bot decided the counts

There is no wait input in this game, so one more enemy can turn a room into a different game. A careful bot played each room 12–16 times and we measured hearts lost.

- Three on the same beat is too many for kinds that blink, charge, or have three hit points. Four foxes cost 2.3 hearts a room; three elephants cost 1.4–2.9 on any ground we tried.
- Putting one of them a beat behind fixed it: three foxes went from 0.8 to 0.3, three lions from 0.9 to 0.
- Putting all three on different beats made it worse (1.8). There is no longer a turn when all of them rest.
- Three assassins among banners cost 2.4; in an open hall, 0. You need room to step back, not cover.

So most kinds grow from two to three, elephants from one to two, and one-hit kinds from five to eight.

## What lost

- **Longer stages that show every kind.** Eleven rooms a stage breaks the boss and reward rhythm built on five.
- **Three rooms per lesson.** Four kinds in twenty rooms.
- **Keeping the random budget with one kind.** The right count depends on the kind and the ground, not on a cost.
- **A sideways lightning room.** Five rows leave nowhere to step back; it went from 0.07 to 0.5–0.7 hearts and stayed upright.

## Where it stands

The bot now loses about one heart over twenty rooms and clears both campaigns; it used to lose about three. Those are the bot's numbers. Whether it feels learnable is for people to say.
