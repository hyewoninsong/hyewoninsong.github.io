---
title: "We asked 'this event, following, or all?' three times — now once, when you select"
date: 2026-12-02T03:46:34+09:00
app: "timetable"
tags: ["devlog", "swiftui", "design"]
summary: "Recurring calendar events asked for the edit scope on select, on save and on delete. The answers could contradict each other, and the live preview could differ from what got saved. The scope is now chosen once, on the grid, and everything else follows it."
---

Tap a recurring event and you choose "This schedule only", "This and following" or "All schedules". That is now the only time you are asked. The editor's checkmark and the trash button use that choice without asking again.

## The same question lived in three places

| When | What asked |
|---|---|
| Tapping a block | A scope menu next to the block |
| Pressing ✓ in the editor | The ✓ button opened a scope menu |
| Trash or "Delete Schedule" | An alert with the three scopes |

Each made sense alone. Together they contradicted each other: pick "This schedule only" on the grid, edit, press ✓, and you could answer "All schedules". On wide screens it was worse. The editor sits beside the grid and previews the edit live, and a preview needs a scope, so it drew "All schedules" and then let ✓ save something else.

## Scope belongs to the selection

One rule: **the scope is set when you select on the grid, and drag, live preview, save, duplicate and delete all follow it.** The outlined occurrences are what the preview shows, what ✓ saves and what the trash removes.

On iPhone the editor covers the grid, so the outlines are hidden. The editor's title now carries the scope instead of "Edit Schedule".

![The editor title shows the chosen scope; the Repeat row is dimmed with a one-line reason](/blog/2026-12-02-timetable-repeat-scope-once/sheet-this-only.png)

There is no scope control inside the editor: two places to choose would bring the conflict back. If you picked wrong, close and pick again. Only in the wide side-by-side layout, tapping the open block again reopens the scope menu, and the outlines and preview change together.

## "This schedule only" cannot change the repeat rule

One late question remained: changing the repeat pattern after choosing a single occurrence. A single occurrence has no rule, so we used to ask again. Now the repeat controls are dimmed with a one-line reason, rather than hidden, because a missing setting reads as a removed feature.

A side effect: occurrences that were moved to another day used to select as "This schedule only" without asking. With the rule locked in that scope, there would be no way to reach the series from them, so they now show the menu too.

## What lost

- **Ask on ✓ only when the scope was never chosen.** A button that sometimes asks, and a preview that still has no scope.
- **Keep asking on delete.** That alert was added a week earlier, when every selection defaulted to the whole series. Now the tap asks first and undo restores in one step.
- **A scope card at the top of the editor.** Removed ten days ago for getting in the way of the values.

## Where it stands

A long press selects with the default scope, the whole series, because the gesture doubles as a drag. Trash in that state removes the series. It is visible and undoable, and it is the spot to watch. Title, color and the shared note still apply to the whole series in any scope. Verified on iPhone only so far.
