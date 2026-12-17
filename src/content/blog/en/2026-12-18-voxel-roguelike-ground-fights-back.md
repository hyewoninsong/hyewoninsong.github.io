---
title: "The ground joins the fight — seven modes rebuilt, with attacks that read the terrain"
date: 2026-12-18T01:49:32+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "Height in a room is only scenery if no enemy looks at it. We rebuilt the rooms of all seven modes and added attacks that break the floor, freeze water, and strike the low ground and then the high. Screenshots throughout."
---

A golem splits the floor under you, and Zeus strikes all the low ground at once. Where you stand now decides what you have to dodge. Rooms had ledges and bridges before, but most attacks ignored them.

All seven modes on the menu were rebuilt.

![The main menu in Korean, with its seven modes](/blog/voxel-roguelike-ground-fights-back/menu.png)

Three rooms that kept their names, before and after:

![Before on the left, after on the right. The flat Chessboard now has raised squares, the Wheel of Flame has a belt round its lava, and the Plum Summit has stone poles and a stream](/blog/voxel-roguelike-ground-fights-back/before-after.png)

For the pictures of attacks below, the enemy was set to repeat that one attack. The rooms and effects are the game's own.

## New Run: every land has its own rooms

Rooms used to come from one list whatever the land, and 2 of 33 ordinary rooms had any height. Now 29 rooms are split between meadow, dunes, snowfield and ember cave, and nearly all have height.

![Six meadow and desert rooms: an island between channels, a hill fort, a hollow, an oasis, canyon bridges, a buried pyramid](/blog/voxel-roguelike-ground-fights-back/run-rooms-1.png)

![Six snow and ember rooms: frozen falls, a chessboard, the golem yard, a vent field, a basalt stair, a lava river with gates](/blog/voxel-roguelike-ground-fights-back/run-rooms-2.png)

Rooms also mix fewer kinds of enemy, so you can read what they ask. Over 60 generated runs, rooms past the tenth mostly held six to eight kinds before; now it is mostly three or four, and never more than six. Kinds that suit the ground turn up more often.

Enemies use the ground too. Archers climb between shots. The golem marks your cell and the one on each side, and a turn later all three fall away for good. It never does this to someone right beside it, so closing in is the answer.

![The golem's attack: three cells marked, the floor drops with the player on it, and the hole stays](/blog/voxel-roguelike-ground-fights-back/crack.png)

The Watcher's frost hurts, but it also freezes the water it crosses, which opens a way over its own moat.

![The Watcher's frost: a lane marked, the frost passing, one cell of the moat turned to ice](/blog/voxel-roguelike-ground-fights-back/freeze.png)

## Pantheon and Murim: gods and sects on ground that suits them

Both campaigns keep one kind of enemy to a lesson room. The Pantheon had 27 of 44 rooms redrawn, Murim 41 of 42.

![Nine Pantheon rooms, among them a stair of belts that push you back, a sphinx among four gates and Poseidon's channels](/blog/voxel-roguelike-ground-fights-back/myth-rooms.png)

Poseidon and Raijin strike all the shallow water in the room. One step onto dry ground is enough, so their rooms always keep some close by.

![Poseidon's attack: all the shallow water is marked, then spouts rise; the player on dry ground is untouched](/blog/voxel-roguelike-ground-fights-back/surge.png)

Murim got no new attack. Eleven fighters learned moves the game already had, and the ground did the rest.

![Nine Murim rooms: terraces, plum poles joined by planks, opposing belts, gates, ice, ink pools and a throne](/blog/voxel-roguelike-ground-fights-back/murim-rooms.png)

## Pantheon Beat: one step up is enough

This mode used to borrow the campaign's rooms. It now has 32 of its own.

![Nine Pantheon Beat rooms, from a water basin to Kali's arena](/blog/voxel-roguelike-ground-fights-back/beat-rooms.png)

One new attack strikes only the ground at your height. You don't have to run; you have to climb.

![Raijin's attack marks the grass the player stands on and leaves out the stone ledge](/blog/voxel-roguelike-ground-fights-back/level.png)

## Boss Rush: one idea per arena

![The six arenas: a throne terrace, a sunken court, a rock ringed by water and ice, a pit with a raised rim, a lava river, an hourglass](/blog/voxel-roguelike-ground-fights-back/rush-arenas.png)

Zeus, the Sphinx and Kali burst all the low ground, and next time all the high ground. That can be half the room, so the blow waits one extra beat for every three steps between you and safety.

![Zeus marks the low ground in yellow, then red, then lightning falls; the terraces stay clear](/blog/voxel-roguelike-ground-fights-back/heights.png)

Another attack bursts every cell beside water or lava. Fujin can freeze water, which makes the next one smaller.

![Anubis: only cells touching the pools are marked, and they burst two beats later](/blog/voxel-roguelike-ground-fights-back/flood.png)

## Soulslike: one duel became three

The Plum Sword Saint now stands between the Bronze Arhat and the Heavenly Demon.

![The three arenas: wooden terraces, stone poles with a stream, an altar between ink pools](/blog/voxel-roguelike-ground-fights-back/soul-arenas.png)

When the Arhat rings the bell, the low ground shakes and then the high. Climb, then come down. The red filling outward is the time you have left.

![The bell: the yard floor in the top row, the wooden terraces in the bottom row](/blog/voxel-roguelike-ground-fights-back/toll.png)

The Heavenly Demon breaks the floor, and it stays broken until the duel restarts.

![The Demon's attack marks a cross and both diagonals; after two of them, holes remain](/blog/voxel-roguelike-ground-fights-back/ruin.png)

## Lamp Tour: the lanterns turn on you

This was Pantheon Beat by night. It now has four stages of its own, where lanterns are both landmark and cover.

![Six Lamp Tour rooms lit by lanterns and lava](/blog/voxel-roguelike-ground-fights-back/lamp-rooms.png)

The gods set them alight. Up to three lanterns near you are marked, and a beat later the cells round them burn.

![Inari's attack: the cells round three lanterns are marked, then burn](/blog/voxel-roguelike-ground-fights-back/kindle.png)

## Changing the floor can lock the game

- **Wing Boots left a player stuck in the air.** Flyers don't fall, so when the floor went they stood over the hole and could not move any way. Cells under a flyer no longer break.
- **A hole can cut off the exit.** So before a cell goes, the game checks that every other cell still has a way out.
- **Frost froze dry ground.** Rooms iced over until our test bot slid past an enemy forever. It now freezes only water and lava.
- **Three levels of height pushed the door off screen.** Rooms seven rows deep stop at two.

The boots and the frost were hard to catch in screenshots. The clue was one line saying the bot never finished the room.

## Where it stands

A careful bot played a few runs of each mode. It lost no hearts in 40 of 44 Pantheon rooms and 40 of 42 Murim rooms, and beat every Boss Rush and Soulslike boss on the first try. The Pantheon's Kali room still costs it 1.5 hearts, and it failed to finish two of six New Runs by shuffling between safe cells.

Those are small samples, and a bot can't say whether it is fun. That part is for people.
