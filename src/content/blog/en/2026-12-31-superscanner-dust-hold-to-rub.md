---
title: "Drag moves the page, hold until the circle fills to erase — new finger rules for picking dust"
date: 2026-12-31T17:49:42+09:00
app: "superscanner"
tags: ["devlog", "gesture", "uikit", "android"]
summary: "On the screen where you pick dust by hand, a one-finger drag now always moves the page. To erase you press and hold: a circle the size of the eraser appears, fills, and only then erases. The page drags past its edges and a button brings it back. Rings no longer float over the title bar. 11 pictures."
---

The finger rules of SuperScanner's dust-picking screen changed. One finger drags the page; to erase you press and hold. The point is to see what will be erased before it is.

## Erasing when you meant to move

After the [rings](/en/blog/2026-12-31-superscanner-dust-rings/) went in, a tester sent one screenshot and four requests.

![The screen before. Three tools in the bottom row, and rings floating round the title at top left](/blog/superscanner-dust-hold-to-rub/before.png)

- A one-finger drag should move the page. Press-and-drag is the eraser.
- While pressing, show a circle the size of the eraser, and erase only after it has filled.
- Buttons and the card cover a lot of the page. Let the page drag past its edges, with a button to put it back.
- No rings over the title bar. Draw them only where the page shows.

Until now a tool decided what one finger did: Move, Erase or Restore. On a zoomed page you move far more often than you erase, and each move meant switching tools or using two fingers.

## One finger always moves the page

Dragging moves the page whatever the tool, so the Move tool is gone. Two tools remain: Erase and Restore.

![Just opened. Two tools, and the hint says to press and hold](/blog/superscanner-dust-hold-to-rub/two-tools.png)

The page drags past its edges, until an edge reaches the middle of the screen, zoomed or not. A corner hidden under the bar or the card can be pulled into the open.

![The page dragged down and right with one finger. Its top-left corner is near the middle of the screen, and a round button has appeared](/blog/superscanner-dust-hold-to-rub/dragged-past-edge.png)

The middle is the limit because any point of the page can then reach the clear centre, and one point of the page is always on screen. Once the page has left its fitted place, a **Fit to Screen** button appears; tapping it puts the page back and the button goes away.

![After the button. The page is fitted and the button is gone](/blog/superscanner-dust-hold-to-rub/fitted-again.png)

## Only a full circle erases

Hold a finger still for 0.15s and a circle the size of the eraser appears. It fills from the centre over 0.3s.

![A circle round the resting finger, with a small grey disc at its centre](/blog/superscanner-dust-hold-to-rub/circle-filling.png)

![The disc has nearly filled the circle](/blog/superscanner-dust-hold-to-rub/circle-almost.png)

When it is full the outline thickens and the phone taps once. The specks inside go, and from then on the circle follows the finger.

![The full circle, with a thicker outline](/blog/superscanner-dust-hold-to-rub/circle-full.png)

![The full circle has followed the finger to the right](/blog/superscanner-dust-hold-to-rub/circle-follows.png)

Lift before it fills and nothing happens. Move before the circle appears and you are dragging the page.

On iOS this is one more `UILongPressGestureRecognizer`. When it recognizes, the scroll view's pan and pinch fail, so the page stays put under the circle. If the finger moves 10pt first, the pan wins and the long press fails. Letting the two exclude each other is the whole rule. On Android the same order is written out in one gesture loop.

What lost:

- **Keeping tap-to-erase.** A tap erases a 22pt radius without showing it.
- **Drawing the circle the moment a finger lands.** It would flash on every drag.
- **Keeping the Move tool.** It would do nothing.

## Rings floated over the title bar

With the page zoomed and pushed up, the page blurred under the bar but the rings stayed crisp on top of the title.

![Before. Magenta and dark rings sit sharp around the title](/blog/superscanner-dust-hold-to-rub/bar-before.png)

The iOS 26 bar does not blur everything behind it. It blurs scroll view content that passes under it. The rings are drawn on a layer above the scroll view so they keep their size when you zoom, which puts them outside that effect. The fix: gather the rings and the circle in one layer and mask it to the screen minus the top safe area.

![After. Nothing under the blurred bar; the first ring is below it](/blog/superscanner-dust-hold-to-rub/bar-after.png)

Every earlier screenshot was at fitted size, where the page starts below the bar. Anything drawn outside a scroll view now gets one shot zoomed in and dragged up.

## Where it stands

Erasing one speck now takes 0.45s instead of a tap, and the only thing that teaches the hold is one line of hint on a card that folds when you touch the page.

![The card reopened on a zoomed page. The fit button sits just above it](/blog/superscanner-dust-hold-to-rub/zoomed-card-open.png)

iOS was driven with a UI test in the simulator. Android builds and passes its unit tests but has not been driven on screen yet, and the 0.15s and 0.3s still need a real finger.
