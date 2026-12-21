---
title: "Beat mode now rewards effects, not gear — one kill can sweep a room"
date: 2026-12-10T15:49:49+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "Once the hero moved freely between beats, the gods stopped being a threat. Pantheon Beat's rewards became effects that stack, set each other off and fuse, and the gods got nine patterns of their own. The turn-based mode is untouched."
---

Clearing a room in Pantheon Beat now deals effect cards instead of weapons and gear. Effects stack, trigger each other, and fuse in pairs. The gods got nastier to match: lightning down your row and column, trading places with you, one-heart copies of themselves.

## A free hero made the gods harmless

In the [previous post](/en/blog/2026-12-10-voxel-roguelike-beat-player-free/) the hero was freed from the beat: about three actions per enemy move at the normal tempo. The gods' patterns were written for one move each. With a bot taking two actions a beat, every simulated run cleared all 20 rooms and lost almost no hearts.

## Effects stack, and every kill sets them all off

![Three effect cards after a cleared room, each with a coloured tag icon; the effects already held sit below as chips](/blog/voxel-roguelike-beat-boons/effect-cards-en.png)

There are 19 effects in eight tags, most with three levels. Effects you hold come up three times as often, and so do effects that share a tag with one you hold (twice as often), so a run leans into its build.

The chains come from one rule: **any kill triggers every on-kill effect, whatever dealt the blow.** That includes an arc, a burst, burning ground, or a god caught in its own lightning. Chain Spark arcs to the nearest enemy, Volatile bursts, Momentum readies the dash, and Leech heals. The arcs and bursts kill in turn.

Some effects only make sense here. Flurry rewards several strikes between two beats, Ignite and Ember Steps burn on the beat, and Frostbite takes a beat away from an enemy.

![Orange embers on the cell the hero left, and the list of effects held under the sword](/blog/voxel-roguelike-beat-boons/embers-and-list.png)

Hold both halves of a pair and the next deal offers their fusion. There are eight of them. Chain Spark + Ignite becomes Plasma: every strike arcs, and every arc sets fire. Both parents keep working inside the fusion.

## The gods' own beat patterns

![Zeus marks the hero's whole row and column a beat before the lightning lands](/blog/voxel-roguelike-beat-boons/zeus-cross.png)

Nine new steps. The four lightning shapes ask for opposite answers:

| Step | Where it lands | Escape |
|---|---|---|
| Cross | your row and column | step diagonally |
| Ring | the eight cells around you | stand still |
| Checker | every other cell nearby, yours included | any step |
| Meteor | your cell and three near it | leave your cell |

The other five steps are swap, double step, four-way beams, a turning pinwheel and phantom copies. Lightning still follows the old rule: calling it hurts nobody, the cells show at once, it lands a beat later on whoever stands there (gods too), and it dies with its caster.

## A copy, not an edit

The turn-based modes had to stay as they were. The beat mode runs its own engine, a subclass of the turn engine, and reads the gods' beat patterns from a separate table applied to copies of the enemy definitions. One line changed in the original engine: its clone now copies as its own kind. Without that, the bot would plan ahead on copies that lack the effects.

## Measured with the bot

| Actions per beat | Patterns | Effects | Rooms cleared (of 20) |
|---|---|---|---|
| 2 | old | on | 20.0 |
| 2 | beat | on | 19.8 |
| 2 | beat | off | 12.0 |

At one action a beat (about the fastest tempo), the Olympus boss room ends 12 runs in 15. The top tempo is now a hard setting.

## Where it stands

These numbers come from a bot. Whether the chains actually feel good, and whether all eight fusions earn their place, is for hands-on play to tell.
