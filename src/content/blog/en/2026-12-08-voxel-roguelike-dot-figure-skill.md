---
title: "Our block characters were slabs from the side. We rounded them, then wrote down the order one character is made in"
date: 2026-12-08T17:54:07+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "A character built from a few boxes and cut-out pictures was a character from the front and a flat slab from the side. We put the depth of every row into the model, rounded parts as seen from above, and turned the order of work — outline, picture, depth, what it carries — into a skill. What each step considers, and what it is for."
---

Every character in this game is a small 3D model: a few boxes and cut-out pictures, a texel to a pixel. From the front it was a character. Facing left or right it was a slab. Now it is a round little body in every facing, and the order of work that gets there is written down as a skill for the next character. Before on top, after below.

![Nine goddesses facing sideways. Above: heads and bodies are rectangular slabs. Below: crowns and chins step in and the skirts are round](/blog/voxel-roguelike-dot-figure-skill/side-before-after.png)

## Draw only the front and you get a slab

A figure is 13 pixels wide, 15 tall and 5 deep. The author draws the front and sees a character. But the camera looks down at 50 degrees and never turns, and from there depth is drawn as top. A figure facing sideways is a thin side under a wide lid.

There was a rule that rounded the side. It was one table in a shader, written for the human body, so creatures never got it; and the gaps it opened between rows were hidden only by the pixel-art view's vote. With that view off, everyone was a slab.

Three changes:

- **The model carries the depth of every row.** The builder measures how wide the figure is on each row from the front; a narrower row is that much shallower, as if the figure had been turned on a lathe. A round front gives a round side.
- **Every step gets a face.** No gaps in either view, and the lighter treads read as volume.
- **Parts are rounded as seen from above.** A skirt, a straw hat, a base: cutting their front corners still leaves a rectangle on the floor.

![The hero and creatures in the pixel-art view. Above: the slime and the golem are boxes. Below: every mass narrows at top and bottom and has an eye on its side](/blog/voxel-roguelike-dot-figure-skill/creatures-before-after.png)

## The skill is an order, not a checklist

Everything we fixed came from drawing the front picture first. So the skill is a sequence: outline, picture, depth, what it carries.

**0. Write down the camera's facts.** The pitch, the size of a pixel, four facings, two render views. Its purpose: "it looks good from the front" must not be what done means.

**1. The outline in one sentence**, before any colour: "a dome with a sprout", "a bell under a cone hat". If the sentence is "a rectangle with a face", there is no design yet. Say where the one signature feature sits on the outline; if it disappears from behind, the character is anonymous in three facings of four.

**2. Build the outline in one colour and look at the back first.** The back has no face to flatter it. Odd widths, three or four steps off the corners. Boxes with good pictures once lost a blind comparison to rounder figures on silhouette alone.

**3. Then the picture.** Three colours carry the figure. Eyes are two pixels wide and start on a pixel edge. Anything under two pixels is not detail, it is a stray dot. Draw the back, or the head has two faces.

**4. Depth, in four decisions.** The step a front-view author skips.

- Keep it shallow: a body nine deep showed nine rows of top over six rows of face.
- The side outline comes from the front outline. If the side is square, fix the front.
- Round the plan of whatever is wide and flat — but never a part with a face. A column set back is drawn a pixel higher from the front, and an eye leaves its grid.
- Give the side a face: fold the pixels just inside the edge of the front picture onto the side, and there is an eye and a cheek.

One thing had to be chosen per facing. Thinning a head's rows in the mesh itself rounds the side, but from the front the thinned rows are drawn higher and a round crown becomes a square cap. From a fixed camera you cannot have depth without top. So the row depths live in the model as numbers and are applied only when the figure faces sideways.

![A beggar in a straw hat and a chess knight. Above: hat and base are rectangles from above. Below: their corners are cut](/blog/voxel-roguelike-dot-figure-skill/plan-before-after.png)

**5. What it carries.** When a row narrows, the hair knot or snout that sat on it floats. Parts in front of or behind the body now come in with their row. Thin parts — a blade, a cape — keep their thickness and only move. Arms do not count as body width, or the trunk measures as wide as the head and nothing is cut.

## One sheet, read in a fixed order

A script in the skill builds the figure and puts it on one sheet: front, right, back, left, in the smooth view and the pixel-art view, plus a line-up with eight others.

![The hero from four sides, smooth view above, pixel-art view below](/blog/voxel-roguelike-dot-figure-skill/figure-sheet.png)

Read the back first, then the sides in the smooth view (closed? anything floating?), the sides in the pixel view, the front, the line-up. Look at the front first and you stop there. Both views, because that is how this bug lived: the side was only ever reviewed where its holes did not show.

When the change is to a shared body or the builder, the facings that must not change are compared pixel by pixel, not by eye.

## The last look is not the author's

Before and after go side by side to a reviewer who does not know which is which.

| Comparison | Result |
|---|---|
| Row depths in the model, smooth view | won (2.0 → 3.4) |
| Same, pixel-art view | won (3.0 → 3.75) |
| Plan rounding and side faces, smooth view | won (3.5 → 4.0) |
| Same, pixel-art view | lost once narrowly, won once |

In the second round every reviewer said the difference was small at game size. That is a rule in the skill too: when everyone says small, the outline is done, and more steps will not read.

Two things we did not do: a shader table per character (sixty tables beside sixty specs), and slanted sides instead of steps (closed for free, but a leaning edge is not a block).

## Where it stands

Every character and creature is round from the side, and creatures have an eye there. Heads are not rounded from above; a face has to stay on its grid. The next character gets made in this order from the start.
