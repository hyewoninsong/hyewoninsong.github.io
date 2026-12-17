---
title: "Players draw their own monsters, and mark where they hit, cell by cell"
date: 2026-12-18T00:55:17+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "A workshop where the player makes maps, creatures and floor tiles. Patterns are built from fixed steps plus cell shapes drawn on a grid, not scripts, so the rule that every hit is announced a turn early holds for anything a player makes."
---

Players can now build a map, draw a monster on a 16x16 board and decide what it does on each turn. The editors we already had needed a three-button mouse and wrote the game's own data, so they were hidden on a phone and a player could make nothing.

## Three makers, all taps and drags

| Screen | What it does |
|---|---|
| Creature Maker | Draw it, then build a pattern that runs one step per turn |
| Tile Maker | Draw a piece of floor and give it a beat: rest, strike, push |
| Map Maker | Raise and lower ground, place both of the above next to the built-in ones, play it |

A pattern is picked from the steps the built-in enemies use, plus two that take a **shape the player marks on a grid**: `strike A` hits the marked cells, `hop A` jumps to the marked cell nearest the player.

![Pattern page: the step strip on the left, a T shape marked on a 7x7 grid, the same shape in red on the preview lawn](/blog/voxel-roguelike-workshop/pattern-editor.png)

This page has changed completely since: [text buttons became grids that move](/en/blog/2026-12-18-voxel-roguelike-pattern-editor/).

![Map Maker with two drawn creatures, a statue and tiles showing the cells they strike](/blog/voxel-roguelike-workshop/map-maker.png)

## A drawn monster is a thick cut-out, not a sprite

The game is 3D with cartoon shading. A flat quad would take no light and cast no shadow. So each pixel becomes a small block, three pixels deep, leaning back 24 degrees toward the camera. It is lit, shadowed and outlined like the models. It never turns sideways, where it would be a sliver; it mirrors when it looks left.

![In the game: a drawn creature has turned toward the player and its T-shaped strike is marked in red](/blog/voxel-roguelike-workshop/in-game.png)

## Why fixed steps and shapes instead of scripts

The game's rule is that every hit shows a turn early. Free-form scripting cannot promise that for player-made content. With a fixed vocabulary and drawn cells, the engine can always compute and mark what will be hit.

Shapes that turn toward the player were the hard part: aim at the moment of the strike and the marked cells are not the cells that get hit. So the creature turns and locks its aim **at the end of the turn before**. The player gets one turn to step out.

What lost:

- **Making the old editors work on a phone.** They are built on hover and right-click and must keep writing the game's data. Separate screens, shared logic and rendering.
- **Embedding creatures in the map file.** Self-contained, but tuning a creature would not change the maps that already use it. Maps refer to ids instead.
- **Blocks with a drawn top.** Block ids are integers in every map file and the terrain shader has no UVs. A drawn tile is a thin slab on the trap layer; one that only rests is decoration.

## Ids are made once

Maps point at creatures and tiles by id. The id is made from the name at the first save and never changes, so a rename cannot empty a map. A deleted creature is left out; a deleted tile is plain floor. Normal runs never load workshop content, so balance does not depend on what is in someone's folder.

## Where it stands

Checked on the desktop with scripted clicks; drawing with a finger on a phone is untested. No sharing and no per-tile timing offset yet. (A second drawing frame arrived in December; see below.)

## 2026-12-09 — Fifteen places where hand-building a creature got stuck

Since then the Creature Maker gained a **figure**: a body of blocks that walks and swings, next to the 16x16 drawing. Building one by hand kept stalling in the same places. Blocks went on one at a time, you could not tell where one would land, and the inside could not be reached without carving the front away. We listed fifteen of those and fixed each in its own change.

### See it before it lands, place many at once

A ghost block shows where Add will put the next block: on hover with a mouse, under the finger while it is down. A 3x loupe sits above-left of the finger, and a tap is committed on release, so the aim can be corrected first.

![Corner view, finger down with Add: the target and its mirrored twin are outlined, and the loupe magnifies the area around the finger](/blog/voxel-roguelike-workshop/aim-loupe.png)

**Pull** drags a face out n blocks. **Box** fills a dragged rectangle. Carve can go several layers deep.

![Pull on a hair block, dragged out four blocks](/blog/voxel-roguelike-workshop/pull-ghost.png)

### Reaching the inside and the back

**Cut** hides the n layers nearest the viewer; every tool works on the slice it shows.

![Cut 5 of 12: the front of the face is lifted away and the inside of the head is ringed in blue](/blog/voxel-roguelike-workshop/depth-cut.png)

The preview turns and tilts when dragged, and a tap on it turns the board to the side the camera faces.

![The preview turned to the back while the board still shows the front](/blog/voxel-roguelike-workshop/orbit-preview.png)

### Editing without redrawing

**Select** grabs a dragged rectangle through the full depth; selections move, copy, flip, and one half can be copied onto the other. Lifting the head one step detached it, and the loose-block bar appeared: **Find** turns the board to it, **Join** builds the shortest bridge, **Remove** deletes only what floats.

![The head selected, tinted cyan, 190 blocks](/blog/voxel-roguelike-workshop/select-head.png)

![After moving the head up: the neck is broken and the loose-block bar offers Find, Join and Remove](/blog/voxel-roguelike-workshop/select-moved-up.png)

![Two stray blocks ringed in red, with the same bar](/blog/voxel-roguelike-workshop/loose-bar.png)

### Which bone carries which block

New blocks inherit the bone of the block they grow from, so a sword pulled out of the hips stayed still while the arm swung. **Auto parts** gives each bone a capsule and re-hangs blocks on the nearest one. The first version turned the sword tip, which reached head height, into head, so the blade would swing with the arm and the tip bob with the head. Now only blocks inside a capsule are decided by distance, and each piece sticking out (sword, wing, tail, horn) goes whole to the bone it touches most.

![Show parts: two swords grown from the hips share the body's grey](/blog/voxel-roguelike-workshop/sword-on-hips.png)

![After Auto parts: each sword, tip included, is on its arm](/blog/voxel-roguelike-workshop/sword-auto-parts.png)

### Colour and shade

Lighter and Darker move Oklab lightness in even 0.07 steps and keep the hue; a colour wheel picks anything else, and the figure's own colours sit in one row. **Auto shade** lightens tops one step, darkens sides and back one step and undersides two, and leaves the front, where eyes and belts are painted. It always works from each block's base colour, so pressing it twice changes nothing.

![The colour picker: wheel, hex field, a large Done button](/blog/voxel-roguelike-workshop/colour-picker.png)

![A monk after Auto shade; the status line says hand-painted faces were replaced and Undo brings them back](/blog/voxel-roguelike-workshop/auto-shade.png)

### Not starting from nothing

Eleven built-in **stamps** (horns, cat ears, wings, sword, staff, hat, crown, tail, halo, shield), selections saved as your own stamps, your own creatures in Start from, and Duplicate in the workshop list.

![The plain figure with curved horns and small wings stamped on](/blog/voxel-roguelike-workshop/stamps-horns-wings.png)

### Bodies other than a person

Every figure used to ride one humanoid rig. There are now four bodies: Person, Beast, Flyer, Blob. The Beast reuses the arm bones as front legs and the leg bones as hind legs; saved blocks store bone numbers, so existing numbers keep their meaning and only a tail bone was appended. A Flyer's arms are wings; a Blob is hips and head and hops.

![The three new bodies side by side: a beast with its tail up, a bird with spread wings, a green blob](/blog/voxel-roguelike-workshop/bodies-model-sheet.png)

![Flyer body chosen: the bird dives in its attack; a note says to turn on Flies to keep it in the air](/blog/voxel-roguelike-workshop/flyer-body.png)

### Drawings, and guarding against mistakes

Drawings got a symmetric pen, line, box, outline and a second idle frame. **Game size** shows the creature at the game's zoom between the hero and a skeleton. Whole-figure actions ask first (unless nothing changed), Redo exists, Undo goes back 100 steps, and switching between drawing and figure keeps the other in the file.

![Game size: a small slime between the hero and a skeleton](/blog/voxel-roguelike-workshop/game-size.png)

![Drawing tools with the symmetric switch; the preview slime wears an orange band on its second frame](/blog/voxel-roguelike-workshop/drawing-tools.png)

![The Start over confirmation](/blog/voxel-roguelike-workshop/confirm-dialog.png)

### What lost, what is left

- **Auto shade respecting hand-painted sides**: it would no longer give the same result twice. It overwrites, says so, and Undo brings them back.
- **Adding into hidden layers under a Cut**: changes you cannot see were more confusing than a tool that does nothing there.

Finger use is checked only through dev-flag screenshots and tests; a real phone is next. The new bodies have one attack each, and the 13-block depth makes the beast's tail stand up rather than trail.

## 2026-12-17 — The workshop, resized for a thumb

More tools had meant tighter buttons, and on a phone they were hard to hit. Buttons are bigger now, the long panel is split into three pages, and panels slide instead of jumping. Before, then after (screens are in Korean; the game has both languages):

![Figure screen before: small buttons sink into a dark panel and the chosen Pen is darker still](/blog/voxel-roguelike-workshop/thumb-figure-before.png)

![Figure screen after: larger buttons, the chosen one in yellow, Undo and Redo in the top bar, three pages on the right](/blog/voxel-roguelike-workshop/thumb-figure-after.png)

### One colour was 16 points wide

The canvas is 720 units high and a phone shows it at about 390 points, so a unit is roughly 0.55 pt. Apple suggests 44 pt for a touch target.

| | Before | After |
|---|---|---|
| Button height | 46 (about 25 pt) | 60 (about 33 pt) |
| Figure colour | 30 (about 16 pt) | 48 (about 26 pt) |
| Drawing colour | 42 (about 23 pt) | 50 (about 27 pt) |

![The figure's colour panel at the same scale, old on the left and new on the right](/blog/voxel-roguelike-workshop/thumb-swatches.png)

Stopping short of 44 pt was deliberate: it needs 80 units, which leaves no room for the figure between the panels. The chosen button also used to be *darker* than the rest. It is yellow now, as is a switch that is on.

![Drawing screen, before above and after below](/blog/voxel-roguelike-workshop/thumb-drawing.png)

### Undo stays put

Undo used to scroll away with the tool panel. It now sits in the top bar, dims when there is nothing to take back, and repeats while held. The screen title made room for it.

![Just after painting the headband red: Undo is lit, Redo is still dim](/blog/voxel-roguelike-workshop/thumb-undo-lit.png)

### One long scroll became three pages

Changing the body meant scrolling past colours, views and the preview. The right panel is now **Colour, View, Body**. The cost is that the preview is one tap away; the board already shows the figure large, so that was the thing to give up.

![View page: side, Cut, preview and its motions](/blog/voxel-roguelike-workshop/thumb-page-view.png)

![Body page with Beast chosen: everything fits without scrolling](/blog/voxel-roguelike-workshop/thumb-page-body.png)

Scrolling itself was broken in practice: the panels are nearly all buttons, and a button swallowed any drag that began on it. Now a finger that moves more than 14 units (about 8 pt) cancels the press and scrolls the panel. A tap that slips less is still a tap. At this point that held for touch only; the mouse followed a day later.

### It moves, but never makes you wait

A folding panel slides out in 0.22 s and the figure follows into the free space, where it used to teleport.

![Four moments of the left panel folding, top to bottom: the figure follows as the panel leaves](/blog/voxel-roguelike-workshop/thumb-panel-slide.png)

Presses give, switches slide, pages fade in, all within 0.06–0.28 s. One rule holds throughout: the action is done the moment you press, and the animation catches up. Press again mid-fold and the panel turns back from where it is.

### Writing the test showed that tiles never saved

Creatures and tiles share one editor screen. A new test opened and saved both, and the tile failed: no file, no message.

![Tile Maker after pressing Save: nothing above, before the fix; a "saved" line at the bottom right below, after it](/blog/voxel-roguelike-workshop/thumb-tile-save.png)

The save function read `figure`, a field only creatures have. The thing being edited is one untyped variable, so GDScript cannot catch that when compiling. At run time the function stops at that line, the app carries on, and Godot still exits with 0. The code now asks which kind it has first, and our test routine opens and saves a shared screen once per kind, counting any `SCRIPT ERROR` in the output as a failure.

### The Map Maker grew too

Button styles live in one place, so the Map Maker and the workshop's front page changed with it. The bigger buttons pushed the Map Maker's top bar off a tablet-width screen in English, so its title went as well.

![Map Maker, before above and after below](/blog/voxel-roguelike-workshop/thumb-map-maker.png)

Scrolling, taps, folding and holding were checked with simulated touch. Whether 33 pt is enough is still open until a real thumb tries it.

## 2026-12-18 — No more grabbing the scroll bar, and buttons got pictures

Take hold of any list or panel in the workshop and it follows. Buttons that were words alone now have a line icon in front. Yesterday's section said a drag on a button scrolls its panel; with a mouse it still did not.

### One complaint, two faults

The same drag on the creature list, before and after. Before, the list stayed put and the entry under the pointer was chosen.

![The same drag on the workshop's first screen. Above, before: the list has not moved and an entry is selected. Below, after: the list has scrolled and nothing is selected](/blog/voxel-roguelike-workshop/drag-hub.png)

- **With a mouse, nothing could be dragged.** Godot's `ScrollContainer` can be scrolled by its content, but only where there is a touch screen. Yesterday's check used simulated touch, so it passed.
- **Lists could not be dragged even by a finger.** Maps, creatures, tiles and stamps sit in an `ItemList`, which has a scroll bar and the wheel and nothing else.

One small component now does the dragging for both, also when the drag starts on a button.

![The figure's tool panel dragged by a button, before on the left and after on the right, where the move buttons have come into view](/blog/voxel-roguelike-workshop/drag-tools.png)

![The Map Maker's ground list, before and after the same drag](/blog/voxel-roguelike-workshop/drag-palette.png)

The pattern's row of cards swipes sideways. Holding a card still lifts it to change the order, and the two do not mix.

![The pattern row before and after a swipe: cards 5 to 12 are in view and the order is unchanged](/blog/voxel-roguelike-workshop/drag-strip.png)

Let go and it glides on a little. The button where the drag began is not pressed.

### Lists choose on release

An `ItemList` chooses on press, so every drag would have chosen something. It now chooses when the finger lifts, and only if it did not drag.

Godot can also present the mouse as touch, which fixes `ScrollContainer` with one setting. It lost because the drawing and figure boards would receive every mouse stroke twice, and lists would still not move.

One slip on the way: distance was first measured from the point where the drag was recognised. In a quick flick, the first movement is nearly the whole flick, so the panel stayed where it was. Now only the 14-unit allowance is taken off.

### Icons stand before the words, not in place of them

![Map Maker tools before and after: arrows for Raise and Lower, a tree for Scenery, a ghost for Creatures, a door for Exit](/blog/voxel-roguelike-workshop/icons-map-tools.png)

![The Map Maker's top bar before and after; Undo and Redo dim together with their icons](/blog/voxel-roguelike-workshop/icons-map-top.png)

![The workshop's first screen before and after: plus, pencil, play, and a red bin for Delete](/blog/voxel-roguelike-workshop/icons-hub.png)

![The drawing screen before and after](/blog/voxel-roguelike-workshop/icons-drawing.png)

![The figure screen before and after: a plus box for Add, a minus box for Carve, a half-filled circle for Shade](/blog/voxel-roguelike-workshop/icons-figure.png)

![The Body page before and after: a paw for Beast, wings for Flyer, a mound for Blob](/blog/voxel-roguelike-workshop/icons-body.png)

Step cards already play what they do, so on the Moves page only the tabs and the turn buttons got icons.

![The Moves page before and after: icons on the tabs, Pause and Next turn; the step cards are unchanged](/blog/voxel-roguelike-workshop/icons-moves.png)

![The save dialog before and after: pencil, disk and bin](/blog/voxel-roguelike-workshop/icons-dialog.png)

The icons are short pieces of SVG in the code, drawn once in white and tinted with the button's text colour, so chosen, dim and red buttons need no second picture. They are looked up by the button's label: Save looks the same on every screen. `+` `-` `<` `>` are signs already and got none.

A test fails when a worded button has no icon. It paid off at once, catching the Pause and Next turn buttons that arrived from other work in the meantime.

### What it cost

Wider buttons take room. The drawing tools went from two rows to three, the preview's motions from one to two, and the figure's colour page now runs slightly past the screen. With dragging in place that seemed acceptable. The drags were checked by automated tests and simulated input; a real phone is still to come.

## History

- 2026-11-27: the workshop (map, creature and tile makers).
- 2026-12-09: fifteen figure-editing tools: aim, pull, cut, select, auto parts, colour, shade, stamps, new bodies.
- 2026-12-17: bigger buttons, three pages on the right panel, sliding panels, and tiles that save.
- 2026-12-18: lists and panels scroll by dragging, and buttons have icons.
