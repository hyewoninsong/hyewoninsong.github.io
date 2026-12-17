---
title: "Two tutorials instead of one: first install starts at the + button, replay covers editing only"
date: 2026-12-17T11:35:43+09:00
app: "timetable"
tags: ["devlog", "design", "swiftui"]
summary: "A fresh install now opens on an empty home and walks you to the + button to create your first timetable or calendar. Replay skips that and runs only the ten editing steps. Calendars add two more: set a repeat, then pick how far a change reaches."
---

A fresh install now opens on an empty home screen. The guide points at the + button, you create your first timetable or calendar yourself, and only then does it teach creating and moving events. Replay covers that second half only.

## The first screen is home, not a grid

The app used to create a "My Timetable" for you and start the tutorial on its grid. That stayed true after the home screen and the four-step creation sheet arrived, so nobody was ever shown how to make a document, and calendars never appeared in the first run at all.

| When | What the guide covers |
|---|---|
| First install | Empty home → welcome card → ring and finger on + → creation sheet → editing steps on the new document |
| Replay | Create → move → resize → edit → duplicate → delete → undo → redo → settings shortcut → lock |
| From a calendar's month view | One extra step first: open a week |
| Calendars (since 2026-12-02) | Two more steps after edit: repeat, then repeat scope |

![An empty home with a coach card and a ring on the + button](/blog/timetable-tutorial-onboarding/home-add-step.png)

During the + step, "Import from File" is disabled. Imported timetables open locked, which would break the very next instruction.

Once the document exists, the card moves onto it and the counter continues from step 2.

![The new timetable's grid with the step 2 card and a create demo](/blog/timetable-tutorial-onboarding/grid-create-step.png)

## Two things replay no longer does

Replay means "show me the gestures again." Asking you to create a document each time would leave a new one behind on every replay, so the + step is first-install only.

The old tutorial also opened the settings sheet first to pick days and hours. The creation sheet asks that now, so the duplicate step is gone.

## On a calendar, opening a week is the first gesture

Calendars open in month view; the editable grid is the week you tap into. Replay from month view used to jump to a week automatically, which skipped the one thing you need to know. Now the card sits on the month and a ring marks one week row. Tap any date and the tutorial continues in week view.

![Month view with an "Open a Week" card and a ring around one week row](/blog/timetable-tutorial-onboarding/month-open-week.png)

Where month and week are already side by side, such as a landscape iPad, the step is dropped before it starts.

## What lost

- **Keep the pre-made timetable and still point at +.** It asks you to make a second one for no reason.
- **Start on the grid and mention + at the end.** The guide would bounce between two screens.
- **Finger demos inside the creation sheet.** It asks one thing per page and explains itself.

## What tripped us up

The step counter. "Open a week" exists on some layouts and not others, and removing it after you have passed it turns "step 3 of 11" into "step 2 of 10". It can now only be removed before you reach it.

Three screens read the same progress: home, month view and the grid. A step that none of them claims is invisible while its control locks still apply, so every new step is assigned to exactly one screen.

## Where it stands

Checked on screen on iPhone from a fresh install through week view. The iPad two-pane layout and right-to-left languages have not been looked at yet.

## 2026-12-02 — Calendars now teach the repeat scope menu

Tapping a repeating event in a calendar asks a question before it selects anything: this event only, this and following, or all events. The guide never showed that menu, so the first time you met it you met it cold.

Calendar guides now have two more steps after edit.

| Step | What you do | When it advances |
|---|---|---|
| Repeat | Open an event, set a repeat such as weekly, save | The visible week has a repeating event |
| Repeat scope | Tap a repeating event and pick one option | You pick from the menu |

While the menu is up, the card spells out each option on its own line: just this day, this day and everything after, first to last. The menu gets a ring and the finger taps a different row each cycle, so it never reads as "pick this one".

![The scope menu beside a repeating event, with the coach card explaining what each option changes](/blog/timetable-tutorial-onboarding/scope-menu.png)

There are two steps because a new calendar has nothing repeating in it. The event the guide just had you create is a one-off, so a menu-only step would have nothing to tap. In the edit form the repeat step shows a one-line hint rather than a finger demo; the Repeat row sits in different places on iPhone and iPad.

![The event edit sheet with a hint at the bottom telling you to set a repeat and save](/blog/timetable-tutorial-onboarding/repeat-hint.png)

If the calendar already has a repeating event in view, the repeat step passes on its own and the total on the counter stays the same.

What lost:

- **Skip the step when nothing repeats.** People starting from an empty calendar would never see it.
- **Have the guide create a repeating event for you.** Every step so far advances only on something you did.
- **Advance on the save button.** There are three ways to save. Watching the data instead covers all of them and gives the "already there" skip for free.

One snag: after saving, the event stays selected, and a tap on a selected event opens the editor instead of the menu. The guide clears the selection once when the scope step begins.

Checked on iPhone from repeat through picking a scope. The iPad edit pane and languages other than Korean have not been looked at yet.

## 2026-12-17 — On Android too, and walking it to the end found three dead ends

The Android app now starts at the + button on an empty home as well, and its calendar guide runs all thirteen steps including repeat and repeat scope. The port passed some three thousand automated tests. Following it by hand on an emulator, first step to last, got stuck three times.

| Where it stuck | What was happening | Fix |
|---|---|---|
| Replaying on a calendar with events: "Create" is impossible | The week opened locked | Watch the state's flow, not the value on screen |
| The trash button leaves you on "Delete" | The event was gone but the guide was never told | One delete path instead of two |
| The first row of the scope menu is hidden | The card grew to explain three options and covered it | Scroll the grid once when the menu opens |

The lock was the subtle one. The guide unlocks the grid when an editing step begins; a week with events opens locked. When both happen inside one frame, the value the screen sees goes from locked to locked. A `LaunchedEffect` keyed on it never runs again, and the lock button is disabled during the guide, so you could not fix it yourself. The guide now collects the `StateFlow` and unlocks whenever it locks.

A fresh install would never have shown this, because an empty calendar opens unlocked. A guide needs one full walk from every place it can start.

Walked end to end on a phone-size emulator in English. Real devices, large fonts and right-to-left languages are still to come.

## History

- 2026-11-29 — Split the guide into first install and replay; added "open a week" for calendars.
- 2026-12-02 — Added the repeat and repeat scope steps for calendars.
- 2026-12-17 — Brought both guides to Android and fixed three places where it got stuck.
