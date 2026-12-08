---
title: "60 monsters, their patterns, and how to beat them"
date: 2026-12-09T02:37:52+09:00
app: "voxel-roguelike"
tags: ["devlog", "godot", "design"]
summary: "Every monster in our turn-based voxel roguelike: what it does each turn, where it hits, and the one step that beats it."
---

Our turn-based roguelike has 60 monsters across the run mode and two campaigns. This is a field guide: each one's turn order, its attack shape, a screenshot taken in the game, and how to beat it.

## Read this first: there is no wait button

One input is one turn. You move or swing, then every monster runs the next step of its list and loops. You cannot stand still, so almost every answer is "which tile do I step to".

Three signals tell you what is coming:

- **Red hatched tiles** are where a monster hits next turn. A turning attack locks its direction when it is announced, so one sidestep makes it miss.
- **Pink tiles** are pulls and pushes (a frog's tongue, a gust) that do no damage themselves.
- **A yellow exclamation mark** means a resting monster acts next turn. Charges, arrows and plain bites draw no red tiles, so the mark is the only warning.

That is why the red tiles alone are not enough. Nearly every monster has a `wait` in its list, and the rest turn is your turn to hit. In the grids, `E` is the monster and `X` a tile it hits, with up pointing at you.

## Run mode: grassland to lava cave

Stronger monsters mix in as you clear rooms; the number is the first room a monster can appear in.

### Slime (room 1)

**HP 1 · dmg 1** · `wait → chase`

![Slime (room 1): the red marks show where it hits next](/blog/voxel-roguelike-bestiary/slime.png)

Steps in every other turn, and a step into you is the bite. Hit it on a turn with no exclamation mark.

### Bat (room 1)

**HP 1 · flies** · `random → wait → chase → wait`

![Bat (room 1): the red marks show where it hits next](/blog/voxel-roguelike-bestiary/bat.png)

Only one turn in four actually chases you. Strike right after it flutters off.

### Boar (room 2)

**HP 2** · `wait → charge`

![Boar (room 2): the red marks show where it hits next](/blog/voxel-roguelike-bestiary/boar.png)

Charges up to 3 tiles along a row or column within 5. Don't share its line when the mark shows; diagonals are safe.

### Athena (room 2)

**HP 2** · `wait → strike → chase`

![Athena (room 2): the red marks show where it hits next](/blog/voxel-roguelike-bestiary/athena.png)

```
. X .
. X .
. X .
. E .
```

A 3-tile spear thrust locked toward you when it is announced. One sidestep clears it.

### Ghost (room 3)

**HP 1 · flies** · `shy`

![Ghost (room 3): the red marks show where it hits next](/blog/voxel-roguelike-bestiary/ghost.png)

Backs off while you face it, closes in when you turn away. Walk it into a corner.

### Snake (room 3)

**HP 3** · `slither`

![Snake (room 3): the red marks show where it hits next](/blog/voxel-roguelike-bestiary/snake.png)

Bites beside its head. Every hit on the body cuts a segment off the tail; stay off the line its head points along.

### Archer (room 4)

**HP 1** · `wait → shoot`

![Archer (room 4): the red marks show where it hits next](/blog/voxel-roguelike-bestiary/archer.png)

Shoots along a clear row or column within 5, with no red mark. Leave its line on the exclamation turn; trees block arrows, bushes don't.

### Skeleton (room 4)

**HP 2** · `chase → chase → wait`

![Skeleton (room 4): the red marks show where it hits next](/blog/voxel-roguelike-bestiary/skeleton.png)

Too fast to outrun. Stay adjacent and hit on its rest turn.

### Big Slime (room 6)

**HP 2** · `wait → chase`

![Big Slime (room 6): the red marks show where it hits next](/blog/voxel-roguelike-bestiary/big-slime.png)

Splits into two slimes. Fight it with your back to a wall so there is less room for them to land.

### Puffer (room 6)

**HP 2 · dmg 2** · `wait → fuse`

![Puffer (room 6): the red marks show where it hits next](/blog/voxel-roguelike-bestiary/puffer.png)

Swells next to you and blows up its 3x3 the next turn, chaining into other puffers. Step one tile away, ideally next to a crowd.

### Bastet (room 7)

**HP 2** · `wait → hop → strike`

![Bastet (room 7): the red marks show where it hits next](/blog/voxel-roguelike-bestiary/bastet.png)

Pounces onto a diagonal or two-straight tile, then claws the three in front. Slip to her flank.

### Frog (room 7)

**HP 2** · `wait → tongue → chase`

![Frog (room 7): the red marks show where it hits next](/blog/voxel-roguelike-bestiary/frog.png)

The pink tongue pulls you from 2–4 tiles to its face, and then it bites. Leave the pink line.

### Shadow (room 8)

**HP 2** · `mirror`

![Shadow (room 8): the red marks show where it hits next](/blog/voxel-roguelike-bestiary/shadow.png)

Copies your steps mirrored left-right and stands still when you attack. Close an odd gap, then swing.

### Mole (room 9)

**HP 2** · `burrow → surface → chase → wait`

![Mole (room 9): the red marks show where it hits next](/blog/voxel-roguelike-bestiary/mole.png)

Marks your tile, then bursts out of it. Leave the mark, back off once, hit on the rest.

### Knight (room 11)

**HP 2** · `wait → knight`

![Knight (room 11): the red marks show where it hits next](/blog/voxel-roguelike-bestiary/knight.png)

Jumps in an L like the chess piece. The eight tiles around it are safe; fight at point blank.

### Inari (room 11)

**HP 2** · `wait → blink → chase`

![Inari (room 11): the red marks show where it hits next](/blog/voxel-roguelike-bestiary/inari.png)

Teleports behind you, harmlessly, then bites. Turn and swing or step aside the moment it lands.

### Golem (room 12)

**HP 4 · dmg 2** · `wait → wait → leap`

![Golem (room 12): the red marks show where it hits next](/blog/voxel-roguelike-bestiary/golem.png)

Two turns of standing still. Hit twice, back off when the mark shows, repeat.

### Watcher (room 13)

**HP 3** · `wait → sweep`

![Watcher (room 13): the red marks show where it hits next](/blog/voxel-roguelike-bestiary/eye.png)

A 5-tile beam down the line it faces, then turns 90°. The line it just fired is safe for three sweeps.

### Octopus (room 14)

**HP 4** · `wait → arms+ → wait → arms×`

![Octopus (room 14): the red marks show where it hits next](/blog/voxel-roguelike-bestiary/octopus.png)

Arms reach 3 straight, then 3 diagonal. Stand diagonal for the cross, straight for the X.

### Saraswati (room 16)

**HP 2** · `wait → ring 1 → ring 2 → chase`

![Saraswati (room 16): the red marks show where it hits next](/blog/voxel-roguelike-bestiary/saraswati.png)

Hits the ring around her, then the ring two out. Be two away for the first, adjacent for the second.

## Run mode bosses

Every fifth room is a boss room.

### Zeus

**HP 3** · `smite → flee → wait`

![Zeus: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/zeus.png)

Lightning lands next turn on your tile and the one on each side, laid across his line. Step toward or away from him, not sideways.

### King Slime

**HP 3** · `wait → wait → leap`

![King Slime: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/king-slime.png)

Splits into two big slimes, then four slimes: seven bodies in all. Finish one big slime before cutting the next.

### Anubis

**HP 3** · `summon → wait → chase → wait`

![Anubis: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/anubis.png)

Raises skeletons, two at a time and three in total. They drop no gems; go for Anubis.

### Fujin

**HP 3 · flies** · `wait → gust → chase`

![Fujin: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/fujin.png)

Blows you two tiles back. Harmless on open ground, a heart against a wall, a fall at a ledge. Keep your back clear.

### Kali

**HP 4** · `wait → leap → strike → wait`

![Kali: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/kali.png)

```
. . X . .
. X X X .
X X E X X
. X X X .
. . X . .
```

Leaps in, then a flower of red: 3x3 plus two out each way. Slip into a gap two diagonal away.

## Pantheon

The myth campaign. The same room is the same fight every time.

### Hermes

**HP 1 · flies** · `wait → leap → flee`

![Hermes: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/hermes.png)

Lands next to you for one turn. That is the turn to hit.

### Artemis

**HP 2** · `wait → shoot → hop`

![Artemis: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/artemis.png)

An archer who sidesteps diagonally after each shot. Close in right after the hop.

### Medusa

**HP 2** · `wait → sweep`

![Medusa: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/medusa.png)

A 3-tile Watcher. Approach from the side her gaze just left.

### Poseidon

**HP 3** · `wait → gust → strike → chase`

![Poseidon: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/poseidon.png)

The gust drops you exactly in trident range. After being pushed, move two tiles off the line or tuck in diagonally.

### Sekhmet

**HP 2** · `wait → charge → strike`

![Sekhmet: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/sekhmet.png)

Charge, then a three-wide claw. Step to her side, not forward.

### Horus

**HP 2 · flies** · `wait → charge → flee`

![Horus: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/horus.png)

Dives in, then flees. Hit him between the two.

### Isis

**HP 2** · `wait → strike → wait → blink`

![Isis: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/isis.png)

Her wing sweep leaves only the tile straight in front of her empty. Stand there.

### Tsukuyomi

**HP 2** · `wait → strike → hop`

![Tsukuyomi: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/tsukuyomi.png)

A crescent two tiles out that cannot reach her neighbours. Hug her.

### Raijin

**HP 2 · flies** · `smite → wait → random`

![Raijin: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/raijin.png)

Zeus's lightning, dodged the same way. He stands still on the rest turn.

### Amaterasu

**HP 3** · `wait → cross → wait → X → chase`

![Amaterasu: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/amaterasu.png)

A long cross, then a long X. Diagonal for the cross, straight for the X; one step covers both.

### Susanoo

**HP 3** · `wait → charge → strike → wait`

![Susanoo: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/susanoo.png)

After the charge, a 2-tile cross. Go diagonal, hit on the rest.

### Agni

**HP 2** · `wait → diagonal → cross → chase`

![Agni: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/agni.png)

Only the ring right around him. Plenty of gaps to hit in.

### Ganesha

**HP 3** · `wait → chase → strike`

![Ganesha: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/ganesha.png)

A hammer shape in front. His diagonals are safe.

### Durga

**HP 4** · `wait → arms× → wait → arms+`

![Durga: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/durga.png)

The Octopus dance with reach 2.

## Murim

The martial-arts campaign, drawn in ink. Each sect ends with a boss.

### Bandit

**HP 1** · `wait → chase`

![Bandit: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/bandit.png)

The Murim slime. Watch the ledges above you; they like to drop down.

### Shaolin Monk

**HP 2** · `wait → strike → chase`

![Shaolin Monk: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/monk.png)

A three-wide staff sweep. Step beside him.

### Beggar Sect Drifter

**HP 2** · `random → wait → strike`

![Beggar Sect Drifter: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/beggar.png)

A 2-tile straight poke. Sidestep.

### Bronze Man

**HP 3** · `wait → chase → stomp → wait`

![Bronze Man: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/bronze.png)

Stomps the four tiles around him; diagonals are safe.

### Arhat

**HP 5** · `wait → charge → 3x3 → wait`

![Arhat: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/arhat.png)

After the charge, back off two tiles, then come back in on the rest.

### Wudang Swordsman

**HP 2** · `wait → strike → hop`

![Wudang Swordsman: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/taoist.png)

A T-shaped thrust with empty flanks. Stand beside him.

### Taiji Twin

**HP 2** · `mirror → strike → wait`

![Taiji Twin: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/taiji.png)

Shadow's mirror step plus a slanted four-tile strike. They come in pairs; read both.

### Crane Disciple

**HP 2** · `wait → knight → flee`

![Crane Disciple: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/crane.png)

The Knight, then a retreat. Stay adjacent and follow.

### Ink Ghost

**HP 2** · `burrow → surface → 3x3 → wait`

![Ink Ghost: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/ink-ghost.png)

Mole's mark, then a 3x3 of ink. Get two tiles out.

### Taiji Sage

**HP 4** · `wait → gust → ring → blink`

![Taiji Sage: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/sage.png)

The gust drops you on his 5x5 ring. Step in one or out three.

### Plum Blossom Sword

**HP 2** · `wait → leap → X`

![Plum Blossom Sword: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/plum-sword.png)

The X leaves straight lines open. Stand beside her.

### Tang Dartmaster

**HP 1** · `wait → shoot`

![Tang Dartmaster: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/tang.png)

An archer at range 4, usually on a cliff.

### Rope Dart

**HP 2** · `wait → pull → strike`

![Rope Dart: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/rope-dart.png)

Pulls you in, then cuts three in front. Avoid the pink line, or step aside the moment you land.

### Zither Player

**HP 2** · `wait → arms+ → flee`

![Zither Player: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/zither.png)

Only the Octopus cross. Approach on a diagonal.

### Sword Saint

**HP 4** · `smite → wait → charge → wait`

![Sword Saint: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/sword-saint.png)

Zeus's strike and the Boar's charge, with two rests to hit in.

### Shadow Assassin

**HP 2** · `wait → blink → strike`

![Shadow Assassin: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/assassin.png)

Appears behind you and cuts three toward you. Step to his side.

### Cultist

**HP 1** · `chase → wait`

![Cultist: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/cultist.png)

The Heavenly Demon's summons. Hit on the rest.

### Thunder Hall Bomber

**HP 1** · `wait → fuse → flee`

![Thunder Hall Bomber: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/bomber.png)

The Puffer's 3x3. Step one away when it lights.

### Jiangshi

**HP 2** · `hop → wait`

![Jiangshi: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/jiangshi.png)

Hops two tiles straight. Avoid the four landing tiles.

### Corpse Herder

**HP 2** · `summon → wait → flee → wait`

![Corpse Herder: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/corpse-herder.png)

Raises up to three jiangshi and runs. Chase the herder.

### Heavenly Demon

**HP 6** · `summon → wait → smite → strike → wait`

![Heavenly Demon: the red marks show where it hits next](/blog/voxel-roguelike-bestiary/heavenly-demon.png)

The lightning and Kali's flower land on the same turn: two red patches. Find the flower gap the lightning missed.

## What the list shows

Laid out side by side, 60 monsters turn out to be about fifteen moves in different orders: the mirror step, the L-jump, the three-tile lightning, the 3x3 blast. Meeting a new one, ask which old one it moves like and you are halfway there.

Next to fix is the warning gap: we paint red tiles for strikes but only an exclamation mark for charges and arrows, which new players miss. We plan to try a faint line for those too.
