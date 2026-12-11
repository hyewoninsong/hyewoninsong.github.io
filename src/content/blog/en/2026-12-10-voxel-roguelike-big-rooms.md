---
title: "Rooms bigger than the screen, and a camera that follows"
date: 2026-12-10T23:31:56+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "Every room used to fit on one screen. Now the camera checks each axis separately and follows the hero only along the one that doesn't fit, and Pantheon Beat has one 21x15 room in every stage."
---

Once per stage, Pantheon Beat now has a room that does not fit on one screen. You start at the bottom and the camera follows you up to the exit.

## Every room used to be one screen

The campaign rooms are hand-drawn and small. The largest is 17x9 cells, and the game zooms so the whole room fits on screen.

![A normal room: the whole room fits and the camera stays still](/blog/voxel-roguelike-big-rooms/normal-room.png)

## The camera checks each axis separately

The follow camera itself existed from day one. But it switched on at a fixed size (wider than 19 or deeper than 10 cells) and never looked at the zoom or the screen. Now it checks each axis at the current zoom and screen size. If the room fits along an axis, the camera stays centred there as before. If it doesn't, the camera keeps the hero mid-screen and stops at the room's edge.

![A 40x30 test map: only part of it shows, with the hero in the middle](/blog/voxel-roguelike-big-rooms/big-map-centre.png)

## The hero hid under the HUD

At first the camera left the same margin at the edge as a room that fits. At a corner that put the hero right under the gear panel. Now the margins are wider while the camera follows: 22% of the screen width on each side, 250px above and 110px below. The edge clamp also used the internal 3D viewport's size, which is drawn smaller in the pixel-art view, so it was wrong only in that view. It now uses the real screen size.

![Before: the hero at the corner, covered by the gear panel](/blog/voxel-roguelike-big-rooms/corner-under-hud.png)

![After: the same corner, clear of the HUD](/blog/voxel-roguelike-big-rooms/corner-clear.png)

## One big room per stage, filled by the lesson

A stage has five rooms: two rooms for each of two lessons, then the boss room. Each lesson introduces one kind of god. In the beat mode, the second room of one lesson (room 2 or 4, picked by the run's seed) becomes the stage's 21x15 big room. There are four: Agora of the Gods, Field of Reeds, Plain of High Heaven and Slopes of Meru.

The big room has no gods of its own. The lesson it replaces fills it: six of a small god, or three of a big one like the minotaur or the sphinx. One layout per stage beats drawing twenty more rooms or stretching stages to six rooms. The turn-based campaigns never see these rooms.

![Agora of the Gods with six Hermes](/blog/voxel-roguelike-big-rooms/agora-hermes.png)

![The same room holds only three minotaurs](/blog/voxel-roguelike-big-rooms/agora-minotaur.png)

![Slopes of Meru: two lava rivers, one bridge](/blog/voxel-roguelike-big-rooms/meru-agni.png)

![Plain of High Heaven on a phone](/blog/voxel-roguelike-big-rooms/heaven-touch.png)

Tests build every stage, god, mirror and round, and check that no path is blocked and that no god aims at the spawn on turn one. In the bot balance run (40 runs of 20 rooms), every room was still cleared and hearts lost per room stayed about the same.

## Next: getting hit from off screen

Gods under the top buttons, or past the edge of the screen, start moving before you can see them.

![Field of Reeds: the sphinxes behind the top HUD](/blog/voxel-roguelike-big-rooms/reeds-sphinx.png)

![A few steps up, a sphinx is already in front of the hero](/blog/voxel-roguelike-big-rooms/reeds-closing.png)

An edge marker alone won't fix this. Next we'll rethink when a god starts to move at all.

## 2026-12-10 — Getting hit from off screen: wake on sight of the screen, not on a line of sight

No code yet; this is the plan. Right now no god is ever asleep. Every one moves from the first beat, so in a big room the off-screen ones are already on their way.

| Option | Good | Bad |
|---|---|---|
| An edge marker | Simple | You still get hit; you just see it coming |
| A real line of sight | Stealth play | Rooms have few walls, flyers ignore them, and a sight longer than the screen brings the problem back |
| Wake inside the visible rectangle round the hero | "Only what you have seen moves" is the whole rule | Has to be fixed in cells, not read from the camera |

We're going with the third:

1. A god wakes when it enters a rectangle round the hero, sized in cells. That rectangle is the visible screen minus the strip under the HUD. Because it is counted in cells, the game rules never need the camera, and tests and bot runs work as before.
2. Once awake, it stays awake. No pulling gods along and parking them again.
3. Its first beat awake is a "!" and a turn to face you, never a hit.
4. Maybe: a god that wakes also wakes nearby gods of its kind.
5. Markers only for gods that are awake but off screen.

Big rooms become fights against one group at a time. Small rooms don't change. Still open: beat mode only, or the turn-based campaigns too, and whether gods wake as a group from the start.

## History

- 2026-12-10 — Follow camera for rooms bigger than the screen; one big room per stage in Pantheon Beat.
- 2026-12-10 — Plan for off-screen hits: wake gods inside the visible rectangle, warn for a beat first.
