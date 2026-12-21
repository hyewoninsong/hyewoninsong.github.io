---
title: "The monster pattern editor traded 29 text buttons for grids that move"
date: 2026-12-18T01:38:43+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "In the Workshop you now pick a monster's moves by watching them happen on a small grid. Paint cells with a drag, reorder by dragging, and design where lightning or fire lands on each coming beat."
---

When you build a monster in the Workshop, you now choose its moves by watching them. Each card holds a small grid where your monster really chases, slams or burrows, and a new page lets you design where lightning lands beat by beat.

The [Workshop](/en/blog/2026-11-27-voxel-roguelike-workshop/) is where players make their own maps and monsters. Its pattern editor was the least friendly part.

## A name did not tell you what a move does

![The old page: 29 buttons of two or three letters in five rows, with no hint of what each does](/blog/voxel-roguelike-pattern-editor/before-text-buttons.png)

To learn what "mirror" or "fuse" did, you had to add it and read one line of text. Which cells it hit was not in that line either. This is the same page now:

![The Close tab: charge, stomp, slam and quake each show the cells they will hit in red](/blog/voxel-roguelike-pattern-editor/cards-close.png)

The green face is the monster you are making and the teal dot is the hero. Red cells are hit next turn. Moves are grouped by use, so you see around ten at a time.

![The Far tab: a shot covers a long cross, others mark scattered cells, and pulls and pushes are pink](/blog/voxel-roguelike-pattern-editor/cards-far.png)

The pattern on top is a row of the same cards. Only the chosen one moves; the rest are stills with arrows, so a long pattern stays calm.

## The pictures are the game, played small

Hand-drawn diagrams would go on showing the old rule after a move changes. So each card draws what the game's own turn engine does on a small lawn. Change the rule and the card follows. All of them together take about 0.035 seconds to work out.

The preview on the right used to show a monster standing still. Now it plays your whole pattern, turn after turn. Here is "chase, slam":

![Six moments of the preview: the monster steps closer, marks the eight cells around it, hits the hero, and steps in again](/blog/voxel-roguelike-pattern-editor/preview-chase-slam.png)

Burrowing and coming up under the hero is far quicker to see than to read:

![Three moments: the monster is gone underground, the hero's cell is marked red, and the monster bursts out there](/blog/voxel-roguelike-pattern-editor/preview-burrow.png)

Tap the grass and the hero stands there, so you can compare far and close. Pause and Next turn step through it.

## Paint the cells, drag the cards

Marking cells took one tap each, sixteen for a ring two cells out. Now a drag paints, and seven ready shapes are one tap away.

![The shape page: a fan was picked and the board, the three cards and the preview all show the same fan](/blog/voxel-roguelike-pattern-editor/shape-board.png)

If the first cell was empty the drag marks; if it was marked the drag clears. No pen or eraser to pick. With mirroring on, the other side fills in too.

![Mirroring on: a dashed centre line with the same wing shape on both sides, used by the cards too](/blog/voxel-roguelike-pattern-editor/shape-mirror.png)

Hold a card for 0.25 seconds and it lifts; drag it and the others make room. The hold is what tells it apart from swiping the row.

![Three moments of the row: card 3 is lifted, dragged right while two cards slide left, and dropped as number 5](/blog/voxel-roguelike-pattern-editor/card-drag.png)

Undo works here as well, and one drag is one undo.

## Design where each beat lands

Every attack so far was over in one hit. "Inner ring on beat one, outer ring on beat two" was impossible, so there is a new page for it.

![The first view of the page: four ready designs (rings spreading out, cross then corners, rolling in, sweeping across) and a blank start](/blog/voxel-roguelike-pattern-editor/storm-ready.png)

Start from one of four designs or from a blank board, with up to four beats. While you paint a beat, the one before shows lighter and the next one shows as yellow outlines.

![Editing beat 2 of the spreading rings: the middle ring is red, beat 3 is outlined in yellow, and fire is chosen](/blog/voxel-roguelike-pattern-editor/storm-beats.png)

It lands around the monster, or on the cell where the hero stood when it was called.

![Aimed at the player: a cross on beat 1 and the corners on beat 2, so stepping diagonally out of the cross gets you hit next](/blog/voxel-roguelike-pattern-editor/storm-cross.png)

In play, the next beat is red, the one after is yellow, and later ones are a darker yellow.

![Two turns in the game: three rings in red, yellow and dark yellow, then a turn later the middle ring is red while the monster has moved and marks a slam](/blog/voxel-roguelike-pattern-editor/game-calls.png)

## The monster does not stop to watch

In this game, a skill marked on the floor takes its owner two turns: the call and the landing. Otherwise two warnings run together into one shape. By that rule, a four-beat call would leave the monster standing still for four turns, a free target.

So this one is an exception. The monster carries on with its pattern, and the call gets an outline of its own. That is why two red areas can overlap above and still be told apart.

![Lightning strikes the middle ring while the monster slams the cells around it; the outer ring is red for the next beat](/blog/voxel-roguelike-pattern-editor/game-lightning.png)

In return, a monster can have only one call going at a time, and it ends if the monster falls. Other monsters get hit by it too.

## Five kinds, the same warning colours

You also pick what falls. For now it changes the look and the sound; the damage is the same.

![The same design in four kinds: flames, icicles, green poison and purple darkness standing in a ring](/blog/voxel-roguelike-pattern-editor/game-kinds.png)

The editor's preview uses your choice too.

![Fire rising around the monster on beat 1 in the editor's preview](/blog/voxel-roguelike-pattern-editor/storm-fire-preview.png)

The floor marks keep their colours whatever you pick. Orange for fire would look nice, but red and yellow already mean "when". They hold up in the pixel-art view as well.

![The same scene in the pixel-art view, with the red and yellow rings still distinct](/blog/voxel-roguelike-pattern-editor/pixel-view.png)

## What went wrong on the way

- **The ice looked like paintbrushes.** Square blue blocks with a white tip. It only showed once all the kinds were side by side in one picture. They are pointed cones now.

![Ice before and after: square blue blocks that read as brushes on the left, pointed icicles on the right](/blog/voxel-roguelike-pattern-editor/ice-before-after.png)

- **The chosen card lost its colour while held.** A toggle button flips its look while pressed. Nobody notices on a tap, but press-and-hold made it obvious. Colour now only says "chosen"; being pressed shows as the card shrinking slightly.
- **I fixed the wrong one of two near-identical functions.** The check for a call just made went into the function that decides whether a monster rests. The test that watches the monster keep moving caught it at once.

## Where it stands

This was checked with automated tests and screen captures. Painting and dragging on a real phone, and listening to each sound, are still to do. Whether fire should burn and ice should slow is undecided.
