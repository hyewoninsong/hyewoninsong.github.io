---
title: "Weekends were hidden, yet they kept showing up — so we stopped widening the week and added a '+4' pill"
date: 2026-11-30T09:36:00+09:00
app: "timetable"
tags: ["devlog", "swiftui", "design"]
summary: "Hide Saturday and Sunday in a calendar and the week view now stays at five columns. Events on hidden days are kept, and a small pill at the end of the header says how many this week has."
---

Set a calendar to show Monday–Friday and the week view is now five columns in every week. Events that fall on the weekend are not deleted; when a week has some, a small pill at the end of the weekday header shows the count.

## Some weeks ignored the setting

The question was whether hiding weekends should delete repeating events that land on them. Checking the current behavior first, we found the app did something else: any week with an event on a hidden day was widened to seven columns. Nothing gets missed, which is safe.

A daily repeat breaks it. One "every day" event puts an occurrence on every weekend, so every week widens and the Monday–Friday setting never takes effect. With only occasional weekend events the column width changes as you swipe from week to week.

## Count, don't delete or widen

| What | How |
|---|---|
| Week columns | Always the days you chose |
| Events on hidden days | Kept. The month view shows all of them |
| Hidden events this week | A "+4" pill at the end of the header. Tap for a list, tap a row to edit |

The pill is a gray half-capsule attached to the outer edge of the last column. Narrow columns show the number only; wide ones spell out the days. Under the day settings there is one fixed line saying hidden days keep their events.

## Why the alternatives lost

- **Delete on hide.** Timetables do this, but a calendar occurrence is part of a series. Removing only weekends from a daily repeat means rewriting the rule, and a date-based yearly repeat lands on a different weekday each year. A view setting should not delete data.
- **Warn with a count when hiding.** An open-ended repeat has no count.
- **Widen that week.** The old rule, dropped for the two reasons above.

Counting only the week on screen always gives one finite number, whatever the repeat type.

## Three fixes after looking at it

- At mid-height the pill read as a badge on Friday, and on the date line it would overlap the today circle. It now sits on the weekday-letter line at 10pt.
- The last list row touched the popover's rounded corner. The list got 6pt of padding top and bottom.
- The popover's glass picked up the color of the event blocks behind it, which made the color dots meaningless. This list uses an opaque background.

One more turned up on the way: the time axis still stretched for events on hidden days. A hidden Saturday 4:30 event made the weekday grid start before dawn with nothing on screen to explain it. The axis now counts visible days only.

## Time still widens

Events outside the visible hours still stretch that week's time axis. A hidden day means "I don't look at that day", but an out-of-hours event belongs to a day you are looking at, and leaving it out would make that day look free.

The wide iPad columns and right-to-left languages have not been checked on screen yet.
