---
title: "Lamps in dark rooms — pools of light in three rings, halos only in the smooth view"
date: 2026-12-11T09:52:27+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "Stone lanterns and lava now light the ground in the game's dark stages. Point lights are drawn as three flat rings to match the toon shading, the lantern halo was dropped from the pixel view after it turned into a dark ring, and a Lamp Tour button plays the lit rooms back to back."
---

In the dark stages, stone lanterns and lava now cast a warm light on the ground around them. Until now every room was lit evenly by one sun and a bright ambient light, so a lantern was just paint.

![Mount Meru's lava room in the pixel view: flat bands of light around the lava](/blog/voxel-roguelike-lamps-dark-rooms/meru-lava-pixel.png)

## Only dark stages get lamps

In daylight a point light just bleaches the floor, so each stage's sky now has two values: sun strength and lamp strength. The Ember Cave, Mount Meru, the Demon Cult and two Boss Rush lava arenas drop the sun from 0.72 to 0.42–0.55 and turn their lamps on. Each lantern gets an omni light, and lava gets one per 4×4 cells. Shadows and specular are off.

## Three rings, not a smooth falloff

The terrain and characters use toon shading, two flat tones per light. A smooth falloff on top would look out of place. So the shaders' `light()` handles non-directional lights separately. With the light's attenuation exponent at 0, `ATTENUATION` is just the range window (1 at the lamp, 0 at its range). Cutting it at 0.15 / 0.45 / 0.75 gives three rings.

In the pixel view the edges are hard, so each ring becomes one palette colour. The palette is picked from a frame with the lamps on.

The first weights were too strong: the outer ring carried the most and the floor went orange.

![First tuning: the whole floor is orange](/blog/voxel-roguelike-lamps-dark-rooms/ember-too-strong.png)

Flipping the weights (0.2 / 0.3 / 0.5, outer to inner) and halving the lava lights fixed it.

![Tuned: only the ground around the lava is lit](/blog/voxel-roguelike-lamps-dark-rooms/ember-tuned.png)

## The lantern halo

The halo is an additive, camera-facing quad. It took three fixes to show up:

- **The outline pass painted over it.** The outline is a full-screen quad that reads the screen texture and redraws it, last among transparent objects. Raising the halo's `render_priority` put it after the outline.
- **It sat below the lantern's window.** Dot props are cards facing the camera, so their height shows at full size while world height is foreshortened by the 50° pitch. The flame at 0.62 on the card sits at 0.62 / cos 50° ≈ 0.95 in the world.
- **`light()` can't `return`.** The headless tests still passed, and the compile error only showed in the log.

![Smooth view: a soft glow round the lantern window and rings on the floor](/blog/voxel-roguelike-lamps-dark-rooms/lantern-halo-smooth.png)

In the pixel view it lost. The halo's soft edge snapped to a brown palette entry and drew a dark ring round every lantern, the same way a vignette turned into rings before.

![Pixel view: a brown ring round each lantern](/blog/voxel-roguelike-lamps-dark-rooms/halo-dark-ring-pixel.png)

So the halo is smooth-view only. In the pixel view the rings on the ground carry the light.

![Pixel view with no halo, rings only](/blog/voxel-roguelike-lamps-dark-rooms/lantern-pixel-no-halo.png)

Not done: full-screen glow (the unlit paints never exceed 1.0, so a low enough threshold blooms the sky too) and flicker (it would shake the palette).

## A button that tours the lit rooms

The lit stages were spread over three modes, and only Mount Meru was played to the beat. **Lamp Tour** plays Pantheon Beat's four stages and twenty rooms, all by night. The sky is darker, bushes become stone lanterns, and water becomes lava. Water and lava are both just liquid in the rules, so rooms, foes and hearts are the same, and a test checks that.

![Lamp Tour, Takamagahara by night with lit lanterns](/blog/voxel-roguelike-lamps-dark-rooms/lamp-tour-takamagahara.png)

Still open: Olympus's pale marble keeps it brighter than the other stages at night, and Murim's Demon Cult can't join until Murim gets a beat mode.
