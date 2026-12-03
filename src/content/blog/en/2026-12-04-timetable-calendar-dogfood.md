---
title: "Ten rounds of using our own calendar — each fix became the next round's problem"
date: 2026-12-04T02:10:04+09:00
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

Ten rounds, 17 findings, 9 fixed, nothing new blocking in the final walk. All of it on an iPhone in Korean; iPad, right-to-left languages and real-device haptics are still unseen.
