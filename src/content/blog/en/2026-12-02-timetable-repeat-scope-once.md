---
title: "We asked 'this event, following, or all?' three times — now once, when you select"
date: 2026-12-18T03:45:03+09:00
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

![The editor title shows the chosen scope, "This schedule only"](/blog/2026-12-02-timetable-repeat-scope-once/sheet-this-only-open.png)

There is no scope control inside the editor: two places to choose would bring the conflict back. If you picked wrong, close and pick again. Only in the wide side-by-side layout, tapping the open block again reopens the scope menu, and the outlines and preview change together.

## Values that cannot differ per occurrence

Title, color, the shared note and the repeat pattern belong to the series, so a single occurrence cannot have its own. We first dimmed those fields in a "This schedule only" editor and added a line explaining why. That lasted a day: fixing a typo in a name meant closing the editor and picking a scope again. Nothing is locked now. Those values go to every occurrence whichever scope you chose.

## What removing the question exposed

A UI test caught this: choose "This schedule only", write a date note, save, then tap trash. The whole series was deleted.

A three-day-old rule reset the selection to the default scope after a note-only save, because that save never asked for a scope. With the scope now chosen up front, the rule silently widened the selection to the whole series, and the delete alert that used to catch it was gone. The rule is removed: no save changes the selection's scope. When you remove a confirmation, look for what it was quietly guarding.

## What lost

- **Ask on ✓ only when the scope was never chosen.** A button that sometimes asks, and a preview that still has no scope.
- **Keep asking on delete.** That alert was added a week earlier, when every selection defaulted to the whole series. Now the tap asks first and undo restores in one step.
- **A scope card at the top of the editor.** Removed ten days ago for getting in the way of the values.

## Where it stands

A long press selects with the default scope, the whole series, because the gesture doubles as a drag. Trash in that state removes the series. It was the spot to watch, and on December 17 we changed it. Verified on iPhone only so far.

## 2026-12-07 — Unlocking asks the same question

One entry point was missed. With the week view locked, tapping a repeating event only shows its details; unlocking then selects it. That path never asked for a scope. It selected the whole series the moment the lock opened, so outlines appeared on several days after a tap on one block.

Unlocking now waits for the grid's zoom to finish and shows the same scope menu next to the block. Nothing is selected until you choose; tapping outside leaves an unlocked grid with no selection.

![Locked week view with a repeating event tapped; the info pill and the lock sit at the bottom](/blog/2026-12-02-timetable-repeat-scope-once/unlock-locked-tap.png)

![Right after unlocking: the three-row scope menu next to the tapped block](/blog/2026-12-02-timetable-repeat-scope-once/unlock-scope-menu.png)

An occurrence moved to another day gets its two-row menu, as it does on a tap. One-off events still select directly.

The cause: when the tap learned to ask first, the unlock path stayed on the older rule. Two routes to the same result, one updated. The timing needed care too. Unlocking zooms the grid from 30-minute to 5-minute rows, so a menu shown immediately lands where the block used to be.

## 2026-12-17 — No question before, one line after

Asking once left some changes silent. Long-press a block, tap trash, and the series disappears from every week, while the week on screen loses only a block or two. Renaming in a "This schedule only" editor renames every occurrence.

When a change reaches past what you can see, a line now appears under the grid with Undo next to it: all events deleted, all events changed, or title changed for all events.

![Right after saving a new title: both days changed, and a toast says so with an Undo button](/blog/2026-12-02-timetable-repeat-scope-once/rename-toast.png)

It stays quiet when you dragged after choosing "All schedules" yourself. Asking before deleting lost again: a question you see every time is one you stop reading.

The same review found a real bug. Choose "This and following", drop the block on the weekday of another occurrence, and that occurrence steps aside to the nearest free day, as intended. Drag once more, and earlier weeks changed too.

On the drop, the selection moves to the occurrence now under your finger, but the scope stayed with the block you had dragged. With no scope on the new selection, the app fell back to its default, the whole series. Scope and anchor date now travel with the selection. Every test had stopped at the first drop, so the drag tests now drag a second time.

## 2026-12-18 — A missing toast led to a wrong save

On a landscape iPad, the editor sits next to the week view. It has no checkmark: edits are saved when the selection clears.

Yesterday's "title changed for all events" line never appeared there. Logging its condition showed the scope was "All schedules", not "This schedule only". The toast was fine; the save was wrong. Moving one Monday occurrence to Tuesday and tapping an empty slot moved next week's Monday too, while the editor still read "This schedule only".

It was a matter of order. Tapping an empty slot clears the grid's selection first, and the chosen scope with it. The editor's selection clears a beat later. In between, the form redrew, recomputed what it would save, found no scope and fell back to the whole series. About 0.08 seconds later, that was saved.

Clearing the scope now goes through one function, and that function saves first. We had only ever looked at the edited week, where moving one occurrence and moving the series look the same. Scope checks now include the following week.

## History

- 2026-12-02 — Scope is chosen once, at selection.
- 2026-12-07 — Unlocking with a repeating event tapped shows the scope menu.
- 2026-12-17 — Changes that reach every occurrence say so afterwards, with Undo. Fixed the scope being lost after a drop. The text now reflects that nothing is locked.
- 2026-12-18 — Fixed "This schedule only" edits in the iPad side editor being saved to the whole series.
