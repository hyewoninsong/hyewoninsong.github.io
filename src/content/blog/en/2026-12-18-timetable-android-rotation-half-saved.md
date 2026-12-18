---
title: "Rotating the phone kept only half of what you picked"
date: 2026-12-18T04:55:27+09:00
app: "timetable"
tags: ["devlog", "android", "data"]
summary: "A screen that keeps some of your choices after a rotation is worse than one that loses them all: you don't notice, and you press the button."
---

You can now turn the phone in the middle of printing, creating or exporting a timetable and keep everything you picked. Before, only part of it survived, so the wrong page could be printed or the wrong kind of document made.

## Four screens had the same fault

| Screen | Kept | Lost |
|---|---|---|
| Print | Copies per page | Paper, orientation, text color, size |
| New document | The step you were on | Type, days, hours, name |
| Export to calendar | The open sheet | Period, interval, target calendar |
| Rename | Nothing | The dialog and the typed text |

Print shows it best. Pick landscape and four per page, turn the phone and turn it back: still four per page, but portrait.

![Before: four per page is kept, but the page is portrait again](/blog/timetable-android-rotation-half-saved/print-before.png)

![After: landscape and four per page are both kept](/blog/timetable-android-rotation-half-saved/print-after.png)

## Half kept is worse than all lost

In the new document steps, rotating on step 4 left you on step 4 with the answers quietly reset. Confirming there made a timetable when you had picked a calendar. Had it gone back to step 1, you would have noticed.

So the rule is now: a screen saves every choice, or none of them. Blocking the rebuild on rotation would not help when the system restores the app. Closing the sheet would make you start over. Saving everything costs a little code and asks nothing of you.

## Saving the values was not enough

On the export sheet, an effect loads the last export's settings. It runs again when the screen is rebuilt, so it would have written over the restored choices. It now fills them in once per open.

Rename had another cause. In landscape the app can switch from one pane to two, and `rememberSaveable` finds its value by position in the composition. A different layout means a different position, so the dialog now has a fixed key.

## A touch the system takes is not a lifted finger

The same pass found that if a system gesture took over while you were dragging an event, the event was saved wherever it happened to be. Compose reports a cancel as a change that is no longer pressed and is already consumed. Our loop consumed it first and asked afterwards, so a cancel looked like a drop. Asking first puts the block back.

## What we check now

An open sheet after rotation looks like a pass. From now on we set every value to something other than its default, turn the phone both ways, and read each one.
