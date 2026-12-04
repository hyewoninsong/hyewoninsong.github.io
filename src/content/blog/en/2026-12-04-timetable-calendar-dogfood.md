---
title: "Ten rounds of using our own calendar — each fix became the next round's problem"
date: 2026-12-04T06:38:05+09:00
app: "timetable"
tags: ["devlog", "swiftui", "design"]
summary: "We stopped reading code and used the calendar ten times, one job per round. New events now land on today or the date you tapped, a saved event is always visible, and the block you just moved no longer hides under the info pill."
---

A new calendar event now lands on today, or on the date you just tapped in the month view. A saved event is always on screen afterwards, and the block you just selected or moved no longer sits under the info pill at the bottom. None of this came from reading code. It came from using the app.

## One round is one job a person brings

Reviewed screen by screen, every screen is fine. The friction lives between screens. So each round had one lens: add the first event, repeat an event and change one occurrence, browse the month and move something, delete and undo, drag, add notes and alerts. Later rounds were dark mode and large text, and the last was a full re-walk.

A UI test does the tapping on a simulator and takes a screenshot at every step. Pass or fail is ignored. We write down what we expected at a step first, then look at the picture.

## Each fix produced the next finding

Round one: tapping + on a Friday put the draft on that week's Monday, a day already gone. A timetable rule ("first free slot of the first weekday") was running on a screen that has dates. It now starts from today.

Round two: that fix made a new case common. Create "weekly on Tue, Thu" on a Friday and the start date is today, so this week has no occurrence. Tap save and the sheet closes on an unchanged grid. After saving, the view now moves to the week of the first occurrence.

Round three: tap the 9th in the month view, tap +, and the draft was back at the start of the week. The month view has no + button, so tapping a date is the only way to say "here", and the app forgot it. It now remembers the tapped date while you stay on that week.

The rule that came out of it: after every fix, extend the journey one step and look there.

## An overlay appears after the selection

Selecting an event shows a pill with its repeat pattern and time. Tap or drop a block near the bottom of the screen and the block you just touched was entirely under the pill and toolbar. The scroll margin only counted toolbar buttons; the pill appears after selection and that math never knew about it. The grid now scrolls by exactly the hidden amount once the pill settles. Always reserving the pill's height lost: the scroll range would jump on every selection.

The pill itself shrank its date range to 60% when arrows were shown beside it.

![Info pill with the date range at half the size of the text next to it](/blog/timetable-calendar-dogfood/pill-before.png)

A clipping audit cannot see shrunk text. A line visibly smaller than its neighbour in the screenshot gave it away. When the long form does not fit at full size, the pill switches to numeric dates.

![Info pill with numeric dates at the same size as the other column](/blog/timetable-calendar-dogfood/pill-after.png)

## Most awkward defaults were decisions

The default for a new event is "weekly, no end". For a one-off appointment you have to open the repeat row and pick "never". We were about to change it, then found it in the decision log, chosen on purpose twice. It stayed, filed as the owner's call, with the walk as evidence of what it costs.

## The tool lied once

After the dark mode and large text rounds, the "default" re-walk came back dark. Simulator appearance and text size persist; the walk script only set them when asked and never reset them. It now sets both on every run, and that round was walked again.

## Where it stands

Ten rounds, 17 findings, 9 fixed, nothing new blocking in the final walk. These ten were all on an iPhone in Korean; iPad and other languages came in the twenty rounds below, and real-device haptics are still unseen.

## 2026-12-04 evening — twenty more rounds, and rotating the iPad re-locked the grid

Twenty more rounds under conditions the first ten never saw: iPad split view, period-based calendars, English, German and Arabic, long titles, dragging across weeks. One finding blocked people, and it was on iPad.

Unlock the week grid in portrait, select an event, rotate to landscape: the grid came back locked with nothing selected. Rotate back, still locked.

The calendar draws one pane when narrow and [week | edit] when wide, as two branches of an `if`. Both call the same grid view, but in SwiftUI a view's identity is its position in the code. Cross the branch and it is a new view; the lock and selection it held in `@State` start over. Sharing a view between two layouts shares code, not state.

It went unseen for two reasons. Every iPad check started and ended in one orientation. And the edit pane reads the selection from outside the grid, so it kept showing the form after rotation; a single screenshot looked right unless you compared it with the grid's lock on the left.

The fix is small: a plain box holding the lock and selection lives above the branch and is handed down. The grid writes to it on change, and a freshly created grid reads it once on appear, without animation. Leaving for the month view or another calendar clears it.

![iPad calendar in landscape after rotation: the grid on the left is still unlocked with two recurring events outlined, and the edit pane on the right shows the same event](/blog/timetable-calendar-dogfood/ipad-rotate-keeps-selection.png)

Smaller fixes: dragging a weekly series to the screen edge now says it cannot move to another week instead of doing nothing, pulling the display start time earlier no longer hides the new hours above the fold, "10 time" is "10 times", and Arabic weekday chips no longer break mid-word.

Thirty rounds, 35 findings, nothing new blocking in the final walk. The timetable's own split view has the same branch shape and has not been rotated yet.

## History

- 2026-12-04 — ten rounds on iPhone in Korean.
- 2026-12-04 evening — twenty more (iPad, other languages, period-based); lock and selection survive rotation.
