---
title: "Standing a sideways page upright from its print alone — a scanner's auto-rotation in twelve pictures"
date: 2026-12-28T23:38:34+09:00
app: "superscanner"
tags: ["devlog", "image-processing"]
summary: "A score photographed with the phone on its side came out lying on its side. New photos now stand themselves upright once, read off what is printed on the page: squares of the page vote on which way the lines run, then the clef end of each staff (or the ragged end of each line of text) says which way is up. Measured over 512 turned photos, with the four plausible methods that lost."
---

Photograph a score with the phone on its side and the scan came out lying down. You pressed rotate, page after page. Now a new photo stands itself upright the first time it reaches the result screen. There is no button and no setting.

[![A sideways photo of a score, the old result still lying on its side, and the new result standing upright](/blog/superscanner-auto-turn/01-before-after.jpg)](/blog/superscanner-auto-turn/01-before-after.jpg)

The orientation stored in the photo file (EXIF) was already honoured. What was left is a photo that is upright with a page in it that is not. Four corners say where the page is, not which edge is its top. Only the print says that.

A side effect: a score lying on its side was never recognised as a score, so its bent staves were never straightened. Stood upright first, they are.

## Two questions, not one

The answer is "how many quarter turns clockwise", 0 to 3. We split it:

1. Do the lines run across the page or down it?
2. If across: right way up, or upside down?

The first is easy and almost never wrong. The second is hard, and the rule that picks the answer treats them differently.

## Squares of the page vote on which way the lines run

The page is drawn 1400 pixels long and reduced to its ink, then cut into squares a tenth of that. In each square: once small gaps are closed, does the ink run further along the rows or down the columns? More than 1.25 times either way is one vote. Print joins up along its lines first. A staff line is one run, and a letter stands closer to its neighbour than to the line below.

[![The sideways page has 57 orange (down) squares; the upright page has 52 blue (across) squares](/blog/superscanner-auto-turn/02-squares.jpg)](/blog/superscanner-auto-turn/02-squares.jpg)

Sideways page: 57 down, 2 across. Upright page: 52 across, 0 down. One side needs twice the other, or the answer is "cannot tell" and the photo is left alone.

Why squares: measured over the whole page, a few long lines (the grain of the desk, the edge of the book block) won outright and eight photos got the wrong axis. Counted by squares, a long line only takes the squares it crosses.

[![The whole photo treated as the page: the book's edge takes 9 orange squares, the music keeps 51 blue ones](/blog/superscanner-auto-turn/03-desk.jpg)](/blog/superscanner-auto-turn/03-desk.jpg)

Why "run length after closing gaps": the textbook measure (how much the ink count jumps from row to row) failed on large type. With three or four lines in a square, the upright strokes of the letters make the column counts jump just as hard.

[![One square of large type: row jumps sum to 4770, column jumps to 8221. Run lengths: 202 across, 143 down](/blog/superscanner-auto-turn/04-hangul-grid.jpg)](/blog/superscanner-auto-turn/04-hangul-grid.jpg)

In this square the jumps sum to 4770 for rows and 8221 for columns, pointing the wrong way. The run lengths are 202 across to 143 down.

We got the reason wrong at first. The failure showed up on Korean pages, so the note said "Hangul letters stack like a grid". Drawing this picture showed Helvetica failing the same way. It was the size of the type, not the script. An unmeasured explanation written down as fact, caught by one picture.

## For a score: which end of each staff has the clef

If the lines ran down, the ink is turned once. Now they run across and the question is up or down.

Every staff begins with a clef. So at both ends of every staff we take a strip from 0.5 to 4 staff spaces in, and measure how much of it is ink that is not staff line.

[![Green strips at the left ends and red strips at the right ends of every staff, with their ink shares. Left mean 0.097, right mean 0.048, vote +0.34](/blog/superscanner-auto-turn/05-staff-ends.jpg)](/blog/superscanner-auto-turn/05-staff-ends.jpg)

Left 0.097, right 0.048. The difference over the sum is the vote: +0.34 here, positive meaning the left end is the beginning.

[![The left end of one staff, 22 percent ink from the clef; its right end, 5 percent](/blog/superscanner-auto-turn/06-clef-zoom.jpg)](/blog/superscanner-auto-turn/06-clef-zoom.jpg)

[![The same page fed in upside down gives -0.34](/blog/superscanner-auto-turn/07-upside-down.jpg)](/blog/superscanner-auto-turn/07-upside-down.jpg)

Everything depends on finding the true ends. The first version only took level runs of ink for staff lines. Near the fold of an open book the staves climb more than 10%, the lines were lost there, and the "end" landed after the key signature. The vote sank to +0.06.

[![Left: level lines only, the strip sits after the key signature. Right: leaning lines found too, the strip sits on the clef](/blog/superscanner-auto-turn/08-leaning-staves.jpg)](/blog/superscanner-auto-turn/08-leaning-staves.jpg)

Lines are now looked for at nine leans up to ±16%, and an end that has more staff beyond it is not counted. Same page: +0.34.

One flaw is visible in picture 5: a crescendo hairpin taken for a staff. It adds zero to both sides, so the vote does not move. We left it.

## For text: lines begin together and end apart

Text has no clef, but any left-to-right writing has this: lines begin under one another and end wherever their words end. A paragraph's last line stops short. A list has no right edge at all.

[![A page of Korean text with each line's beginning in green and end in red. Beginnings differ by 322 in total, ends by 5968, vote +0.90](/blog/superscanner-auto-turn/09-text-lines.jpg)](/blog/superscanner-auto-turn/09-text-lines.jpg)

Two-column pages broke it once. The short last line of the left column leaves the right column's line standing alone, looking like a deeply indented line. Eleven of twelve two-column pages voted under 0.5. Finding the white strip between the columns first, and never joining a line across it, fixed that.

[![A two-column page with the wall between its columns marked in orange. Vote +0.81](/blog/superscanner-auto-turn/10-columns.jpg)](/blog/superscanner-auto-turn/10-columns.jpg)

We do not use letter shapes. Ascenders outnumbering descenders is the classic cue for Latin text, and Times gave +0.4. Korean gothic gave -0.9, the wrong way round.

## Upside down only when it is clear

A page whose lines run down has to be turned anyway, so even a weak vote decides, and no vote means one turn clockwise. A page whose lines run across is most likely upright already, and flipping an upright page is worse than failing to flip an upside-down one. It is turned over only below -0.15.

[![One page fed in all four ways, answers 0, 3, 2 and 1, and four upright results](/blog/superscanner-auto-turn/11-four-ways.jpg)](/blog/superscanner-auto-turn/11-four-ways.jpg)

This happens once, for a new photo. After that the orientation is yours: the rotate button and saved pages are never second-guessed.

## 489 of 512, and never a wrong turn on an upright page

Every photo was fed in all four ways, once with the corners the page finder gave and once as the whole frame.

[![Results table: score photos 60/60 and 58/60, close-up 2/4, justified and ragged text 96/96, lists 44/48 and 48/48, two columns 41/48 and 42/48](/blog/superscanner-auto-turn/12-measured.jpg)](/blog/superscanner-auto-turn/12-measured.jpg)

- The axis was right all 512 times.
- Of the 23 misses, 15 left an upside-down page as it was and 8 stood a sideways page the wrong way up.
- An upright page was touched 0 times in 128.
- About 90 ms a photo on a Mac. Not yet timed on a phone.

One caveat. The real photos were all sheet music. The text pages were typeset in real fonts, then tilted, bent, blurred and shaded. The fonts are real and the lighting is not, so trust the text numbers that far.

## What it cannot do

- A close-up of a score with no staff ends in frame: it knows the axis only.
- Centred text is left alone. Right-aligned text, right-to-left scripts and vertical writing can come out wrong.
- Large type in narrow columns.

Asking the operating system's text recogniser was an option. It would add a model to the Android app, give the two apps different answers, and do little for a score with hardly any text. This way both apps run the same code and the photo never leaves the device. When it is wrong, it is one press of rotate, as before.
