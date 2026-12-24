---
title: "Five reasons our popovers looked like a developer build"
date: 2026-12-25T01:50:00+09:00
app: "superpdf"
tags: ["devlog", "swiftui", "design"]
summary: "Side by side with a polished note app, the gap was not features. It was surface layers, measurements and row anatomy. Sheets and popovers now share one grammar."
---

SuperPDF's More, Page and Settings panels did their job but looked unfinished. Next to the same screens in a well-made note app, the difference was all surface, and it came down to five causes.

## Rows were floating on fog

The biggest one was the background. Sheets and popovers on iOS 26 are translucent glass by default, so the page behind shows through. Our cards were a 12% white fill on top of that, which made them invisible. Only the rows were left.

The polished version has two layers: an opaque dark panel (#1C1C1E) and cards one step lighter (#2C2C2E). On iOS, `systemGroupedBackground` and `secondarySystemGroupedBackground` resolve to exactly those values in a presented view. We set an opaque `presentationBackground` and drew the cards on it.

![Page sheet before and after: scattered rows became two cards](/blog/superpdf-panel-cards/page.png)

## The other four

| Cause | Before | After |
|---|---|---|
| A different grammar per screen | Cards in bar menus, bold titles and 2pt white rules in Settings, bare padding in pen settings | The same cards everywhere |
| Tight measurements | 44pt rows, 14pt corners, 12pt insets | 52pt rows, 24pt corners, 16pt insets |
| Misaligned rows | Icons of different widths and weights; switch rows started elsewhere | A 28pt icon column, line icons, dividers from the text edge |
| Stock controls showing | A pitch-black text field in dark mode, blue text on a blue tint | A filled field matching the card, white text on the selected cell |

The measurements live in one place. When each popover carries its own padding, icon columns and dividers drift by a few points, and that drift is what reads as unpolished.

![Settings sheet before and after](/blog/superpdf-panel-cards/settings.png)

Android got the same grammar: cards and check rows in place of accent section titles and radio buttons.

![Android settings before and after](/blog/superpdf-panel-cards/android-settings.png)

## Why we gave up the glass

Keeping the glass and darkening the cards would not hold: over a bright page the whole panel turns grey, and card contrast changes with the page tone. An opaque panel looks the same over any book.

A system `Form` for Settings would have cost the layout that drops a control under its title in narrow windows, so we drew the cards ourselves. Rows are 52pt, not the 55pt of the reference, so one more row fits in a half-height sheet on a folded phone.

## What is left

Fewer rows fit at once, and the page no longer shows through. Real devices, large text and the home screen's sheets have not been checked by eye yet.
