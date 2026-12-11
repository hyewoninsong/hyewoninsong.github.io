---
title: "Attack warnings are one zone that starts under the attacker, not a square per cell"
date: 2026-12-11T14:24:21+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "The red floor warnings were messy, their frames were uneven, and nothing said whose attack they announced. Now one line goes round every cell an enemy will hit and round the enemy's own cell. The uneven frames came from a 1.4-pixel border; a see-through fill failed in two places and became a hatch."
---

The cells you will be hit on next turn are now one shape per enemy. A spear thrust is a single bar that starts under the enemy holding the spear. Before, every cell had its own red frame with a dark middle, and a tester called the result "a game of dodging indicators".

## Three squares became one bar

Before: Athena, on the left, is about to thrust three cells to the right. The hero hides the middle one. Nothing ties the squares to her, and the top of each frame is thicker than its bottom.

![Pixel-art marble floor. A red square with a dark middle on each side of the hero; the top border is thicker than the bottom](/blog/voxel-roguelike-attack-zone/before.png)

The same turn now.

![The same scene. One red line runs from Athena's cell across three cells to the right; the three cells are filled with a light diagonal hatch and the floor shows through](/blog/voxel-roguelike-attack-zone/after.png)

- **One zone per enemy.** One line goes round all the cells it will hit, joined where they touch.
- **The line also takes in the attacker's cell**, with no fill there. A thrust reads as coming out from under the one who thrusts.
- **Hit cells get a light diagonal hatch.** The dark middle read as a pit, and it was the loudest thing on screen.

With two enemies announcing at once: the lower zone is lightning that Zeus, top centre, called onto the hero's cell. A zone that lands far away does not touch its caster, so the caster stands in a ring of the same red.

![Athena's bar starts under her; the lightning zone below is a separate shape, and Zeus at the top stands in a red ring](/blog/voxel-roguelike-attack-zone/two-attackers.png)

## We did not announce less

The game has no "wait" input, so an attack that is not announced is simply a lost heart. The information stayed; the drawing got quieter. A corrected frame per cell would have fixed the thickness but not the scatter. A dotted line from a far caster to its zone would have put more ink on the floor, which was the complaint.

## The frames were uneven because they were 1.4 pixels wide

A frame was 0.09 of a cell. A cell is 16 art pixels across, so that is 1.4 pixels, and 1.1 along the depth axis because the camera looks down at 50 degrees. The pixel-art view cuts a full-size render into blocks and lets each block vote for its colour, so a 1.4-pixel stripe comes out as one row or two depending on where it falls.

The fix: sizes in whole art pixels (margin 1, line 1; a pixel along depth is 1 / sin(50°) longer on the ground) and edges snapped to the grid in screen space. The camera already moves a whole art pixel at a time, so a snapped mark stays snapped.

## A see-through fill failed twice

- **The outline pass paints over it.** It copies the screen before anything transparent is drawn, then redraws the whole frame.
- **The colour is not in the palette.** The room's 48 colours are picked from a frame with no warnings on it; marble tinted red maps back to marble.

So the fill is a hatch in the line's own red, one art pixel in four. It also looked broken at first: the dev flag used for screenshots runs at 13 art pixels per cell, the player's view at 16, and a 16-pixel pattern on a 13-pixel grid is moiré. Check in the player's configuration.

## What is left

The dash landing marks still use the old nested squares. And the real answer to "too many indicators" is on the enemies, not the floor: a pose that announces the attack would let the floor say less.

## 2026-12-09 — Zones now run down steps and cross gaps as a line

The one-piece zone was only one piece on flat ground. Every cell was drawn flat at the top of its column, which broke in two places.

**Steps.** Athena's thrust reaches a cell one level down. Nothing was drawn on the face of the step between, so the frame stopped at the edge and started again lower. Now a zone that steps down towards the camera runs down the face with its line and hatch. Before on the left, now on the right.

![Pixel-art Phalanx Stair. Left: the step face between the upper hatch and the lower notch is empty. Right: the red side lines and hatch run down the face into the notch](/blog/voxel-roguelike-attack-zone/step-face.png)

On the face the pattern is drawn flatter, so it reads as a wall and not as more floor: each row moves one or two pixels sideways (1.5 on average) instead of the floor's one. The pink chevrons of a pull or a gust follow the same rule.

**Gaps.** Medusa's gaze crosses the empty cells between the piers. An empty column has height 0, so that part of the zone lay at the bottom of the gap, a hatched floor floating halfway down the piers. Now a gap is drawn at the height of the floor the attack lands on beyond it, as the line alone: nobody can stand there, so there is nothing to fill. An attack that drops to a lower floor runs down the cliff first, then crosses.

![Top, before: a dark blue hatched slab floats low between the piers. Bottom, now: a red outline crosses between the pier tops at Medusa's height](/blog/voxel-roguelike-attack-zone/gap-line.png)

A projected decal was the first idea, since it follows the ground by itself. But it is a texture, not geometry on the pixel grid, and it cannot write the ink channel the outline pass reads. The ground only changes between turns and the marks are rebuilt every turn, so geometry that follows steps and gaps was enough.

### Four things that got in the way

- **The face mark was hidden.** The terrain mesh rounds cliff tops outwards by up to about 0.14. Moving the mark 0.25 along the camera's view takes it out of the rim without moving it on screen.
- **Lines over the gap came out black.** The outline pass inks a ground pixel whose neighbour is sky. A one-pixel line with sky on both sides is all edge.
- **Turning off depth let the sky cover it.** The sky is drawn after opaque geometry, wherever depth is empty. The gap part is now marked as a prop instead, which the outline pass rings in deep red and leaves red inside. (That ring later made the gap line read three times as thick, so it got an ink id of its own: a mark in the air, with no ring and no depth line.)
- **Chevrons broke at the fold.** The flatter face pattern first had its own 6-pixel period and met neither floor (left). It now keeps the floor's 4-pixel period, starts where the floor above ends, and advances a whole number of periods so it meets the floor below too (right).

![Close-up of pink chevrons on a step face. Left: they do not line up with the floor above or below. Right: the arms run from the upper floor down the face into the lower floor](/blog/voxel-roguelike-attack-zone/fold-chevron.png)

Left for later at the time: a step along x, which this camera sees edge-on. See the next section.

## 2026-12-09 — Sideways steps are joined too

Both fixes above were made for the two rooms in the report. So we checked every terrain mix at once with a dev scene that puts them side by side: steps towards and away from the camera, pillars of heights 1-2-3-2-1 and 1-3-1-3-1, a high cliff, pits, water, lava, a tree in the lane, a pull lane up a step, and an L-shaped step. We shot it in both views.

Most of it held up. A step away from the camera hides the lower part, so the zone reads as passing behind it. Water and lava carry the hatch on their surface. The one that failed was the case left open above: a lane across pillars of different heights. Each cell sat at its own height, and the front line ended on the low floor and started again on top, so the zone looked like a row of boxes. Before on the left, now on the right.

![Smooth view. Left: a separate red box on each pillar, not joined to the floor lane. Right: a vertical line runs down each pillar's front corner to meet the floor lane, so the outline steps like a stair](/blog/voxel-roguelike-attack-zone/side-step.png)

The side face is still invisible, but the higher cell's front face is not. Where the zone ends in front of the higher cell, its line ran down that face on the side of the lower cell, one art pixel in from the corner, with a one-pixel foot that met the lower line, pushed 0.25 along the view like a step face. Where the zone continues forward there is no edge, so nothing is drawn. (Both where this line sits and the missing back joint changed in the next section.)

The smooth view was right at once. The pixel view showed nothing, only the pillar's black outline (left).

![Pixel-view close-up. Left: only the black pillar outline at the front corners. Right: a one-pixel red line joins the floor lane to the frame on top](/blog/voxel-roguelike-attack-zone/joint-ink.png)

Same mechanism as the black gap line. The outline pass inks a ground pixel when its neighbour is much deeper. Pillar corners are rounded, so the pixel next to a line one pixel inside the corner samples the floor far behind, and the line becomes the edge. With the palette off it showed up as deep red. With the palette on, it merged into the black outline. Giving the line the same "mark in the air" ink fixed it (right).

What we keep from this is the check, not just the fix. Two reported rooms do not cover a third terrain. Any change to the zones now gets this sheet in both views, with the pixel palette on and off. One thing still bothers us: on lava, the red hatch nearly disappears into the orange. That is a question about the warning colour and gets its own pass.

## 2026-12-09 — Area attacks keep their shape over the edge; joints moved beside the column

A goddess at the left edge of a room announced an area attack, and the red zone stopped where the floor stopped. The cells past the edge were missing, so the shape of the attack did not read.

### The cells were dropped by the rules, not the renderer

Drawing a zone over empty air already worked. The problem came earlier: drawn strikes, slams, quakes and blasts pick their cells by dropping anything with no floor, since nobody can stand there. The warning reused that list. Now the cell picker has an "include air" flag that only the warning turns on. Hits and hit effects still land on floor only, and floor more than a step up or under a prop was left out at this point, because a player standing there is not hit. (Floor more than a step down was left out too and came back a day later; high floor and prop cells came back on 2026-12-11 as bare outlines. See below.)

![Athena warns a three-cell thrust downward. Two cells are hatched floor; the third floats as a red outline over the notch in the board](/blog/voxel-roguelike-attack-zone/void-lance.png)

### The terrain sheet now has rows computed by the game rules

The sheet's zones were placed by hand, so they could not show this. New rows ask the game for the cells: slam, quake, thrust and blast over steps, a cliff, pits and the map edge. One case failed. A gap is drawn at the height of the farthest floor the attack reaches; a lane has one such floor, an area attack can have two at different heights. The tie went to whichever came first, and the pit's outline landed on the face of the high block. Now a gap with disagreeing farthest floors sits at the attacker's height.

### Joints stand beside the higher column, front and back

Looking at the sheet, the owner spotted two things: the uprights beside a sunken cell were cutting into the neighbouring blocks, and a raised block had nothing down its sides.

![Before. The red uprights beside the sunken cell sit on the rounded corners of the neighbouring blocks, and the tall middle block has no uprights at all](/blog/voxel-roguelike-attack-zone/side-joint-before.png)

![After. The sunken cell's sides rise straight to its neighbours' outlines with square corners, and the tall block's sides now join the lower cells' back lines](/blog/voxel-roguelike-attack-zone/side-joint-after.png)

Block corners are rounded, so a line on the higher block's face near its corner sat on the curve. The upright now stands one art pixel into the lower cell, in the air beside the column; the higher line extends to it and the lower one is trimmed there, so the corner closes square. The back, left empty before on the theory that the higher cell hides it, gets the same joint: nothing was hidden there. On the exact cell edge the column's rim covered the line and won its pixel in the pixel view, so it sits one pixel off. In the pixel view the back joints still lose part of their length to the column's outline beside its top. They were absent before, so nothing got worse; it waits for a change to how the pixel view samples.

## 2026-12-10 — Straight strikes cross low floor in the air; walls stay darker than tops

One screenshot from the stair room showed two problems. An Athena on the upper ledge had a `!` over her and no zone anywhere, and the marble stair's top and front were the same cream, so floor and wall did not separate.

**The zone dropped floor two levels down.** Athena's thrust hits floor within one level of her. An earlier section kept void cells in the zone but dropped floor more than a level away, calling it a false warning. From the ledge, that left only the first cell, or nothing at all. Those cells are now drawn the way void is: an outline with no hatch, floating at the height the thrust carries on at. It says how far the attack reaches and that standing underneath is safe. What gets hit has not changed.

![Before. The zone stops at the sunken cell one level down; the floor two levels down is unmarked, and the cliff face is as light as the top](/blog/voxel-roguelike-attack-zone/stair-before.png)

![After. Hatch down to the sunken cell, then a bare red outline over the low floor to the end of the reach. The cliff face is clearly darker than the top](/blog/voxel-roguelike-attack-zone/stair-after.png)

**Straight, or following the ground.** A drawn attack shape can now be marked as following the ground. Straight is the default, so every enemy that existed then behaves as before (the first enemies to use it arrived on 2026-12-11). A ground-following attack hits floor at any height, and its zone lies on every step on the way down.

![Two stair columns dropping two levels at a time. Left, straight: hatch on the first cell, then an outline at the upper height. Right, following the ground: hatch down every face and floor](/blog/voxel-roguelike-attack-zone/straight-vs-follow.png)

The `!` in that screenshot was most likely announcing a step, not a strike: reproducing it gave a `!` with a chase as the next move, which has no zone. A `!` that means both "moves" and "hits" is a separate fix.

**The wall tone went past 1.** Walls were multiplied by a height slope from 0.76 at the foot to 1.3 three levels up. Marble's side colour is about 84% of its top, so two levels up the wall landed at 94% of the top, and the sun lights both fully. The slope is now 0.6 to 0.9: still lighter towards the top, never reaching it.


## 2026-12-11 — Blocked cells stay in the shape, and three enemies got ground-following skills

The same attack drew a different outline in every room. Cells with a tree, a rock or a high wall were cut out of the zone, on purpose: nothing is hit there. So players had to learn an enemy's pattern from a shape with holes in it.

![Before. The slam ring has lost its rock and wall cells; the quake checkerboard has gaps where the tree and pillars stand](/blog/voxel-roguelike-attack-zone/obstacle-holes-ring.png)

![Before. The spear through a tree is cut into two pieces; the blast in front of a wall has a notch at the rock](/blog/voxel-roguelike-attack-zone/obstacle-holes-lane.png)

**Hatch means "you are hit here"; the line means "the shape reaches here".** No new symbol. A cell the attack covers and does not hit keeps its outline and loses its hatch, the way void and low floor already did.

- A cell with a prop: a bare outline on that floor.
- A cell more than a step up: a bare outline at the attack's own height, hidden by the wall.
- A cell more than a step down, or void: a bare outline in the air. Slams, quakes and blasts now do what spears did.

![After. The slam ring closes around the tree and the rock; where the wall stands the hatch stops at its foot. Quake squares under the tree and rock are bare outlines](/blog/voxel-roguelike-attack-zone/obstacle-whole-ring.png)

![After. The spear's side lines run past the tree unbroken, and continue at the same width either side of the pillar. The rock's cell in the blast is outline only](/blog/voxel-roguelike-attack-zone/obstacle-whole-lane.png)

Beams, shots, tongues and gusts are unchanged. Behind cover you really are safe from those, and where the lane stops is what the player reads.

**The first try put the line on top of the wall.** It followed what zones do on steps. A wall top sits a wall's height up the screen, so a 3x3 blast looked a cell taller, and in the pixel view the red line down a narrow pillar landed on the pillar's black outline and vanished into it. Keeping unreachable cells at the attack's height and letting the terrain cover them fixed both.

![First try. The spear's line climbs onto the pillar top, and the blast outline wraps the wall top behind it, stretching the square](/blog/voxel-roguelike-attack-zone/obstacle-on-wall.png)

**Zone parts on a step face are a darker red.** A zone running down two or three steps read as one long floor, because the hatch on the faces was the floor's red. Upright parts are now drawn at 68% of the colour, one flat tone, and the three darker colours are registered as guide colours so every room's palette keeps them.

![Before. Hatch on the step faces is the same bright red as on the tops](/blog/voxel-roguelike-attack-zone/face-flat-red.png)

![After. Only the parts on the faces are dark red, so tops and faces alternate](/blog/voxel-roguelike-attack-zone/face-shaded.png)

**Three skills now follow the ground.** The rule: what falls or flows follows the ground; what is thrust or swung stays straight.

| Who | Skill | Where |
|---|---|---|
| Artemis | Arrow rain: three cells wide two cells ahead, plus one behind the middle | Pantheon (turn-based), Pantheon Beat |
| Beggar | Rolling jar: skips the cell in front, covers the next two | Murim (turn-based) |
| Kali | Black flame: three tongues, three cells out | Boss Rush |

![Two balconies. Left, straight: the T outline floats at balcony height with no hatch. Right, following the ground: the same T is hatched on the floor below](/blog/voxel-roguelike-attack-zone/rain-straight-vs-follow.png)

![Left: the jar's two cells on the floor under a three-level cliff. Right: flame starting on a two-tier dais, running down each step and fanning out on the floor, dark red on the step faces](/blog/voxel-roguelike-attack-zone/jar-and-flame.png)

![Huntress Balconies. Two Artemises show "!" with a T-shaped zone two cells ahead of each; cells past the board edge are outline only](/blog/voxel-roguelike-attack-zone/arrow-rain-room.png)

Following only differs from straight where the ground changes by two levels inside the shape, so the skills went to enemies that live on such ground, and Kali's Boss Rush arena got a second tier.

![Boss Rush, the Burning Ghat. The dais now has two tiers and Kali stands on top](/blog/voxel-roguelike-attack-zone/ghat-two-tiers.png)

The shapes were sized with the bot. Arrow rain started at six cells and cost a careful bot 0.38 hearts a room where it had cost none; at four cells it cost none over 16 plays. The jar started at the beggar's feet and cost 0.25 in a one-cell-wide corridor; leaving the first cell clear ("step in and it goes overhead") brought it to 0.12. Kali's flame running down her real arena has not been captured on screen yet; the picture above is the same rule on the test sheet.

## 2026-12-11 — Overlapping zones are both drawn whole, and stray pieces reach their owner

A room of three jar-rolling beggars showed the red marks broken in three places: a square under each beggar, detached squares two cells away, and one zone a cell short.

![Before. Three beggars about to roll jars. Each has a bare square underfoot, and two ownerless squares float over the pit](/blog/voxel-roguelike-attack-zone/stair-broken.png)

Two rules did it. The jar skips the cell in front of its thrower, and that cell was not in the zone. And a cell two enemies cover went to whichever was drawn first.

**Each enemy's zone is its whole shape.** Where two overlap, both outlines run on and cross. The hatch sits on the screen's pixel grid, so two hatches on one cell look like one. Merging everything into one outline would be cleaner and would hide whose attack is whose; a cross-hatch for cells hit twice is one more symbol when the crossing outlines already say it.

**A shape can list cells it only passes over.** They are in the zone, line only, never hit. The jar's zone now starts under the beggar: one bare cell, then two hatched.

![Test sheet. Left: two jars, each starting at the thrower with one bare cell and two hatched; the one thrown off a cliff lands its hatch on the floor below. Right: two spears that cross, each keeping its outline end to end](/blog/voxel-roguelike-attack-zone/jar-and-crossing.png)

![After. The same room: each beggar's zone is a three-cell strip from his feet, and the right-hand one is full length where it crosses another](/blog/voxel-roguelike-attack-zone/stair-whole.png)

**Cells that touch only at a corner are joined.** The outline merged cells sharing an edge; diagonal neighbours were closed squares two pixels apart. Now the two margin pixels between their lines are drawn. A crescent and a ring that start two cells out got pass-over cells, so they hang off their owner too.

![Before. The diagonal cross is nine loose squares, the crescent is three pieces, and the ring's owner is an island in the middle](/blog/voxel-roguelike-attack-zone/corners-apart.png)

![After. The diagonal squares link corner to corner back to the owner; the crescent hangs off its owner by one bare cell; the ring is one square hatched on its rim](/blog/voxel-roguelike-attack-zone/corners-joined.png)

Not everything is joined. If something travels along the floor from the attacker, the zone reaches the attacker. What falls from the sky (arrow rain, lightning) and landing cells of a jump stay detached: a line where nothing passes would be a false warning.

**When two zones at different heights cross, the lower line breaks.** Zones over a pit float at their attacker's height, so two beggars a level apart drew the same cell at two screen positions. That is correct, and it read as a drawing error. Now the lower zone's line is left out where the higher one passes over it, one pixel clear each side, like the under strand in a drawing of a knot. No new colour.

![Before. A spear three levels up and one a level up cross over a pit; every line is continuous, so they look like one flat grid](/blog/voxel-roguelike-attack-zone/cross-flat.png)

![After. The lower spear's two lines break either side of the higher one's, which now reads as passing above](/blog/voxel-roguelike-attack-zone/cross-under.png)

The first version compared lines cell by cell and cut nothing. A line d higher appears d / tan(50°) further up the screen, more than a cell for two levels, so the lines that cross on screen belong to different cells. Matching by screen position fixed it.

![After, in the room. The lower beggar's top line stops beside the higher beggar's strip](/blog/voxel-roguelike-attack-zone/stair-under.png)

In that room it is subtler than on the sheet, because the two strips run side by side over one cell and there is only one break.

## History

- 2026-12-08 — one zone per attacker instead of a square per cell
- 2026-12-09 — zones run down steps and cross gaps at the landing height
- 2026-12-09 — sideways steps joined down the higher cell's face; every terrain mix checked on one sheet
- 2026-12-09 — area attacks keep their shape over void; mixed-height gaps at the attacker's height; joints beside the column, front and back
- 2026-12-10 — straight strikes drawn in the air over low floor, ground-following ones down the steps; wall tone kept below the top
- 2026-12-11 — cells with props or high walls stay in the shape as bare outlines; zone parts on step faces in a darker red; three ground-following skills (arrow rain, rolling jar, black flame)
- 2026-12-11 — overlapping zones both drawn whole; pass-over cells and corner joins so a zone reaches its owner; the lower line breaks where zones at different heights cross
