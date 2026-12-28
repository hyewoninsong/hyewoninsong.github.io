---
title: "Staff lines vanished between shrinking a photo and enlarging it again — so the app stopped shrinking, and measures what each device can hold"
date: 2026-12-28T15:49:44+09:00
app: "superscanner"
tags: ["devlog", "image-processing"]
summary: "Pages dense with staves were flattened and then thrown away. Shrinking the photo and enlarging it again left one-pixel staff lines sitting on the ink threshold, and one staff-space value for the whole page did the rest. Both are fixed, photos are no longer shrunk on reading, and the app measures on first launch how large a photo the device can work on."
---

SuperScanner now reads photos at full size. On first launch it measures how much this device can work on, and stays inside that. We got here by asking why pages dense with staves would not flatten.

## Every number in line tracing is written in staff spaces

To flatten a score the scanner first finds where each staff line runs. A bent line is nearly level inside a narrow strip, so the page is cut into vertical strips and each strip gets a dot wherever something thin, dark and wide crosses it. Dots in neighbouring strips are joined into one curve per line.

[![A piece of a score cut into vertical strips with a dot at each height a line crosses. Green dots are clear lines, blue are faint ones accepted because of their neighbours, grey ones are only used for joining. Slurs and a dotted line get dots too](/blog/superscanner-photo-size-device-limit/strip-peaks.png)](/blog/superscanner-photo-size-device-limit/strip-peaks.png)

The 14px, 6px and 9px in that table are not constants. The unit is the **staff space**: the distance from one staff line to the next, measured on each page as the most common height of "a dark run plus the white gap under it" along about 200 columns. Strip width is one space, a staff line is at most 0.45 of a space thick, and so on.

The rules count pixels, so a small space is a problem: at 5px, 0.45, 0.35 and 0.3 of a space become 2, 1 and 1 pixels and stop telling things apart. Tracing therefore happens on a working picture that is enlarged until one space is 14px.

## More staves lost, even at the same staff size

The working picture started at 2400px on its long side and could grow to 4096px. What decides the outcome is therefore **how many spaces fit along the page**. One page of music is about 170 spaces, which is 14px each. A two-page spread or a full score at 400 spaces gets 6px, and only 10px after enlarging.

Our first guess was wrong. We assumed very large photos were reaching the core; the app was already shrinking every photo to 4096px on reading. And letting the core use more of the photo did not help: as many pages got worse as got better.

## The page was flattened, then the result was thrown away

The pages that got worse had found more lines and straightened them better. But flattening is only kept if 90% of the lines seen before are still seen after, and that check was failing. Two things made lines disappear.

**Thin staff lines sat right on the ink threshold.** The core shrank the photo to 3072px before tracing, then enlarged it to 4096px for dense pages. A line about one pixel thick lands either on one row or half on each of two, depending on where it falls on the pixel grid. Smeared across two rows it is paler, and drops under the darkness threshold of 0.30.

[![Ink pixels in two tiles of a photo made by repeating the same page. In the top tile the staff lines are continuous; in the middle tile, the same picture, they break up](/blog/superscanner-photo-size-device-limit/same-picture-ink-en.png)](/blog/superscanner-photo-size-device-limit/same-picture-ink-en.png)

These are copies of the same picture. Along the staff lines, 89% of pixels passed the threshold in the top tile and 75% in the middle one. Reading the photo as it is gives 98–99% everywhere. Flattening moves each line by a fraction of a pixel and reshuffles which ones survive, so the length of line seen swings by ±20% whether or not the page got straighter. Sliding the photo down by 2px was enough to turn a rejected page into an accepted one.

**One staff space for the whole page, while each staff kept its own.** A line counts as a staff line if three or more others sit at whole spaces above or below it. With a page space of 12px and a staff whose real pitch is 11px, the line four spaces away is at 44px, not 48px: off by 4px, outside the allowed 3px. Middle lines have near neighbours on both sides; the top and bottom lines of a staff do not, and they dropped out. After flattening, staff pitch ranged from 0.90 to 1.08 of the page space.

## Two fixes, one of them too wide at first

The core no longer shrinks and re-enlarges the photo for tracing. And a line that would fail for lack of neighbours is counted once more, using the distance it actually keeps from the line next to it.

Applied to every line, the second fix let slurs and beams in. A slur 10px above a staff takes 10px as its pitch and finds a few matches by chance, then bends the result: the worst line on one page went from 0.64 to 0.98 of a space. So it now applies only to lines that failed the original test, and only when their own pitch is within 12% of the page space. The impostors measured 0.83, 1.18 and 1.21.

[![The same spot on a dense page. Before, the staves still climb to the right; after, they are level](/blog/superscanner-photo-size-device-limit/dense-before-after-en.png)](/blog/superscanner-photo-size-device-limit/dense-before-after-en.png)

| Five pages tiled 3 × 3 (8px space) | Bend left after flattening (spaces) |
|---|---|
| Before | 0.36 · 2.99 · 0.29 · 0.27 · 0.41 |
| After | 0.20 · 0.26 · 0.24 · 0.18 · 0.15 |

Of nine real photos, seven came out identical to the pixel.

## No more shrinking on reading; the device sets the limit

Shrinking to 3072px bought memory and nothing else: a 28MB grey copy instead of 50MB, the same time, no gain in accuracy. So it went, along with the app's own shrink to 4096px. That lets a 48MP photo through, which a small phone cannot hold, so the limit is measured on the device.

| The photo… | What the app does |
|---|---|
| does not fit the device | Does not open it, and says so |
| fits, but leaves no room to trace a score | Skips score flattening only, with a note on the result screen |
| otherwise | Sizes the working picture from the memory left (2400–6144px) |

The measurement happens once, on first launch: half of what the app may use on iOS, a quarter of device memory on Android. Three alternatives lost. Actually running a large picture at launch gets the app killed the moment it goes over. Refusing any photo over a limit blocks scanning on phones that shoot 48MP. Always shrinking large staves to 14px had been turned down before.

One reduction remains in the core. Drawing a 2400px picture from an 8064px photo skips two photo pixels out of three, and thin lines fall in the gaps, so a photo more than 1.7 times denser than the picture is averaged down first. The picture size is chosen first now, and the photo is read again, less reduced, when the picture grows.

## The same photo can flatten differently on different devices

A page with 510 spaces needs a 7100px picture for 14px spaces. A device with memory to spare draws 6144px and traces at 12px; a small one is held to 2600px and traces at 5px. A 48MP photo holding 25 pages' worth of staves did not flatten at 4096px (0.49 and 0.78 of a space left) and did at 6144px (0.28 and 0.22). An ordinary page needs only 2400px, which every device has, so it comes out the same everywhere.

## Where it stands

It is in the core and both apps, and the automated tests pass. Not yet checked: a real photo of a full score or a spread (the dense pages here were tiled), memory on an actual phone with a 48MP photo, and the two new notices on screen.
