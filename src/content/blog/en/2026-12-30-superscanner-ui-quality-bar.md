---
title: "Every screen had passed review. Then we walked the whole app with one ruler."
date: 2026-12-30T11:14:00+09:00
app: "superscanner"
tags: ["devlog", "design", "android"]
summary: "We wrote down twelve criteria for a well-made screen, each with a way to measure it, and captured the scanner app on iOS and Android at default and large text. Tool names ran into each other, an unsaved scan vanished on one tap, a denied camera was a dead end, and eight handles had no names. Twelve before/after pictures."
---

Closing an unsaved scan now asks first. Tool names stay inside their own cell, a denied camera offers a way to Settings, and the corner handles have names a screen reader can say. Each fix is small. All of them came from one pass over the whole app with a single ruler, which we had never done.

![The Android app: home, corners, result, dust picker](/blog/superscanner-ui-quality-bar/walk-android.png)

## A ruler first

Twelve lines, each with **how to measure it** rather than how it should feel.

| # | Criterion | How we check |
|---|---|---|
| 1 | The next step is obvious | One filled accent button per screen |
| 2 | It fits a finger | Frames in the accessibility tree are 44pt / 48dp or more |
| 3 | Text is intact | Capture with the longest string and with large text |
| 4 | No state is missing | One capture each for empty, busy, failed, no permission. No dead ends |
| 5 | It answers at once | Capture during long work |
| 6 | Nothing is lost | Press close and back with work unsaved |
| 7 | Same thing, same look | Put both platforms side by side |
| 8 | Light and dark | One more set in dark mode |
| 9 | Usable without seeing | Look for empty or wrong names in the tree |
| 10 | Any screen shape | Rotate and capture |
| 11 | Content leads | How much of the screen the page gets |
| 12 | Motion explains | Record transitions and read the frames |

Then both apps walked the same path: 65 captures on iOS through XCUITest, 37 on Android through `adb`, at default size and again at large text.

## Text: two names read as one

The result screen has seven tools in one row. On iOS the second and third names touched.

![iOS tool card, before and after](/blog/superscanner-ui-quality-bar/captions-ios.png)

Only the cells that open a menu overflowed. SwiftUI's `Menu` lays its label out at the label's own size, so `.frame(maxWidth: .infinity)` inside it becomes the width of the text, not a seventh of the row, and `lineLimit(2)` never has a reason to wrap. The same label inside a `Button` was fine. The fix measures the row and hands each label its width.

At large text, names broke in the middle of a word.

![The same card at an accessibility size, before and after](/blog/superscanner-ui-quality-bar/captions-ios-large.png)

Android broke a word at the default size. Korean wraps by character when a line runs short, so the name is now broken between words ahead of time.

![Android tool card, before and after](/blog/superscanner-ui-quality-bar/captions-android.png)

Seven cells in a row have no room for text to grow, so this row follows the system size only up to a cap (`xxLarge` on iOS, 1.2× on Android). Scrolling the card would push Delete off screen; stacking it would cover the page. iOS adds the large content viewer above the cap.

The dust picker failed the same capture: one button stood its label up one character per line.

![iOS dust card at large text, before and after](/blog/superscanner-ui-quality-bar/dust-ios-large.png)

![Android dust card at 1.5× text, before and after](/blog/superscanner-ui-quality-bar/dust-android-large.png)

## Loss: one tap on ✕ and the scan was gone

A mistake in the audit script found this. It meant to tap an alert's Cancel, hit the result screen's ✕ instead, and a new scan closed without a word.

It now asks **only when something would be lost**: a scan never saved, or changes to a saved page.

![iOS: closing a changed page, and closing a new photo](/blog/superscanner-ui-quality-bar/discard-ios.png)

![The same two questions on Android](/blog/superscanner-ui-quality-bar/discard-android.png)

Always asking is easier to build, but the common path is opening a saved page and closing it. Ask there every time and people stop reading the question. "Changed" means the settings differ from when the page was opened, so rotating and rotating back does not ask.

## States: a denied camera was a dead end

After the camera was refused, the capture screen said only that it could not be used. The system does not ask twice, and nothing said where to turn it back on.

![Android, before and after: a new message and Open Settings](/blog/superscanner-ui-quality-bar/camera-android.png)

![The same screen on iOS](/blog/superscanner-ui-quality-bar/camera-ios.png)

On Android the import progress was also drawn on top of that message. The message now hides while photos are being read.

## Names and sizes

The eight crop handles had no accessibility names. Index could not name them: rotation in this app reorders the corners instead of turning pixels, so on a rotated page corner 0 sits at the bottom left. Names come from where each handle lies around the middle of the four.

![The crop screen: four corners and four edges, named by position](/blog/superscanner-ui-quality-bar/crop-handles.png)

Android's back arrow on the document screen was announced as "Cancel", borrowed from the crop screen. It says "Back" now. The buttons along the top of the iOS capture screen measured 38pt and are 44pt.

![Top of the iOS capture screen, 38pt above and 44pt below](/blog/superscanner-ui-quality-bar/capture-ios.png)

## What is left

Two findings are not fixed: iOS announces success with a blocking alert where Android uses a snackbar, and the destructive button is red only on iOS. Dark mode on iOS and motion were not fully checked. Handles have names but cannot yet be moved with a screen reader.

Everything found here was invisible at the default text size, with permissions granted, on the path that ends in Save. Checking the screen you just changed never captures the other states.
