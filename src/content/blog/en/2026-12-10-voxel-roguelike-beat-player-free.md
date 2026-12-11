---
title: "Only the enemies keep the beat now — freeing the hero made the rhythm mode fun"
date: 2026-12-10T15:23:47+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "In the real-time beat mode the hero had to press on the beat too, which left no time to react to the enemies. After four rule changes in one day, only the enemies move on the beat; the hero moves whenever their last move has finished. The beat meter is gone too."
---

Pantheon Beat plays the myth campaign in real time. The enemies now move once per beat, and the hero moves the moment you press — on the beat or off it. You can watch an enemy move and slip in on the off-beat, or hit it several times before the next beat.

## Tying the hero to the beat left no time to react

The first version asked the hero to keep the beat too. One beat runs the whole game (100 a minute), shown by a gold ring closing on a disc at the bottom of the screen; on each beat the hero and the enemies moved once.

![A gold ring closes on a disc at the bottom centre of the screen](/blog/voxel-roguelike-beat-player-free/meter-ring.png)

The hero's input rule changed three times in a day:

1. **Press early, played on the next beat.** No timing to hit, only a deadline.
2. **The beat played 0.1 s late,** so a slightly late press still counted. Still a queue.
3. **A window of 0.15 s either side of the beat.** Inside it a press played at once; outside it was a miss (a red X). The window ended up fixed in seconds, since it is a human's reaction time, not a share of the tempo.

The third felt most like a rhythm game and was the most frustrating. With one hero move and one enemy move bound to each beat, you could never see where an enemy went before moving. The moment the enemy moved was the moment you had to press. A game about reading enemies had become a game about reading a ring.

## Enemies on the beat, the hero limited only by their animation

The engine's turn is now split in two:

| | When | What it settles |
|---|---|---|
| Hero | on press | the step, strike, dash or item itself; the fallen are cleared and the exit opens at once |
| Enemies | on the beat | each enemy's next pattern step, traps, dash and hourglass cooldowns |

The hero has one limit: a move doesn't start until the previous one has played out, about 0.16 s for a hop. Mashing a key moves one cell per 0.16 s. A press made sooner is held until then rather than dropped, so mashing never feels eaten.

The tempo is now the difficulty. At x0.5 (a beat every 1.2 s) you get many moves per enemy turn; at x2.0 (0.3 s), one or two.

From the first play: waiting for the enemy and cutting in on the off-beat is fun, so is landing a flurry between beats — and above all, it no longer feels cramped.

## What lost

- **One hero move per beat, with the window widened to the whole beat.** No misses, but still no second move after seeing the enemy. The only limit was meant to be the animation.
- **Hero at the press, enemies on the beat (what shipped).** The window rule had rejected this because pressing just after one beat and just before the next gave two hero moves per enemy move. Those two moves turned out to be the fun.
- **Counting traps and cooldowns in hero moves.** Then moving faster would fire traps faster. Traps keep the enemies' clock — which means hopping over a spike trap between beats is safe. Accepted.

The bot still looks ahead in whole turns, and Auto plays one move per beat, just before the enemies.

## The beat meter is gone

Once the hero no longer presses to the beat, the ring only said when the enemies would move — which the enemies already show. It pulled your eyes away from them, so it went. The tempo label and `-` / `+` at the top right stay.

![The bottom centre is empty; the hint reads "The gods move on the beat - you move any time"](/blog/voxel-roguelike-beat-player-free/no-meter.png)

## Where it stands

The beat is read from the enemies alone, so a room with one slow, `wait`-heavy enemy shows it less often. Balance was measured the same day with a beat-mode simulation: with a bot moving twice a beat, the old patterns barely took a heart, so the [rewards and the gods' patterns changed](/en/blog/2026-12-10-voxel-roguelike-beat-boons/).

## History

- 2026-12-10 — The hero freed from the beat (enemies only); the beat meter removed
