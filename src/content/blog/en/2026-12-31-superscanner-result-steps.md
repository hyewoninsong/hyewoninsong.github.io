---
title: "\"I can't tell what each button does\" — tools in pipeline order, and a page you can watch being flattened"
date: 2026-12-31T13:10:36+09:00
app: "superscanner"
tags: ["devlog", "design", "swiftui", "android"]
summary: "We re-laid the scanner's result screen so its seven tools stand in the order the corrections run. The chosen value sits under each tool, a step that is off becomes a hollow ring, and changing an early step asks first when a later step would lose something. Then we made the app show its work: the lines it found, coloured by how bent they are, and the page moving flat. Nine pictures."
---

The tools on the result screen now stand in the order the corrections run: corners, rotate, flatten, colour, dust. Each shows its current value underneath, and when a picture is made the page is shown being flattened, once. It started with one remark: "I can't tell what happens when I press something, or what I can turn off."

![The result screen, with seven tools in one row under the page](/blog/superscanner-result-steps/whole-screen.png)

## The screen was hiding three things

- **Order.** Corrections run corners → rotate → flatten → colour → dust. The tools were laid out colour, flatten, dust, rotate, corners.
- **A hidden pairing.** Turning flatten on also erases show-through and faint stains. Nothing said so.
- **Early steps change later ones.** Switching colour to Original greyed out dust removal without a reason, and specks picked by hand were emptied without asking.

## Tools stand in order, values sit underneath

The first five are joined by a line: read left to right, it is the path the photo takes. Retake and delete are not steps, so they sit apart.

![The tool row three ways: everything on, colour set to Original, everything off](/blog/superscanner-result-steps/steps-row.png)

| Look | Meaning |
|---|---|
| Ring filled with the accent colour | This step does something |
| Hollow ring with a slash | This step is off (flatten Off, colour Original, dust Off) |
| Ring filled with grey | An action that runs when pressed |

In the first version an off step and an action button were the same grey ring, and it read as "is this feature disabled?". We changed the shape, not only the colour, so it survives dark mode and colour-blind eyes. Labels are two lines: the tool's name, then the chosen value.

## Choices open upward, so the tools stay put

![Flatten opened: Auto, Score, Document, Off, with one line of explanation above](/blog/superscanner-result-steps/choices-flatten.png)

![Colour opened: Original, Colour, Grey, B&W](/blog/superscanner-result-steps/choices-color.png)

We first opened the choices below the tool row. Every tap pushed the row up and the button left your finger. Opening upward fixed that, except for 13pt when a label wrapped to two lines; reserving two lines under every tool stopped it. Across five states the tool buttons have identical frames.

## Ask first when a later step would lose something

![The alert shown when switching colour to Original: "Later steps change too"](/blog/superscanner-result-steps/asked.png)

It asks only when the dust step loses something: hand-picked specks, or erasing that stops. Going the other way does not ask. A greyed-out dust tool can now be opened, and says why.

![Dust opened: "Dust is not removed when colour is Original."](/blog/superscanner-result-steps/dust-why.png)

## Flattening shows the lines it found

1. Over the unflattened page, the lines the flattening followed appear (staff lines for a score). Their colour is how bent they are: green, amber, red.
2. The page moves flat with the lines on it, 1.5 seconds, easing in and out. The lines turn green as it goes.
3. The flat page fades into the finished picture: shadows leave, paper whitens.
4. Erased specks flash magenta and fade. (Later the same day this became [a ring that closes on each speck](/en/blog/2026-12-31-superscanner-dust-rings/).)

![A score at three moments: bent staves in yellow, half way, all green](/blog/superscanner-result-steps/unfold-score.png)

![A curved book page: before, staves coloured by bend, after](/blog/superscanner-result-steps/unfold-book.png)

![Magenta dots where specks were erased](/blog/superscanner-result-steps/dust-gone.png)

It plays once, for a newly made picture. Changing only the colour just cross-fades.

## The app does not find the lines

All correction lives in one shared C++ core. If the app looked for lines itself, it would show different lines from the ones that actually flattened the page. So the core now also returns the page before flattening, a 33 × 33 map from each result point to that page, and the lines it followed. The app draws the unflattened page moved by t times the map: `distortionEffect` with a Metal shader on iOS, `Canvas.drawBitmapMesh` on Android. Having the core render intermediate frames lost: each costs most of a second, and the gaps between them show.

## What went wrong on the way

- Points looking past the page edge were clamped and smeared into stripes. They are now left clear so the finished picture shows through.
- Re-flattening cut hard from the old result to the raw page. The raw page now fades in from it.
- For a while the automated capture was "flattening" a photo of leaves, because it picked the wrong photo from the library.

## Where it stands

What the colour step finds went in the same afternoon; see [the next post](/en/blog/2026-12-31-superscanner-steps-found/). Smoothness still needs a real device: our captures ran at 6 to 10 frames a second, too slow to judge.
