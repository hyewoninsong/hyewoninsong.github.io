---
title: "The pixels were changing, not moving — idle motion in whole art pixels, on one beat"
date: 2026-12-12T01:09:33+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "In our 3D-to-pixel-art view, an idle character did not look like it was moving; edge pixels just flickered. We tried five fixes one at a time and measured each frame by frame. Four stayed, one came out."
---

Leave the pixel-art view on and watch a room: the hero breathes, the pines sway. It did not read as motion. It read as pixels changing. Now everything that idles moves once every 0.4 s, by one art pixel, as a block. Before on the left, after on the right.

![The hero standing still, twice. On the left the edge pixels of the sword and scarf flicker without pause; on the right the upper body drops one pixel and comes back](/blog/voxel-roguelike-pixel-idle-motion/hero-before-after.gif)

## The motion was smaller than one art pixel

The view cuts the 3D picture into 5-pixel blocks every frame; nine samples in a block vote for a palette colour ([previous post](/en/blog/2026-12-07-voxel-roguelike-pixel-view-blind-pair/)).

An idle breath lifts the hips by 0.2 of an art pixel. A pine's top leans by about 0.4. Nothing can move 0.2 of a pixel, so the only thing that reaches the screen is the vote of an edge pixel tipping one way and back.

A screenshot cannot show this, so we first wrote a tool that reads four seconds of frames and counts three things: how often anything changes, how many art pixels change at once, and what share of them changed alone, with no changed neighbour. The map below marks every art pixel that changed. The insides are still; only the edges change.

![The hero and a pine, each next to its change map. Changed pixels sit only on the outlines, the sword and the scarf](/blog/voxel-roguelike-pixel-idle-motion/change-map.png)

Around the hero something changed on every frame, 60 times a second, about 7 pixels at a time, 59% of them alone. Hand-drawn pixel animation is the opposite: rarely, many pixels at once, by whole pixels.

## Stepping time was not enough

First we stepped time: idle clips and sway updated 8 times a second. Changes fell from 60 to 7.5 a second, but each was still a handful of edge pixels. Slower flicker is still flicker. The amount has to be a whole pixel, not only the moment.

- An idle is now two drawings, 0.4 s each. In the second, everything above the hips is the same picture exactly one art pixel lower and the legs give. A vertex shader does it; the drop is "one art pixel on screen" converted to world height.
- A tree's lean is tripled, rounded to whole art pixels, and updated on the same 0.4 s beat.

![The hero in three stages: before, time stepped, whole-pixel motion](/blog/voxel-roguelike-pixel-idle-motion/hero-steps.gif)

![A pine in three stages: before, time stepped, whole-pixel motion](/blog/voxel-roguelike-pixel-idle-motion/pine-steps.gif)

| | changes per second | art pixels per change | changed alone |
|---|---|---|---|
| before | 60 | 6.9 | 59% |
| time in 8 steps | 7.5 | 27.7 | 34% |
| one pixel on the beat | 2.5 | 151 | 1% |

## The same character was cut differently on every cell

A grid cell is 12.8 art pixels wide, so a character's offset against the pixel grid differed from cell to cell. In the top row below, facing right and facing left have different outlines. The camera already moved on the art-pixel grid; now each model is nudged by less than a pixel onto it before drawing. In the bottom row left and right are exact mirrors.

![The hero on three cells. Top row: left and right outlines differ. Bottom row: they mirror each other](/blog/voxel-roguelike-pixel-idle-motion/grid-snap.png)

We also let arms, scarf and weapon take the far pose of the original breathing clip on the second drawing, so the figure is less stiff. The numbers stay the same.

## Holding last frame's colour made it worse

The last idea was hysteresis: an art pixel keeps its colour unless another colour leads by three of the nine votes. From the diagnosis it looked like the textbook fix.

Top row without it, bottom row with it. In the middle drawing the hat drops only half way and the face outline thickens: part of the first drawing stays in the second.

![Two rows of three drawings of the hero. In the bottom row the middle drawing has a squashed hat and a thicker outline beside the face](/blog/voxel-roguelike-pixel-idle-motion/hold.png)

Once motion is whole pixels there is no near-tie flicker left to hold; the hold only stops pixels from following a clean one-pixel shift. Pixels changing alone went from 1% to 7% on the hero and from 2% to 20% on one enemy. We measured margins of three, two and one vote, none beat no hold, and it came out.

## Where it stands

Idle now reads as pixel animation. When this was first written, moves and attacks still travelled smoothly before landing on the grid; now they are held pictures too (see 2026-12-12 below). And none of this is visible in a still: to fix motion, extract the frames and count.

## 2026-12-07 — Checked on the hero only, and neighbours were a frame apart

The numbers above came from the hero and two enemies in one room. There are 68 models; 15 have no hip bone (slimes, frogs, bats) and six enemies fly. Lined up in the pixel view and read frame by frame, they showed three things.

- Every unit kept its own beat clock, and half of them started 0.4 s ahead. Two clocks with the same period and a different start do not roll over on the same frame, so neighbours changed one frame apart. The room now counts the beat once, and characters and trees read the same number.
- An enemy standing since the room was built held its rest pose until its first beat. The first drawing is now posed the moment it starts to idle.
- Models without hips squashed over a fixed height whatever their size. Now it is 15% to 45% of the model's height.

The first diagnosis was wrong. The frog and the slime showed only four or five changed pixels between their two drawings, so we blamed their height. Fitting the squash to the height changed nothing. The mistake was in how the second drawing was picked: "the first picture that differs from the first one" was the frame on which a neighbour had already stepped. Listing the pictures frame by frame, the frog changed 47 pixels on frame 24 and 5 more on frame 25. It had been squashing correctly all along; the five pixels belonged to the neighbour caught in the same crop.

All 17 now have exactly two drawings and change on the same frames. Below: each model's first drawing, second drawing, and the pixels that differ.

![Two drawings and their difference for a bat, a boar, a boulder, an eye, a frog, a ghost, a knight and a mole. The difference is spread evenly along each outline](/blog/voxel-roguelike-pixel-idle-motion/mobs-two-drawings.png)
 Low creatures give at the bottom; flyers bob as a whole.

![Slimes, an octopus, a snake and four flying gods in a row, moving one pixel on the same beat](/blog/voxel-roguelike-pixel-idle-motion/mobs.gif)

None of this shows on one character. A beat that is off only shows where two stand side by side, and only when you count pictures and frames of change per unit. A total hides a one-frame offset.

## 2026-12-12 — The walk was too smooth; then the whole room went on one clock, drawn only when it ticks

From a phone recording: "the hero's move is too smooth to look like pixel art." We had held the idle and left everything that moves alone. Cut a step out of the recording and every frame is a slightly different picture.

![Eight consecutive frames of one step from the phone recording. The body tilts and the scarf and legs change on every frame](/blog/voxel-roguelike-pixel-idle-motion/phone-walk.png)

A 3D model that leans a little each frame, cut into art pixels again, is re-drawn rather than moved. We wrote a script that counts, on a recording, how many new pictures appear a second and how long each is held. On the phone: 47 a second while moving, 92% shown for a single frame. A hand-drawn step has three or four.

### Three fixes

First, clips (walk, attack, hit) at 12 pictures a second, the effects' rate, and the way between cells in three held places. Half as many pictures, but half of them still lasted one frame.

Slowing every clock to 4 a second showed why: changes came in pairs. The second frame of each pair changed only the shadow's rim and the outline (bottom row below; pink is changed).

![Two rows of three. Top: the whole figure changed. Bottom, the next frame: only the shadow rim and a few outline pixels](/blog/voxel-roguelike-pixel-idle-motion/two-frame-lag.png)

The snap to the art-pixel grid ran in `frame_pre_draw`; the figure moved that frame, its shadow and outline passes the next. We snap where the position is set, and replaced per-unit timers with one room clock, so pose and place change on the same frame.

Six consecutive frames, four rows: before, clips held, one clock, final. The top row changes every frame; the bottom holds one picture for five.

![Four rows of six consecutive frames of the hero; lower rows repeat the same picture across more frames](/blog/voxel-roguelike-pixel-idle-motion/held-strip.png)

### Everything else on the same clock

Effects, shots, hit flashes, deaths, traps, water, the marks over heads and the screen shake each kept their own time: over the whole room, 25 pictures a second, 44% one-frame. Now one clock (12 a second) drives them all. World tweens are paused at the end of each frame and stepped together on the tick (`Tween.custom_step`); frame cycles and shader time read the same clock. The HUD stays smooth.

Some still slipped through: enemy turns create tweens inside timer callbacks, after every `_process`, so they advance once before anything can pause them. Instead of chasing each one, the pixel view now draws the world only when the clock ticks (and on the frame of a press, so input still answers at once).

![Effects demo, before and after: on the right the lightning and bats hold, then change together](/blog/voxel-roguelike-pixel-idle-motion/effects-before-after.gif)

![The walk, before and after](/blog/voxel-roguelike-pixel-idle-motion/walk-before-after.gif)

| 60 fps recording | new pictures / s | frames held | one-frame pictures |
|---|---|---|---|
| move, start | 55 | 1 | 98% |
| move, clips held | 24 | 1 | 51% |
| move, one clock + snap | 17 | 4 | 32% |
| move, final (whole room) | 14 | 5 | 19% (presses) |
| effects, before | 15.5 | 3.5 | 23% |
| effects, after | 9.8 | 5 | 0% |

The first three rows count a box round the hero, the rest the whole room. Switch the view off and everything is drawn every frame, smooth as before. Drawing the world 12 times a second instead of 60 also eases the GPU. Still open: the camera pans on ticks too, fine in today's small rooms.

Neither a still nor one character shows any of this; record, and count the whole room. And gating *when the world is drawn* leaves no gaps that holding tweens one by one does.

## History

- 2026-12-07 — Idle motion in whole art pixels on one beat. Hysteresis taken back.
- 2026-12-07 — Every enemy checked in a row. One beat clock for the room; the squash of models without hips fitted to their height.
- 2026-12-12 — Moves and attacks held at 12 a second, the one-frame snap lag fixed, then every animation on one room clock with the world drawn only when it ticks.
