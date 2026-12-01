---
title: "A calendar on top of the timetable — alternating weeks and \"this day only\" changes"
date: 2026-12-01T15:04:49+09:00
app: "timetable"
tags: ["devlog", "swiftui", "data", "android"]
summary: "Assign a timetable to each week (alternating weeks included) and keep cancellations and makeup classes on their dates only. The grid was reused as is."
---

A SuperTimetable timetable is a weekly template: weekday × time. It cannot say "week A, then week B", or "this Wednesday is cancelled". So the timetable stays what it is, and a **calendar** sits on top of it: which timetable each week uses, and what is different on a specific date.

> On the evening of 2026-11-10 this assignment model was removed. The calendar no longer takes timetables; it **holds dated events of its own** — see the last section. Everything above it is the two days that led there.

## Assign by week; alternating weeks are just a rule of length two

Opening a calendar puts a strip above the familiar grid: ‹ Nov 9–15 ›, Today, a week/month toggle (the arrows and week range were removed on Nov 11 — it is now a year-and-month title and you swipe the date row; the week/month toggle went the same day, and the calendar now opens on the month, see below), and a capsule reading "This week: Siwoo · Week 1/2". The weekday header gains dates; today is a filled circle.

![Calendar week view — dates in the header, the assignment capsule, a pinned block](/blog/timetable-calendar-plan/week-view.png)

The assignment sheet offers four scopes — this week only, every week from here, alternate weeks from here, a rotation from here — and alternating weeks means one timetable per slot. A preview lists the next six weeks. The first version laid all of it out vertically on one screen; the same afternoon it was folded into one row per item (see the update below).

![First assignment sheet — four scope radios and the week 1 / week 2 slots on one screen](/blog/timetable-calendar-plan/assignment-sheet.png)

On disk a rule is `{ from: "2026-03-02", timetables: [A, B] }`: length 1 is weekly, 2 alternating, 3 a three-week rotation, valid until the next rule starts. One week can be overridden on its own (an exam week is "none"). Alternating weeks got no concept of their own.

## Every edit inside the calendar is for that day only

Move, delete or create a block in an assigned week and the timetable file is untouched; the change is stored as an exception on that date — a copy (replace), a removal, or an addition. Changed blocks carry a small pin. Two weeks later, when the same timetable comes back, there is no trace.

Removed events are not drawn, so there has to be a place to see what changed. Tapping a weekday header opens the day sheet: assigned timetable, a holiday switch, and the day's changes with a Revert button per line.

![Day sheet — assigned timetable, holiday switch, a removed event with Revert](/blog/timetable-calendar-plan/day-sheet.png)

The month view shows a strip per week with the timetable's initial and representative color, color bars per day, a pin on days with exceptions, grey for holidays. Tap a day for its week; tap a strip for that week's assignment.

![Month view — week strips, color bars, pins, grey holidays](/blog/timetable-calendar-plan/month-view.png)

## The grid was not rewritten: the week is a virtual timetable

The biggest decision was **not** to build a new week view. The grid is thousands of lines of pinch zoom, long-press drag, resize handles, period axes and the now line. Instead, the store answers a calendar id with the resolved week shaped like a timetable. The grid reads `store.timetable(id:)` and calls `updateSchedule` as usual; the first line of each mutating store method branches on "is this id a calendar" and writes a date exception instead. Undo is a snapshot of the calendar, so the grid's undo button just works.

Two alternatives lost. Alternating weeks as "ISO week parity plus a flip toggle" breaks at the year boundary of 53-week years and had already been removed last month over alarms. And storing calendars inside the timetable save file as a sibling array was dropped on the spot: a document that spans several timetables should not live inside one of their files. Calendars have their own file; the timetable format and version are unchanged, dangling references read as "none" instead of breaking anything, and an older app build never touches the file, so a rollback keeps it.

## Why the segmented control would not switch

Two causes stacked. In the UI test, `-calendar.viewMode week` as a launch argument lands in the `UserDefaults` argument domain, which is read before the persistent domain — the app wrote the new value, `AppStorage` kept returning "week". And in the view, `Image(...).tag(.week).accessibilityLabel("Week")` buried `.tag` inside a modifier, so `Picker` ignored the item. `.tag` has to be the outermost modifier.

## Where it stands

Week and month views, the list segment and the virtual timetable are still there (only the toggle between week and month was removed on 11-11, last section). Assignment, date exceptions and holidays were removed on the evening of 11-10 and replaced by the calendar's own repeating events (last section). Alarms came next: since AlarmKit repeats only weekly, each calendar occurrence gets a one-shot alarm, registered 28 days ahead and capped at 64. Android followed on 11-12 (last section). Widgets and Siri reading the calendar come after that.

## 2026-11-09, afternoon — one row per item, and timetables are picked as cards

On a device the first sheet looked huge: four scope radios, a stepper, a radio list per slot and a six-week preview, fifteen rows for three items. It now follows the GoodNotes "More → Rotate page" shape: **the top level has one row per item, and picking happens one level in**, sliding sideways and back.

![Folded assignment sheet — Apply, Week 1, Week 2, Preview, each with its current value and a chevron](/blog/timetable-calendar-plan/assignment-rows.png)

The top level is "Apply  Alternate weeks from here ›", a Timetable group with "Week 1  Siwoo ›" and "Week 2  Ria ›", and "Preview ›" (the six-week name summary under it went away the same evening — see below). Only when a rotation is chosen does a "Rotation length" stepper row appear — controls that finish in place stay at the top level. The Apply page is four rows with one checkmark; picking one pops straight back. X and ✓ live on the top level only.

Picking a timetable started as four name rows with radios. The owner's call was "both preview and list, never pick by title alone" — a timetable is recognized by its shape. So the slot page reuses the picker the timetable list already has: a card pager where the centered card is the choice (ring and check badge), a toggle to a title list with silhouette thumbnails, sharing the list sheet's view-mode setting. "None" stands in the same place — an empty card at the end of the pager, the last row of the list.

![Slot page as cards — the Siwoo card centered with ring and badge](/blog/timetable-calendar-plan/pick-cards.png)

![The same page as a title list — thumbnails, names, "None" as the last row](/blog/timetable-calendar-plan/pick-list.png)

Tap and swipe do different things. **Tapping** a card or row commits and pops. **Swiping** changes the value but keeps the page open — the centered card is the value, so leaving with ‹ keeps whatever was centered. A momentary nil from the horizontal scroll position is ignored; reading it as "none" made the value jump mid-swipe.

Three alternatives lost: a stepper inside the Apply page (you would have to stay on that page after choosing "rotation", unlike the other three), `Picker` with `.navigationLink` style (free summary on the row, but items are text only, no cards), and a ✓ on the slot page (consistent with the period-import sheet, but the reference the owner pointed at makes tap the completion).

One small catch: options built as `Button` inside a `List` are tinted blue down to the label even with `.foregroundStyle(.primary)`. It only showed in a capture; `.tint(Color(.label))` keeps the text in label color. The checkmark lost its accent too that evening — nothing one level in is blue any more.

## 2026-11-09, evening — a timetable from one date to another, and the preview is a calendar

Two more notes came back on the afternoon build. The six-line preview ("Nov 9 Siwoo / Nov 16 Ria / …") did not say **from when to when**, and assignment was week-only, so "this timetable from the 11th to the 20th" could not be written. Exam fortnights and the gap between terms do not start on Mondays.

The Apply page gained a fifth option, "Date range". In this build, choosing it added "Start date ›" and "End date ›" rows; each opened a one-month calendar and popped the moment a day was tapped. Those rows and the separate Preview page went away the next day, when the calendar moved to the top level (see 11-10 below).

![Top level with Date range chosen — Apply, Start date, End date, Timetable, Preview](/blog/timetable-calendar-plan/assignment-range.png)

Storage got one more layer rather than a rewrite: `dateRanges` (start, end inclusive, timetable) sits above the week rules and week overrides, and "which timetable on this date" is answered range → week override → rotation. Replacing the week rules with ranges lost because alternating and rotating weeks are rules, not a range, and the morning's files would have had to migrate. Overlaps are cut at write time — the old range keeps only the pieces before and after — because resolving overlaps at read time makes "remove this range" unpredictable. A week can now change timetable mid-week, so the week view borrows its axis from the timetable with the most days and the capsule lists names in date order.

The preview is a calendar: a color → name legend, then three months of grid with a band per day in that day's timetable color, consecutive days joined into one band. Days this save does not touch are dimmed — outside the range, or before this week for a week rule.

![Preview calendar — legend and the November grid, a green band from the 9th to the 20th crossing the week boundary, the rest dimmed alternating weeks](/blog/timetable-calendar-plan/preview-calendar.png)

The band color tripped once. It started as the month view's "most used block color" of each timetable; in the capture two timetables were both red, a pastel one vanished into the background, and one timetable's ten days came out in **two colors** — with a tie in block counts, a dictionary `max` picks a different winner per call. Colors that point at a timetable now come from a fixed palette by list order (ten, no blue), shared by the month-view strip and the day cells a range covers.

Blue was removed one level in: the Apply checkmark is label-colored and the date picker's selection circle is `.tint(Color(.label))`. The selection outline hiding behind the thumbnail in the title list was fixed alongside — rows in a scroll view were exactly the thumbnail's height, so they got vertical padding (`List` rows already have it).

`dateRanges` did not last a day: it went away with the weekly rule when the model changed the next evening.

## 2026-11-10 — the calendar is always on screen, and the range is picked on it

The evening build had two calendars: one to pick a range (behind "Start date ›") and one to see the result (behind "Preview ›"). Same picture, two pages, and every correction meant going back and forth. The request was blunt: keep the calendar on screen and pick from-when-to-when on it.

Both pages are gone. The sheet now shows the Apply and Timetable rows, a one-line hint, then the legend and three months of grid — drawn from the unsaved draft, so changing the scope or a timetable updates the bands in place. "Show more months" adds three at a time, up to twelve.

![The sheet as opened — Apply, Week 1, Week 2 rows above, legend and the November grid with alternating bands below](/blog/timetable-calendar-plan/assign-sheet-calendar.png)

Tap any day and the scope becomes "Date range" with that day as both start and end. The second tap sets the end; a tap before the start restarts from there; after a full range the next tap starts over. Start | End cells appear above, the one the next tap fills outlined; they are buttons, so tapping "End date" lets you adjust only the end. Endpoints are label-colored circles; days the save does not touch are dimmed.

![After tapping the 11th and the 20th — a red band from 11 to 20 with circles at both ends](/blog/timetable-calendar-plan/assign-sheet-range-picked.png)

The half-picked state is a one-day range instead of an empty end: the band never breaks and ✓ is always valid. The first month is fixed when the sheet opens, so tapping a trailing October day in the November grid does not grow a card above and shift everything down.

One bug came out of the capture probe. The `onChange(of: scope)` that resizes the slots also reset "next tap fills the start" — and a calendar tap changes the scope, so the reset fired right after the first tap and the second tap became a new start. The reset now lives only in the Apply page. The probe itself tripped on an accessibility identifier set on the whole month card, which overrode every child day button; identifiers go on the title text only.

Alternatives: keep the Preview page and only draw bands on the range page (still two calendars), or make taps work only in Date range scope (a calendar that ignores taps under a weekly rule is more confusing than one that switches).

## 2026-11-10, evening — assignment is gone; the calendar holds its own dated events

Four revisions of the assignment sheet in two days, and the problem was never the sheet. To add one class you made a timetable, assigned it to weeks or a date range, then recorded what differed on a given day. The request was one line: put things on dates directly, like Google Calendar or Apple Calendar. So everything above is removed — week assignment, the rotation rule, date ranges, holidays, date exceptions, the assignment sheet and the day sheet.

The calendar now owns its events. The + button opens the same edit sheet a timetable uses, with one more group: Repeat — Never, Weekly, Every 2 weeks. With repeat on, the weekday chips become multi-select and you get 8 weeks / 16 weeks / 1 year presets plus a start and end date.

![New event sheet: Monday and Friday chips both selected, weekly for 8 weeks, start and end date above the calendar](/blog/timetable-calendar-plan/event-recurrence.png)

The calendar underneath is the tap-to-pick range calendar built that morning for the assignment sheet — the one thing carried over from the discarded model. The range is a gray band; days that actually get an event are bold with a dot. A summary line under it — the weekdays, the date span and the count, 16 in the capture above — says how many you are about to create.

![Range calendar: a gray band starting Nov 12 and running past New Year, a dot under every Thursday](/blog/timetable-calendar-plan/event-range-dots.png)

Touching a repeating event asks for scope: three choices, editing or deleting (editing started with two; "This and following" was added on 2026-11-12, below).

| Action | Question |
|---|---|
| Edit title, time, color, memo | This event · This and following · All events |
| Delete | This event · This and following · All events |
| Drag or resize on the grid | No question: that occurrence moves, and a scope bar under the grid changes it (see 2026-11-13, night; at first this asked the same question after the drop) |
| Change weekdays, range, weekly/biweekly | Follows the scope you picked: "this and following" changes only from that date, "all" changes the whole series (see 2026-11-16; it used to be the whole series, always) |

![Delete alert for a repeating event: this event, this and following, all events, cancel](/blog/timetable-calendar-plan/event-delete-scope.png)

At first editing had no "this and following", because it means splitting the series and "all events" seemed to lose its meaning afterwards. That was reversed two days later: editing now splits the series at that date (see 2026-11-12 below). Deleting had it from the start because it is just moving the end date one day back.

"All events" is not a blanket overwrite. The edit is compared field by field and **only the fields that changed** are applied to the series and to occurrences edited on their own. A memo on week 3 survives a series-wide rename. Resetting every individually edited occurrence was far less code, and silently lost that memo.

A series is a template event, a start and end date, weekdays, an interval (1 or 2), edited occurrences and deleted occurrences. A one-day event is a series whose start and end are the same day. Each occurrence's id is derived from the series id and its original date, so selection, an in-flight drag and VoiceOver focus survive a save. There is no open-ended repeat: an end date is required, two years at most.

What survived is the virtual timetable. The grid still reads `store.timetable(id:)`; what comes back is now "the occurrences that fall in this week". The vertical axis has no timetable to borrow from, so each calendar keeps its own settings (clock or period axis, visible hours, weekdays) and opens the existing timetable settings sheet. The month view lost its week strip, pins and holidays and shows a color bar per event.

![Month view: color bars per day, no week strip](/blog/timetable-calendar-plan/event-month.png)

Old files are not migrated. The calendar has not shipped, so there is no user data to protect: older files keep their name, order and week start and drop the assignments, with no backup copy. After release the answer would be different.

Calendar events have no alarms yet, and widgets and Siri still see timetables only. The scope question after a drag and the period-axis calendar are covered by tests but not yet checked on screen.

## 2026-11-11 — no arrows; swipe the date row to change weeks

The ‹ Nov 9–15 › label is gone. The top-left now shows only the year and month — a dimmed "2026" next to a bold "November" — and you change weeks by swiping the date row under it. The weekday letters stay put; only the date numbers slide, exactly one week per swipe. It is how Apple's Calendar does it. (A few hours later the grid started sliding too — two sections down.)

![Week header — dimmed year and bold month at top left, fixed weekday row, dates below with today circled](/blog/timetable-calendar-plan/week-title.png)

The header is now two layers: a fixed row of weekday labels, and under it a horizontal pager that holds only date numbers, one week per page. The pager keeps 520 weeks on either side of an anchor and quietly re-anchors when you get near an end. Pages are lazy, so only the visible week and its neighbours are ever drawn. (This scroll-view pager was removed two sections down; there are now just three pages.)

What changes during the swipe and what changes after it are split. The title follows your finger — drag halfway into a week that crosses a month and it already says "December". The grid switches once, after the scroll settles, so the app is not rebuilding a week of events for every frame of a swipe. (The week still changes once, on release — but the grid's picture now follows the finger.)

![Mid-swipe — weekday letters in place, date numbers shifted sideways, title already showing December](/blog/timetable-calendar-plan/week-mid-swipe.png)

The title's month is the month of the week's fourth day, so a week that straddles two months names the one with more days. The week containing today is the exception: it always shows today's month.

Keeping the arrows next to the swipe would have filled the corner right back up. Today, tapping a day in month view, and VoiceOver cover the rest — the title is an adjustable element that steps one week per swipe and reads the week's date range as its value. Paging the whole grid lost too: dragging a block and swiping weeks would fight over the same surface. Paging just the date row leaves every grid gesture alone. (Reversed hours later: there was a way to slide the grid while keeping a single one — two sections down.)

### The title said an Islamic month; the dates said November

While checking swipe direction in Arabic, with the region set to Saudi Arabia, the title read "جمادى الآخرة، ١٤٤٨ هـ" — the sixth month of 1448 in the Islamic calendar. The dates right under it were 9, 10, 11: Gregorian November.

![Before — an Islamic month and the year 1448 in the title, Gregorian dates 9–13 below](/blog/timetable-calendar-plan/hijri-title.png)

A `DateFormatter` given only a locale uses that locale's default calendar: Islamic for Saudi Arabia, Persian for Iran, Buddhist for Thailand. The app's date model is Gregorian, so numbers came from one calendar and words from another. It was not new, either — the old week-range label, the month view title and the dates VoiceOver reads had done this since the calendar shipped to main three days earlier. The text was just small.

It slipped through because the calendar is decided by **region**, not language. Tests built locales from a bare `"ar"`, which is Gregorian. Right-to-left checks ran with Egypt as the region — also Gregorian by default.

The rule is "does it name the same month as the numbers". Buddhist, Japanese-era and ROC calendars differ only in the year, so they stay: "พฤศจิกายน 2569" is the right title in Thailand. Calendars with different months get the same language's Gregorian form. Setting only the formatter's calendar is not enough — the date pattern is chosen from the locale's calendar, so you get an Islamic template (era marker included) filled with Gregorian values. Swap the calendar on the locale itself.

![After — نوفمبر ٢٠٢٦, the same month as the dates; the layout is mirrored so the title sits on the right](/blog/timetable-calendar-plan/gregorian-title.png)

In Arabic and Urdu you swipe right for the next week; the header already mirrors, so the pager needed nothing extra. Tests now include Saudi Arabia, Iran and Thailand as regions. Stepping the title with VoiceOver on a device and a full seven-day week are still unchecked.

## 2026-11-11, later — the calendar opens on the month; tap a date to enter its week

A calendar now opens on the month view. Tap a date and you are in the week that contains it; tap ‹ November 2026 on the week strip and you are back on the month. The week/month toggle at the top right is gone. The two views are no longer side-by-side modes but two levels: pick a week from the month, go back up to the month.

![Calendar's first screen — the November 2026 grid with a color bar per event and today circled; no week/month toggle](/blog/timetable-calendar-plan/month-first.png)

![After tapping the 19th — the week of the 16th to 20th, a back chevron and "November 2026" at the left of the strip, Today at the right](/blog/timetable-calendar-plan/week-back.png)

Back goes to the month you came from while the week on screen is still one of its rows; once you have swiped out of that grid it goes to the month the title names. Enter from November, swipe well into December, and ‹ lands on December. (At first it was always the title's month. That broke for weeks straddling two months and changed in the midday section below.) The year-and-month text is tappable too, because a lone chevron is a small target.

The previous section removed the ‹ › pair from this very spot, so the distinction matters. What left was a pair of arrows that moved sideways between weeks. What came back is one arrow that goes up a level. Weeks still change only by swiping the date row. (That changes in the very next section: swiping the grid works too.)

Four options lost. Keeping the toggle and merely defaulting to month leaves two routes to the same place. Remembering the last view means the first screen differs from one launch to the next, so the view mode is no longer stored at all (which also removes the stored value behind the segmented-control problem above). A real navigation push would rebuild the grid as a new screen and drop its zoom, selection and date pager; swapping layers in place keeps the grid as it stands. And a back button in the navigation bar's top-left would collide with the timetable list button that already lives there.

One exception: arriving with a specific event in hand skips the month and opens that event's week directly.

Verified on iPhone in Korean and Arabic. iPad and the unfolded iPhone Duo are not checked yet, and on an unfolded Duo the week view's date row was seen sitting a few columns off from the weekday letters. It looks like the date pager mis-sizing itself next to the side toolbar; that one is still open.

## 2026-11-11, morning — the grid now slides with the dates

Changing weeks now moves the date row and the event grid as one piece, and you can swipe the grid itself, not just the header. Only the weekday letters and the time axis stay put.

The swipe-the-date-row version, two sections up, lasted a few hours. Date numbers slid sideways while the events sat still, then swapped a beat after the numbers stopped — dates and events looked unrelated. And most of the screen is grid, where a swipe did nothing.

![Mid-drag — weekday letters and time axis in place, date numbers and event blocks shifted half a column to the left together, cut off at the end of the Friday column](/blog/timetable-calendar-plan/week-grid-mid-swipe.png)

(Both captures in this section predate the month-first change above, so the week/month toggle that no longer exists is still visible at the top right.)

| Gesture | Result |
|---|---|
| Swipe sideways on the header or the grid | One week over, if you pass halfway or flick |
| Drag vertically | Grid scrolls |
| Hold for 0.2 s | Select a block, or start a new event |
| Drag a selected block | The block moves; the week stays |
| Swipe from the screen edge | Back |

Paging the whole grid had lost for two reasons: fingers fighting over one surface, and a grid per week with its own selection and zoom. Each was solved separately.

There is still one grid. The neighbouring weeks are pictures of their events, drawn only while you drag. On release the week changes once, the offset jumps back by exactly one page in the same instant, and a spring takes it to zero — it reads as one continuous slide. The date row and the grid read the same offset value, so they cannot drift apart.

The fingers are sorted by a single `UIPanGestureRecognizer` instead of a SwiftUI `DragGesture`. After 8pt of movement, if horizontal is not 1.2× vertical it fails itself and the vertical scroll takes over; the scroll waits for that failure. The edit drag on a selected block and the edge back-swipe go first. The grid already sits on UIKit recognizers, and the failure relationships had to be set by hand.

Three real grids in a pager would have tripled selection, zoom and scroll position. Driving the grid from the date row's scroll view would mean feeding grid drags back into that scroll view. `DragGesture` has no way to yield to the edit drag.

### Next week's dates were showing outside the header

![Before, at rest — to the right of Friday the 13th, under the vertical toolbar strip, next week's 16 is visible](/blog/timetable-calendar-plan/week-date-leak.png)

On iPhone Duo the toolbar moves to a vertical strip at the side. Next Monday's date sat under that strip even at rest. The page was 334pt wide; the date row's frame measured 418pt.

A horizontal `ScrollView` extends its frame into an adjacent side safe area, the same way a vertical one lets content show under the home indicator. On an ordinary iPhone in portrait the side inset is zero, so nothing shows. Every earlier capture was on such a device, and I looked at screenshots without measuring the frame.

The scroll view is gone. Three pages are enough — this week and one on each side — stacked, moved with `.offset`, pinned to the column width and clipped horizontally only (today's circle pokes slightly below the row). The frame is now 334pt, and the 520-page pager from two sections up no longer exists.

### A drag that stopped, then released, was read as a flick

Drag less than halfway, hold, let go: it should return. It advanced a week.

`UIPanGestureRecognizer.velocity` keeps the value from the last movement. Holding still before lifting does not zero it. The rule "released above 250pt/s, go even if under halfway" trusted that number. Now the time between the last move and the lift is measured, and past 0.1 s the velocity counts as zero.

A quick flick and a short drag-and-release both passed. It took a third capture — drag, pause, release — to see it. Any gesture whose outcome depends on release velocity needs that third case.

In Arabic the direction flips. The offset is in screen coordinates, so the sliding layer is pinned left-to-right and only the weekday order inside each page is turned back. The earlier "the pager needed nothing extra" was the scroll view doing that work.

Checked on the folded iPhone Duo screen in Korean and Arabic. The unfolded Duo, a real device, iPad, Reduce Motion and VoiceOver are not checked yet. So whether the unfolded-Duo misalignment noted at the end of the previous section shares a root with this frame overflow is also unknown. And since this is no longer a scroll view, a two-finger horizontal trackpad scroll does not change weeks — still to do.

## 2026-11-11, midday — the tapped week row becomes the week view's header

Tap a date on the month grid and that week's row rises in place to become the week view's date row. The rows above slide up, the rows below slide down, and the event grid shows through the gap. Going back runs it in reverse: the rows close and the header's dates settle into their row. It is the move Apple's Calendar makes. Until now this was a 0.2s crossfade, which cannot show that both screens are talking about the same dates.

![Mid-rise — the 9–13 row is moving toward the header, the 16–22 row is being pushed down, and the grid is visible between them. Saturday and Sunday, absent from the week view, fade out](/blog/timetable-calendar-plan/zoom-open-mid.png)

What moves is a replica of the month view, not the real screens. The real week view mounts under the replica on tap; the replica's date numbers travel to the measured weekday slots of the real header, and then the replica is removed. The month always has seven columns and the week view only the visible days, so on a weekdays-only setup the weekend numbers fade and the weekday numbers spread to five columns.

Three options lost. `matchedGeometryEffect` on the date numbers: the two views swap in one slot, so one must leave before the other exists, and the splitting rows have no counterpart to match. Keeping the real month view alive over the grid and moving its rows: the month would have to stay mounted at all times. Reversing mid-flight: not worth it for a 0.5s decoration. Instead a 1.2s deadline removes the replica even if the completion never arrives, and Reduce Motion keeps the plain switch.

### Which month you return to

The last row of the November grid runs from November 30 to December 6. Tap it and the week view's title says December. Under the earlier rule, ‹ would open December and the header would settle into the top row — but it rose from the bottom row. So the calendar now remembers the month you entered from and returns to it while the week on screen is still in that grid. The cost: on a straddling week you can tap "‹ December 2026" and get November. The title says which month the week belongs to; ‹ goes back where you came from.

### A spring's completion fires before it settles

The first version used a spring, and the rows jumped 6–8pt on the frame the replica was removed. `withAnimation`'s completion defaults to `logicallyComplete`, which for a spring is the perceptual `duration`; the value keeps easing toward the target afterwards. Measured from recorded frames, 6–8pt of roughly 450pt was still left, about 1.4%. Invisible on an opacity or a few points of travel; visible when hundreds of points move and the completion's job is to remove the stand-in and reveal the real thing. A `timingCurve` ends exactly at its duration. The `removed` criterion was not tried, on the judgment that the replica would sit there swallowing touches through the tail.

### The bottom toolbar outlived the view that showed it

The week view has a lock button in the bottom toolbar; the month view has no bottom toolbar. After settling and swapping to the month view, the lock button hung over the month's last row for about half a second. The first guess, a late completion, was wrong: the callback came at 0.52s and the button's pixels disappeared at 1.05s. Declaring the toolbar hidden on the month view did not help. In the old 0.2s `withAnimation` swap it vanished on the same frame, and why the two paths differ is not established.

So the toolbar is hidden when the closing transition starts, and it is gone within the 0.45s the transition takes. The replica is also drawn at the size the month view last occupied rather than the current frame, which is shorter by the toolbar's height.

![Mid-settle — the rows are closing with the grid still visible in the gap; the lock button at the bottom left is already gone](/blog/timetable-calendar-plan/zoom-close-mid.png)

Neither problem shows in before/after screenshots. They showed up with the frame before and after the completion side by side, and the 30 frames after the end laid out.

Checked on iPhone in Korean and Arabic, with Reduce Motion, and when landing directly in the week view. iPad, iPhone Duo, the seven-day layout, a real device and VoiceOver are not checked yet.

## 2026-11-11, evening — the color bars grow into their event blocks

The midday transition carried only the dates. The tapped row's color bars faded as they reached the header, and the week view's blocks were already drawn underneath, simply revealed as the rows parted. Now each bar travels to its own block's place, its weekday column and its time, growing to the block's size while the title appears. Going back, the blocks shrink into the bars of their date cells.

![Mid-rise — under the 30th and the 2nd, red rectangles are growing into blocks with their titles appearing; the dimmed bar of the 2nd, a date outside the month, has reached full color](/blog/timetable-calendar-plan/zoom-blocks-open.png)

At this point the month view drew at most four bars per day; the week view draws only events inside the visible days and hours. So some have no partner. (Since midday on 2026-11-13 the bars are title chips, stacked as far as the cell's height allows, and overflow events leave from the "+n" line rather than the fourth bar's slot — see that day's section below.)

| Bar in the month view | Block in the week view | In the transition |
|---|---|---|
| yes | yes | the bar grows into the block, and shrinks back |
| yes | not visible (outside shown days or hours) | fades with the row, as before |
| none (fifth event onward) | yes | appears from the fourth bar's slot and grows |
| dimmed bar of an out-of-month date | yes | reaches full color on the way |

Curve and duration match the dates: 0.5s in, 0.45s out. Alarm badges appear once the block has nearly arrived.

### One more layer on the replica; the real blocks hide meanwhile

The flying blocks are one extra layer on top of the midday replica: an `Animatable` view that derives position, size, corner radius and title opacity from a single progress value, riding the same `withAnimation` as the dates. No new completion signal, no new deadline. Bars and blocks are matched by the event occurrence's id.

Each flying piece is two things: a colored rectangle that grows from the bar's frame to the block's frame, and the real block view at its real size centered in it, revealed during the first half. The rectangle fades near the end, leaving the same pixels as the real block underneath. The grid reports its own frame and layout metrics, and the layer reads that frame on every frame it draws, so blocks keep heading for the right place while the week view scrolls itself into position.

While the replica carries the blocks, the real grid hides its own. That flag is derived from the replica's state rather than toggled separately. The replica can go away on completion, on the 1.2s deadline, or because another screen abandons the transition; a separate switch would eventually miss one of those and leave the blocks invisible. Un-hiding is not animated either: riding the replica's 0.12s fade would give a moment where both copies are half transparent.

![Mid-settle — the 9–13 row is coming back down and three blocks are shrinking toward their date cells, titles still centered](/blog/timetable-calendar-plan/zoom-blocks-close.png)

### What lost

- `matchedGeometryEffect` between bar and block: same reasons as for the dates, plus the blocks live in a scroll view that clips them under the header.
- Moving the live block views: their frames are already owned by selection, dragging and resistance, and the scroll view clips them, so they cannot start from a row outside the viewport.
- Scaling the block image up from the bar (`scaleEffect`): a 40×3 bar to a 60×70 block is a different ratio on each axis, so the title flies squashed.
- Crossfade in place: the point was to move like the dates.

### The title flew clipped and popped in late

The first cut aligned the block image to the top left of the growing frame. Laid out frame by frame, the title was cut off below the frame while it was still flat and only came up near the end, because a block centers its title and a small top-left window shows the empty top. Centering the image in the frame keeps the title visible from the start. The final picture is identical in both versions; only the middle frames differ.

Getting those frames took a wrong turn too. Simulator screen recording writes a frame only when the screen changes, so idle time has no frames and "the tap happened at second N" does not hold; a 0.5s transition fits entirely inside that error. Cutting by time gave the wrong frames. Reading each frame's timestamp and splitting where the gap exceeds 0.25s yields one burst per transition (40–48 frames for 0.5s, 36–41 for 0.45s), which can then be extracted by frame number.

Checked on iPhone in Korean (first, middle and last rows) and in Arabic with the mirrored layout. Period-based calendars, going back with a block selected, days with overlapping events, iPad, iPhone Duo and a real device are not checked yet.

## 2026-11-11, night — the repeat calendar is one month, paged sideways

Turning on repeat used to make the event sheet two or three screens long: the range calendar stacked three month cards, and a year-long repeat stacked more than twelve, with alerts and notes below all of it. Now there is **one** month card.

![Event sheet — biweekly repeat with the 16-week preset, start and end cells above a single month card titled February 2027 with back and forward arrows](/blog/timetable-calendar-plan/recurrence-one-month.png)

| Action | Result |
|---|---|
| `‹ ›` in the card header, or a horizontal swipe on the card | previous / next month |
| Tap the start or end cell | the calendar jumps to that date's month |
| 8 weeks · 16 weeks · 1 year chip | the calendar jumps to the new end date's month |
| Tap a day | start, then end. The month does not move |

The card always draws six weeks, so paging never changes the sheet's height. Picking works as before: first tap is the start, second the end.

The calendar follows changes made outside it and ignores its own. If tapping a dimmed next-month day paged the card under your finger, the second tap would land on the wrong day.

A popover was the first idea and lost for three reasons: on iPad the event editor is already a popover, an iPhone popover makes day cells too small, and it brings back the separate range screen removed a day earlier. A collapsible calendar is shorter still, but the calendar stops being always visible and the sheet height jumps on every expand.

One precaution: with button cells a swipe could end up picking the day it passed over, so cells are now tap gestures (a tap fails on movement) with the button trait and an accessibility action added back. The swipe is recognized alongside the sheet's vertical scroll and pages only when it ends at least 50pt sideways and 1.5× more horizontal than vertical. iPad popover and Arabic layouts are not yet checked by eye.

## 2026-11-12 — the same calendar on Android: same file, a different moment to roll the alarm window

The Android app now has the calendar too: the `Timetables | Calendars` segment in the list, a month view where tapping a date opens its week, repeats with scope questions, week swiping, the month ↔ week transition, and per-occurrence alarms. Only the **final shape** of everything above was ported; the assignment model that was dropped along the way never crossed over. The code is up in three parts (model and storage, screens, motion and alarms) and is not released yet.

`calendars.json` is the same file on both platforms: same keys, same version numbers, same rules for older versions, unknown newer versions and broken elements.

| Action | Result |
|---|---|
| `Calendars` segment in the list sheet | calendar cards, a title list, search |
| Tap a date in the month view | the tapped week row rises into the date row and the color bars grow into blocks |
| Swipe sideways in the week view | date row and grid slide together to the previous / next week |
| `‹`, system back, the back gesture | the same transition in reverse, back to the month |
| Edit, drag or delete a repeating event | a scope question; one question is one undo |
| An alarm on a calendar event | rings once, on that date at that time; opening it lands on that occurrence's week |

### A platform with a back button

Android has something iOS does not: system back. In the week view it means "back to the month"; in the month view it is left alone. The back gesture starts the closing transition when it commits. Tying the transition to the finger's progress would look better, but it adds one more cancel path to a transition that already guards against double taps, rotation and an alarm cutting in (a generation counter and a 1.2-second deadline).

Week swipes do not start at the screen edges, which belong to the back gesture. `systemGestureExclusion` could claim them, at the cost of back not working in the week view only.

### One live grid and two pictures, not three grids

A `HorizontalPager` with three week grids is the easy way to page weeks, and it splits scroll position, selection and the zoom anchor three ways. iOS dropped that route for the same reason. There is one live grid; the neighboring weeks are pictures with no gestures and no accessibility nodes. On release the week changes and the week you left becomes the picture on the other side.

One deliberate difference from iOS: a grid that is locked and zoomed does not page. A horizontal drag there is an editing gesture, and a zoom anchor that crosses into another week would leave the grid locked on the wrong one.

### No midnight signal, so a ringing alarm rolls the window

Each occurrence gets a dated alarm, from today through 28 days, nearest first, up to 64 slots: the same numbers as iOS. What differs is **when** that window moves forward. iOS rolls it on launch and at midnight. Android has no midnight signal, so it rolls when the app comes to the foreground, on reboot or a time zone change, and **whenever any alarm rings**.

A daily WorkManager job was not chosen, which leaves one limit: if no alarm rings and the app stays closed for more than 28 days, later occurrences will not ring. Weekly alarms with a date check at ring time lost as well. They cannot express biweekly repeats, end dates or a single changed occurrence, and discarding at ring time lights the screen for nothing.

### A cleanup that never ran for calendars

Found on the emulator: discard a new event with X in the calendar's week view, or move to another week with a block selected, and the bottom buttons stayed in their duplicate / delete shape with nothing selected.

The grid clears the selection of an event that no longer exists, but only "when the grid is drawing the current timetable", a guard that stops an outgoing grid from clearing an incoming grid's selection. A calendar never becomes the current timetable. It enters the grid as a virtual timetable outside the list, so that widgets and alarms keep one meaning of "current document". The guard was always false, the cleanup never ran for calendars, and the unit tests only ever built the grid from a timetable.

The guard now asks "is this grid drawing the document on screen" instead, and the decision is a pure function tested with calendars too.

Two more gaps of the same family turned up, neither written as a guard.

The "Remove alarms from all timetables" row in Settings clears calendar alarms too, but the value that enables the row still counted timetable alarms only. With alarms on calendar events alone, the row was disabled. This one came over from iOS unchanged, so the "does it match iOS" check passed. It matched, and both were wrong. Both apps are fixed.

The other is the grid's change animation. On Android the grid moves from its old state to the new one whenever the event list changes, whatever the cause: removed events fade out, new ones fade in. Changing the calendar's week swaps the whole list under the same document, so the mechanism read it as an edit that deleted everything and added something else. Mid-slide back to today, the leaving week's block was still fading inside a grid that already carried this week's dates. It only showed with animations slowed ten times. Another week is another page, not an edit, so the mechanism is rebuilt when the week changes.

The traps iOS hit above (a stale velocity after a pause read as a flick, a spring completing before it settles, the bottom bar lingering over the month view while closing) have the same causes in Compose, so they were blocked during the port. `VelocityTracker` stops reporting once the finger stops, too.

So far this has been checked on an emulator at phone width and in unit tests. Alarms ringing on their dates on a real device, tablets and unfolded foldables, dark mode, and the case of not opening the app for more than 28 days are still to be checked.

## 2026-11-12 — "This and following" now edits too, by splitting the series at that date

Editing a repeating event now asks the same three questions as deleting. Pick "This and following" and the series splits in two at that date: earlier occurrences stay as they were, and only the ones from that day on change.

| You pick | What happens |
|---|---|
| This event | Only that occurrence changes |
| This and following | The series splits at that date; only the later part changes |
| All events | Every occurrence of that series changes |

The same three appear after the ✓ in the edit sheet and after dragging or resizing a block. Changing the rule itself (days, range, weekly or biweekly) still applies to the whole series without asking.

Two days ago this option was left out on purpose, because after a split "all events" seemed to lose its meaning. But a room or time changing mid-semester is the most common edit a timetable sees, and with only two choices you either fix the remaining weeks one by one or rewrite the weeks that already happened. Apple Calendar and Outlook settled this long ago: once split, the two are unrelated, and "all events" means all of the series you are touching.

Three options lost.

- **No split, one per-occurrence override for each later date.** The save format stays the same, but overrides pile up and a one-off edit can no longer be told apart from "everything after".
- **Link the two halves with a group id.** You could still edit the original series as one, but "all events" would need a second question, and the save format would change.
- **Let the earlier half keep the original id.** See below.

An occurrence's id is derived from the series id and its original date. The block you picked belongs to the later half, so the later half keeps the series id and that block's id never changes: the selection survives, the alarm keeps its slot, and a dragged block does not blink out for a frame after the question. At the first occurrence there is nothing before it to split off, so it behaves like "All events". At the last one the later half becomes a single-day event. Occurrences you had edited or deleted individually go to whichever half their date falls in. Saving with nothing changed does not split.

Undo is one step. The split and the edit are saved together; saving them separately would leave a middle state after one undo, two series with identical contents. One undo merges them back, redo splits again. Dragging several blocks at once splits each series only once, at its earliest picked date.

Writing the tests surfaced two older bugs. With a Wed/Fri series that starts on a Friday, moving Friday to Tuesday for "All events" pulled the start date back three days and created a Wednesday occurrence that never existed. Dates of other weekdays inside the extended margin are now recorded as deleted. And deleting "This and following" at the first occurrence of a Monday series that starts on a Sunday left a single-day event on that Sunday; the series is now removed outright when nothing would remain before the cut.

Unit tests cover the split, undo and the edge cases. The four-button alert, the screen after a drag, and the iPad edit popover have not been checked by eye yet.

## 2026-11-12, midday — the two-year cap on repeat ranges is gone, and the sheet stops counting

A repeating event's end date could be at most two years after its start. That cap is removed: open a series that is running out, move the end date later, and the past occurrences stay where they are.

The cap hurt because it was measured from the start date. A cap measured from today moves as time passes; one measured from the start never does. To carry a two-year-old class into another term you had to split the series with "This and following" so the later half got a fresh two years, or move the start date and lose the past occurrences.

- **Remove the cap** — chosen. It is what Apple and Google Calendar do, and no user needed the range limited.
- **Measure the cap from today** — the smallest change, but you would still have to extend again every two years.
- **Keep it and split to continue** — a split series means "All events" edits only reach one half.

There is still no "never ends" option; an end date is required and the presets stay at 8 weeks, 16 weeks and 1 year.

One more edge turned up. When reading dates from the file, the app rejected anything after 2100-12-31 — a line it had drawn itself to filter out garbage dates. With the length cap gone you could page the calendar to 2101, and a series saved that way would fail to load on the next launch. The first reaction was to make those days untappable. But it is not an OS limit, just our own line, so the line was removed: the upper end is no longer checked.

The cap had been hiding one thing. Occurrences are not stored; dates are derived from the rule (start, end, weekdays, every N weeks). The derivation walked from start to end one day at a time — 732 steps at most, which was fine, but about 27,000 out to 2100, and the edit sheet ran it three times per render.

The first fix was to make it faster: jump week to week and build the selected weekdays directly, so the work scales with occurrences instead of days. But a weekly series on all seven weekdays has as many occurrences as days. So the direction changed: stop counting wherever a count is not needed.

| Place | Before | Now |
|---|---|---|
| Summary line | "Weekly Mon, Wed · range · 16 times" | no count |
| Whether ✓ is enabled | counted everything and checked for zero | only looks for a first occurrence (about 12 weeks at most) |
| Dots on the range calendar | built every date in the range | asks only the 42 visible cells |
| "Stop repeating?" alert | "7 other schedules will be deleted." | "The other schedules will be deleted." |
| 50 events per day limit | checked every occurrence's day on save | limit removed |

Rendering the edit sheet no longer depends on how long the range is. The whole range is still needed when splitting or deleting "this and following" and when applying a style to a series — once per tap, and those use the week-by-week derivation.

Alarms and the watch were not touched; both look at a window near today, not the whole range. Picking an end date past two years on screen, and how a decades-long range feels, have not been checked by eye yet.

## 2026-11-12, evening — on wide screens the calendar splits in half: month beside week, then week beside day

On a landscape iPad or an unfolded iPhone Duo the calendar now splits the screen exactly in half. It opens with the month on the left and that week's grid on the right; the week being shown is tinted in the month, and swiping weeks on the right moves the month along.

![Landscape iPad: month on the left, the week grid on the right, the shown week tinted](/blog/timetable-calendar-plan/split-month-week.png)

Switch to week | day and the grid slides into the left half while the right half shows that single day, one column of the week view. (The first version switched on tapping a date; later that night the switch moved to a menu, see below.) Swipe it to step a day at a time; stepping past Friday moves the week on the left as well. Portrait stays a single pane.

![After tapping a date: week on the left, that day on the right](/blog/timetable-calendar-plan/split-week-day.png)

There is still only one live grid. The grid owns window-wide things (the edit popover anchor, keyboard shortcuts, the lock, the bottom toolbar), so two of them would fight. The day pane is a picture built from the same piece that draws neighbouring weeks during a swipe; you edit on the left and the day follows. The grid keeps its place in the view tree, so it slides from right to left without losing its lock state or scroll.

One trap on the way: the first build stayed split after rotating to portrait. The split decision read the content's own size, but in split mode each pane has a fixed half width, so the content never shrank and the decision never changed. Deciding from the size a `GeometryReader` is offered fixed it. Checked on the iPad simulator only; Duo, Mac and devices are still to do.

## 2026-11-12, night — four pairs, picked from a menu in the top-right corner

Two pairs left half the wide screen underused, and editing still opened a popover on top of a half-width pane. Now there are four pairs (three since the next day — see below), picked from a "Month | Week ⌃⌄" menu in the top-right corner, where Apple Calendar keeps its view menu.

![The menu: Month | Week, Week | Day, Week | Edit, Day | Edit](/blog/timetable-calendar-plan/split-mode-menu.png)

| Pair | Left | Right |
|---|---|---|
| Month \| Week | month; tapping a date moves the week | week grid |
| Week \| Day | week; picking an event moves the day | that day (a picture) |
| Week \| Edit | week | editor for the picked event |
| Day \| Edit | one-day grid | editor for the picked event |

Tapping a date no longer changes the layout. When one tap rearranged the screen, anyone who only wanted to move the week lost the month every time. The pair is a layout choice, not a place you go into, so there is no `‹` in split mode, and the choice survives a relaunch.

**One tap opens the editor.** With the popover, a first tap only selected and a second opened it, because the popover covered the block. The pane covers nothing, so one tap is enough and a second tap shows no popover. The pane is the same screen as the popover (save, delete, scope questions, new events from `+`); one window-wide flag turns the popover off while the pane is on screen.

**The pane has no X or ✓; edits apply as you go.** One undo step is one field: tapped values save at once, the time wheel saves when it stops, title and memo save when typing pauses for about a second or focus leaves. Saving on every keystroke would make undo useless; one step per selected event would undo the title when you only wanted the time back. The questions ✓ used to ask (which occurrences of a repeating event, whether to restyle matching events) are asked once per event and the answer is reused; cancelling drops that change.

![Week | Edit as of Nov 12: no X or ✓ (brought back on Nov 14)](/blog/timetable-calendar-plan/split-week-edit.png)

The pane rebuilds its form when the stored event changes from outside (a drag on the grid, undo). The first version compared the store against the value the form sent, but saving a single occurrence adds fields in the store, so the pane read its own save as an outside change, rebuilt, and forgot the scope it had just been given. It now compares against the value read back after saving, and the answers live in the pane rather than the form.

**Day | Edit uses the live grid, not the picture.** The picture has no toolbar (lock, undo, `+`, Today) and no dragging. Instead the live grid is narrowed to one weekday. Its week swipe is off there, because the neighbour it slides in is the same weekday next week, not tomorrow. You step days by swiping the date strip above it.

Checked on the iPad simulator in landscape only. iPhone Duo, Mac, devices and Arabic are still to do.

## 2026-11-13 — three pairs; portrait shows one of them full screen; timetables get Week | Edit too

The menu now offers three pairs: Month | Week, Week | Edit, Day | Edit. Week | Day is gone — its day pane was a picture you could not edit, and Day | Edit already shows the same day as a live grid. A stored Week | Day choice falls back to Month | Week.

Rotating an iPad to portrait used to drop you into the iPhone layout whatever pair you had picked. Now portrait shows **the left view of the picked pair, full screen**:

| Pair | Landscape | Portrait |
|---|---|---|
| Month \| Week | month and week | month (tap a date for its week, `‹` back) |
| Week \| Edit | week and editor | week |
| Day \| Edit | one-day grid and editor | one-day grid |

The menu stays in portrait and reads "Month · Week · Day"; it is one setting, so choosing Day in portrait gives Day | Edit in landscape. Hiding it would strand a portrait user in Week | Edit with no way back to the month. Editing falls back to the popover. iPhone is unchanged.

Timetables now split too: on a wide landscape screen a timetable is always Week | Edit, with the same split rule and centered divider as the calendar and no menu. One tap on a block opens it in the pane.

Checked on the iPad simulator in both orientations. iPhone Duo, Mac, devices, Arabic and narrow Split View windows are still to do.

## 2026-11-13, afternoon — a week strip above the day view; swipe the grid and the day follows your finger

The day view lost its "Thursday, November 12" title and gained a **row of the week's weekdays and dates**, as in Apple's Calendar. The day you are looking at sits in a filled circle — the accent color for today, the text color for any other day — and an unselected today keeps an accent-colored number. Tap a date to go there.

Swiping changed too. You used to swipe the title to change days; the grid ignored horizontal swipes. Now **the grid slides with your finger and the previous or next day shows beside it.** Past the halfway point the circle in the strip moves first; let go and the new day settles in. Stop short and it springs back; a quick flick is enough. Only visible weekdays count, so a weekdays-only calendar goes from Friday to next Monday, and the strip slides to the new week. Tapping a date, swiping the grid and the Today button all select that day's first event and scroll to it, and Today now jumps to today's date, not just today's week.

No new machinery: the week pager (a UIKit pan, one offset value, commit on release then spring the rest) now takes a unit — a week or a day. Yesterday's reason for disabling swipes in the one-day grid — the neighbor picture was the same weekday next week — goes away once the neighbor is drawn as that date's column.

One trap on the way: in landscape Day | Edit the app froze on the splash screen at 99% CPU, with `sample` showing grid bodies re-evaluating forever. The parent was handing a freshly built closure down through the environment on every render. Closures can't be compared, so SwiftUI treats the environment as changed each time and redraws the grid; something the grid touches redraws the parent, and the loop closes. Portrait never ran that branch, so builds and unit tests stayed green. The fix is a reference box held in `@State` (only its closure is swapped per render), with the shown date passed as a plain comparable value.

Checked on the iPad simulator in landscape. Mid-swipe frames, iPhone Duo, Mac, Arabic and VoiceOver are still to do.

## 2026-11-13, morning — the edit pane's color reaches the top, and the left headers match across pairs

On an unfolded Duo, two things looked off. The edit pane's event color started below the toolbar, leaving a white band at the top, and the left pane's header changed shape between Week | Edit and Day | Edit — the day strip ran from the screen edge with big 34pt circles, and the time axis labels grew larger in the day view.

![iPad landscape timetable split — the edit pane's event color fills up to the toolbar and across the whole pane](/blog/timetable-calendar-plan/split-pane-header-full.png)

The grid painted an opaque navigation bar background, and the pane's header stopped under it. Wide (regular) layouts now hide the bar background and let the document paint what sits under it. Hiding it only while the edit pane was visible applied inconsistently within one run, so it is fixed per layout. The pane's 560pt readable width moved from the whole form to the cards, so the color band spans the full pane on iPad.

The day strip now uses the week header's exact metrics — offset by the time axis, same column width, 13pt weekday, 12pt date, same height and rule — with the filled circle on the shown day as the only difference. A one-column day grid scales its text by the week's column width rather than its own wide column. In Month | Week, the month's weekday letters match the week header's size.

Fixed along the way: moving from a timetable to a calendar in Day | Edit made the edit popover appear next to the pane. Both documents toggled one window-wide "pane is editing" flag, and the leaving view's `onDisappear` ran after the arriving view had switched it on. The flag is now "does any owner hold it", with one owner per view instance.

Checked on the iPad simulator in landscape. iPhone Duo, dark mode and Mac are still to do.

## 2026-11-13, midday — the month view's color bars become title chips, with "+5" on the last line when they don't fit

A day cell in the month view used to show its events as unlabeled color bars, four at most. With the repeat-range and per-day caps gone, days with dozens of events are real. If some days can never show everything, the few that are shown should at least be readable. So each bar is now a **title chip**: the event's color with one line of title.

![The November month view — each day cell stacks colored chips with event titles. The 13th shows three chips and a gray "+5" line; long titles are cut at the chip's edge with no ellipsis](/blog/timetable-calendar-plan/month-title-chips.png)

Three rules:

- A title wider than its chip is **cut at the chip's edge, with no ellipsis.** In a seventh of the screen's width, "…" costs a letter or two of the title. Half a glyph showing is fine.
- The number of lines comes from the **cell's measured height**, not a fixed count. Cell height more than doubles between a six-row month on an iPhone and a five-row month on an iPad.
- When a day doesn't fit, **the last line is a gray "+n".** It takes the last chip's line instead of spilling out of the cell, so "+1" never appears — one leftover event simply gets that line.

Text color follows the same setting as week-view blocks, and chips in out-of-month cells are dimmed. The calendar card on the home screen draws the same cell, so it changed too. The tiny month thumbnail in the title list keeps its color bars; there is no room for letters.

Cutting without an ellipsis is not a one-line setting: give a `Text` a width and SwiftUI adds "…" for you. The chip is an empty frame with only a height; the title is laid over it at its natural width with `fixedSize()`, aligned to the leading edge, and the rounded rectangle clips whatever sticks out. Which edge is leading follows the title's own script, as block titles do.

The month ↔ week transition follows: chips grow into blocks where bars used to. The chip's small title fades as soon as it leaves, so the same words never read twice at two sizes. Events folded into "+n" start from that line, transparent, and grow into their blocks; on the way back they shrink into it.

Adding the chips broke a UI test that nobody touched — it **passed while opening the wrong week.** The day cell carried a date label and an identifier but was never made an accessibility element. On a container that is not an element, an identifier and label apply to each element inside it. With only a date number inside, 42 cells were 42 elements; with titles, the same identifier matched 88, and a test that picked cells by index was off everywhere. Hiding the chips from accessibility did not bring the count down. The cell is now one element (`accessibilityElement(children: .ignore)`) whose value is the first three titles plus "and n more" — better for VoiceOver too, which reads full titles rather than stopping on each clipped chip.

A source check meant to catch exactly this already existed, but its pattern matched only lowercase-and-underscore identifiers and skipped interpolated ones — the kind used on repeated cells and rows, where index-based tests are most exposed. The pattern is wider now.

Checked on the iPhone simulator in Korean, light mode: a six-row month and the transition both ways. iPad, iPhone Duo, Mac, a real device, dark mode, Arabic titles, the largest text size and the home card's chips are still to do. The Android month view still draws bars.

## 2026-11-13, midday — in the edit pane, touch and hold an empty slot and the event is simply there

(Reversed on Nov 14 — new events in the pane are drafts with X and a checkmark again; see the last section.)

The edit pane saves as you edit, with no close or confirm buttons. New events were the exception: double-tapping an empty slot opened a "New Event" form in the pane, and that form alone still had its X and checkmark. On screens that show the pane, touching and holding an empty slot (drag while holding to set the length) now saves the event right away and opens it in the pane for editing, with the cursor in the title field.

![iPad landscape timetable: an untitled block created by touch and hold is selected, and the edit pane on the right waits for a title with no X or checkmark](/blog/timetable-calendar-plan/pane-long-press-create.png)

To back out, use Delete Event at the bottom of the pane, the same button editing uses, or undo once. The toolbar `+` and the right-click "New Event" save the same way. The popover on a portrait iPad and the sheet on iPhone are unchanged: they still open a draft you confirm.

Two alternatives lost. Moving the buttons down (Add and Cancel where Delete sits) puts the save button below the alarm and memo cards, out of sight, and still leaves a form that has to be confirmed inside a pane that otherwise never asks. A single tap that saves immediately turns every stray tap into a real event, and would need a hidden rule to delete untouched ones. Touch and hold was already the start of drag-to-create (0.2 s) and does not happen by accident, so while the pane is visible a tap on empty space only deselects and a double tap creates nothing.

The cost: touch and hold, then walk away, and an untitled event stays. There is no automatic cleanup; delete and undo are enough.

Checked on an iPad simulator in landscape with a timetable. Calendar split pairs, period-based timetables, the unfolded Duo, Mac and real devices are still to do.

## 2026-11-13, midday — drag a block open in the edit pane: the pane follows, and the block stays put

A screen recording from an unfolded Duo showed the timetable's Week | Edit split. With an event open in the right pane, dragging that block on the left and letting go made it **animate back to where it started**. The same recording asked for three more things: let the pane follow the drag, move the title to the top center of the left pane, and pull the pane's content up into the empty strip at the top.

![Mid-drag — the block's time pills and the pane's start and end both read 10:45 and 12:45](/blog/timetable-calendar-plan/split-drag-live.png)

### Why the block jumped back

The pane saves as you edit, and it saves once more when it goes away, so nothing is lost. When the stored event changes from outside (a drag on the grid, an undo), the pane rebuilds its form so a stale draft can't overwrite that change. But the rebuild signal (`onChange`) arrives after one more render, and in that render the old form already received the new event as its input while its `@State` draft still held the old position. When the old form disappeared it compared its draft against that fresh input, saw a difference, and saved the old position.

The fix: compare against the event **as it was when the form opened**, captured once in `@State`. The calendar's edit pane uses the same form and is fixed too. (This covered only drags within one weekday column. A drag to another weekday still snapped back until that night — see "2026-11-13, night" below.) The checklist line for this screen now says "drop, wait two seconds, the block is still there".

![After the drop — the block stays at 11:15–13:15 and the pane agrees](/blog/timetable-calendar-plan/split-drag-dropped.png)

### The pane only displays the drag

While a drag is in progress, the grid publishes the dragged event (only when the pane is visible, only when the 5-minute snap changes) and the pane draws it in the weekday chips and the start and end rows. The form's draft is untouched; swapping the draft would trigger live saving mid-drag.

### Moving the toolbar title without breaking the tap

A layer drawn into the bar row looked right but the navigation bar swallowed its taps, and `.offset` inside the principal item moved only the pixels while the hit area stayed put. What worked was padding the opposite side by twice the shift, computed from layout, so the slot itself grows. Screenshots looked identical in all three attempts; `isHittable` and a real tap told them apart. The edit pane now ignores the top safe area except the status bar (read from the window via UIKit), so its header sits in the toolbar row.

Checked on an iPad simulator in landscape. The Duo, Mac and real devices are still pending.

## 2026-11-13, evening — put a timetable into a calendar, as a copy

Once calendars started owning their own dated events, one thing was missing: there was no way to bring an existing timetable in. Now there are two.

- In a timetable, `…` › Export to Calendar, pick **Calendar in This App** as the destination, then a new calendar or one you already have.
- In a calendar, `…` › **Import Timetable**, and pick a timetable.

Either way you choose a period and which events to include, and the timetable's events land as **weekly repeating events** for that period.

![The Export to Calendar sheet — below the period card and event picker, the destination is "Calendar in This App" and the target is a new calendar](/blog/timetable-calendar-plan/export-in-app-target.png)

![November in the new calendar — title chips on each weekday from the 13th onward](/blog/timetable-calendar-plan/timetable-imported-month.png)

### One more branch on an existing sheet, not a new screen

The export sheet already asked for a period, the events to include, and where to put them (new calendar or existing). Sending to an in-app calendar asks exactly the same things. A dedicated sheet would have duplicated the period card and the checklist and added a near-identical menu row, so the destination menu got one more option instead. Import Timetable opens the same sheet with the receiving calendar fixed.

### After the copy, the two are strangers

The first design at the top of this post had the calendar *point at* timetables, and it was torn out within two days. This time it is a copy from the start: edit the timetable afterwards and the calendar does not change, and vice versa.

| Decision | Value |
|---|---|
| Grouping | Events with the same title, time, color and notes merge into one repeating event across weekdays |
| Alarms | Not copied — they would ring twice |
| New calendar | Inherits the timetable's name, axis type, visible hours and day range |
| Existing calendar | Appended; one undo removes the whole import |
| Over the limit | Nothing is added rather than a partial import |

There is no "update": importing the same timetable twice gives two sets. Verified end to end on the iPhone simulator; iPad, Duo, Mac and real devices are still to do.

## 2026-11-13, night — a drag to another weekday still snapped back; a form the pane replaced no longer saves on its way out

Another recording arrived from the screen fixed at midday. A block open in the edit pane, dragged and dropped, went back to where it started, and follow-up drags sometimes stuck and sometimes returned to an earlier position. The guess that came with it was duplicate event ids, which had once produced exactly this. It wasn't that: there was one event in the save file, and the midday fix had a hole.

![Before — art class dragged from Tuesday to Saturday, after the drop. The pane says Saturday 12:55–14:05 while the block is back in Tuesday's column](/blog/timetable-calendar-plan/pane-drag-cross-day-before.png)

### The reference had two parts and only one was pinned

The form's "was this edited?" reference is the event plus its repeat rule (which weekdays it sits on). Midday pinned the event at open time. The rule was a constant recomputed in `init` from whatever event the form was handed. A vertical drag within one column leaves the rule alone, so it passed; a drag across columns moved the rule's reference to the new weekday and the disappearing form again looked edited. The midday check had only dragged vertically.

The erratic follow-ups came one step later. The pane remembers the last value its form saved, and treats a store change to that value as the form's own save, so it doesn't rebuild. After the old form rewrote the old position, that memory and the store disagreed, and some drags stuck while others reverted.

### What closes the path: a replaced form doesn't save

Three changes:

- The rule part of the reference is captured at open time too (`@State`).
- A form the pane replaced (its `.id` changed) does not save when it disappears. The pane hands the form its revision number; if the number differs at teardown, the form only cancels its pending save. A form that disappears because the user picked another event still saves.
- When an outside change triggers a rebuild, the pane clears its "last value the form saved" memory.

The first alone fixes the recording, but it is the same kind of fix as midday's and reopens the day another input-following part joins the reference. The second closes the path. Checking the store at teardown ("don't save if it isn't what I opened") lost because the form would need its own save log to tell its saves from outside changes, while the pane already knows it did the replacing.

The cost: an edit made in the pane and followed within 0.4 seconds (the save debounce) by a drag of that block on the grid is dropped. The later action wins.

![After — the same drag, after the drop. The block sits where it was dropped on Saturday and matches the pane](/blog/timetable-calendar-plan/pane-drag-cross-day-after.png)

The check drags the block Tuesday → Saturday, back, and across again, reading its frame 0.4, 1.6 and 3.6 seconds after each drop. Before the fix the block was already back in Tuesday's column at 0.4 seconds (363pt from the drop point); after, all three drags stay put at all three times.

### Found while reproducing: unlocking froze the app

On an iPad simulator in landscape, unlocking the grid to reproduce the drag hung the app, every time — not a crash, the main thread never left layout. The cause was the title moved over the left pane at midday. It is a toolbar item that measured where its own leading edge landed and derived its leading padding from that, and the padding was the item's width. On the locked screen this settled in a few passes. Unlocking adds the undo and redo buttons, the toolbar moves its items, and during that move each new width got a different position: the measured value changed 108,686 times in 62 seconds. Why the toolbar places the item differently per width during that move is not something I confirmed.

The fix breaks the loop: the item's width comes from layout values only, and the measured edge decides only how far the title shifts **inside** that fixed width. Across three lock toggles the measurement updated 99 times and stopped, with the title within 0.5pt of the pane's center, right-to-left included. The midday checklist had a line for "unlock, title stays centered" that was never run; every capture ended on the locked screen. Both problems have the same shape: a written check exercised only in its easiest case.

Verified on an iPad simulator in the timetable's Week | Edit split. The calendar splits, the undo path (unit-tested only), the unfolded Duo, Mac and real devices are pending, and the hang was reproduced on this one simulator only.

## 2026-11-13, night — dragging a repeating event no longer asks; a bar under the grid changes the scope

(Reversed on 2026-11-15 — the first drag now always asks; see "pick the scope before you change anything" below.)

Every drag or resize of a repeating event used to raise an alert: this event, this and following, all events, cancel. Nudge a class three times and you answered three times. Now the drop moves **that occurrence only**, and a small scope bar appears above the bottom buttons.

![Right after a drop: a scope bar above the bottom buttons, with "this event only" selected](/blog/timetable-calendar-plan/drag-scope-bar.png)

| You do | What happens |
|---|---|
| Drop a repeating event | Only that occurrence moves; the bar shows "This schedule only" |
| Tap another segment | The drag you just made is re-applied with that scope |
| Drag again without deselecting | It goes in with the scope you picked |
| Deselect, or pick another event | The bar goes away; next time starts from "only" again |
| Undo | One per drag, however many times you changed the scope |

There is no Cancel any more. Undo does that.

**The choice lasts as long as the selection.** Pick "All schedules" once and the following drags keep using it, which is what makes repeated fine-tuning painless. It is forgotten when the selection ends. Remembering it app-wide would let a careless drag a week later move a whole term.

Three alternatives lost. Guessing from the change (weekday moved means one, time changed means all) asks nothing but hides its rule. A "default drag scope" setting cannot fit a choice that differs per situation. A chip next to the selected block, set before dragging, competes with the handles and time pills already there.

Delete and the edit sheet's checkmark still use alerts. The options are the same three everywhere; only how they are asked differs, by how often the action repeats.

**Changing the scope keeps a single undo step.** Tapping another segment calls `undo()` on the drag and saves it again with the new scope in the same pass. `UndoManager` clears the redo stack when a new action registers, so one entry remains. This is only done when the top of the stack is still that drag: the event list is recorded right after the save and compared at tap time. If you undid or edited something in between, the bar is already gone.

**Long labels fall back to one chip.** Three segments fit on an iPhone in Korean, Japanese and Chinese. "This and following schedules" does not, so `ViewThatFits` drops to a chip showing the current scope, with the three options in a menu.

![English: the chip opens a menu with the three scopes and a checkmark on the current one](/blog/timetable-calendar-plan/drag-scope-menu.png)

Checked on the iPhone simulator in Korean and English. The iPad split, the folded Duo, Arabic and dark mode were checked the next day (below). Android still asks with the alert.

## 2026-11-14 — picking "This and following" turned the bar into a chip and pushed it left

Going through the cases left unchecked the day before turned up a bug right away on a Korean iPhone. Tapping **"This and following"** in the three-segment bar replaced it with a single chip stuck to the left, and it never came back. The day before, only "All schedules" had been tapped, and that one was fine.

![Before the fix — after picking "This and following", the bar collapsed into one chip on the left](/blog/timetable-calendar-plan/drag-scope-bar-chip-bug.png)

The bar sits in a `ZStack` inside the grid's `overlay`, and a `ViewThatFits` picks between the segments and the chip. Measuring with `onGeometryChange` showed the chip version was 129pt wide and placed where the segments had started, not centered. `ViewThatFits` was choosing against roughly the segments' own width (about 256pt), not the screen's 370pt. Only the selected segment was semibold, so the row's width changed by a few points per choice; the longest label going bold pushed it over. Fixing only the weight made the chip appear from the start, so the narrow width was the cause and the weight only the trigger. Why the overlay offered that width wasn't pinned down.

The fixes:

- `.frame(maxWidth: .infinity)` on the bar, so it gets the overlay's full width and centers itself. That alone keeps the segments centered for every choice.
- Segment widths are reserved at the bold weight (a hidden bold copy under the real label), so the row no longer shifts when you tap.
- The chip's text was accent blue; a `Menu` label prefers the tint over the inner text color. `.tint(.primary)` matches the segments.

![After the fix — with "This and following" picked, the three segments stay centered](/blog/timetable-calendar-plan/drag-scope-bar-following-fixed.png)

Also checked: "This and following" from the screen (this week stays, later weeks move, one undo restores all of them); the iPad [Week | Edit] and [Day | Edit] splits with the edit pane open while switching scopes; the folded Duo and dark mode; Arabic, which gets the chip because three segments don't fit an iPhone. The quick time sheet only opens from the "Time" pointer menu in a narrow iPad window, which UI tests can't trigger, so that stays a manual step. The lesson: a bar that changes shape gets tapped through every value, and its position is measured, not eyeballed. Still open: the unfolded Duo, Mac, and real devices.

## 2026-11-14 — the edit pane gets its X and checkmark back

(Reversed again on 2026-11-16: the pane has no X or checkmark, and edits save when the selection ends. See the last sections. This one stays as the reasoning of that day.)

For two days the edit pane saved as you typed and a touch and hold saved a new event on the spot. Put next to Apple Calendar on iPad, which keeps an X and a checkmark in the same place, that felt off, so the buttons are back.

The pane now uses the same form as the popover: X, "Edit Event", checkmark. Edits preview on the grid and are saved once when you tap the checkmark (one undo step); X throws them away. Repeating-event scope and the shared-style question are asked at the checkmark. After either button the selection clears and the pane says nothing is selected. New events are drafts again: touch and hold, `+` or a secondary click opens a "New Event" form that the checkmark adds and X discards.

Keeping live saving and only adding buttons lost: a checkmark over edits that are already saved has nothing to confirm. Keeping the event open after the checkmark lost to matching the popover.

### Buttons in the toolbar row didn't respond

The pane's header row used to sit in the navigation bar's row, which was fine for a title. With buttons there, the checkmark hid under the grid toolbar's trailing buttons and X didn't receive taps — the bar takes touches in its row first. The button row now sits just below the bar row, which stays filled with the event color.

Checked on an iPad landscape timetable; the calendar split, scope questions, unfolded Duo and real devices are still to check.

## 2026-11-14, evening — two memos: one for every date, one for that date

A repeating event had one memo field. If it held the room number, there was nowhere to write "quiz this week" without choosing "This event only" and replacing the memo for that occurrence, which hid the room number on that day. The memo is now two fields.

- **Notes for all dates** show on every occurrence.
- **Notes for this date** show on that occurrence only.

Opening an occurrence of a repeating event shows both fields in the edit sheet. New events and one-off events keep a single field.

![The lower part of the edit sheet: a field labelled for all dates, and below it a field labelled with the occurrence's date](/blog/timetable-calendar-plan/date-memo-edit-fields.png)

Everywhere the order is title, notes for all dates, notes for this date: on the grid block and on the card that appears when you tap an event in a locked calendar.

![The info card on a locked calendar: under the title and time, one box for the common notes and one for the date's notes](/blog/timetable-calendar-plan/date-memo-locked-card.png)

### Memos never ask for a scope

Editing a repeating occurrence normally asks "This event only / This and following / All events". Memos skip that question, because the field you typed in already answers it.

| What you edited | Where it goes |
|---|---|
| Notes for all dates | The whole repeating event |
| Notes for this date | That occurrence |
| Title, time, color | The scope picked in the alert |

A save that changed only memos closes without an alert. If the title changed too, the alert appears but applies to the title alone; the common notes still reach every date. The one exception is "This and following", which splits the series at that date, so edited common notes land on the later part only.

### Both show; neither hides the other

The first design let the date's notes replace the common notes on the block, to save space. It was dropped: the room number matters on quiz day too. Blocks still show at most two memo lines, one each when both exist.

### The date's notes follow the occurrence

They are stored per date on the series, not inside the "edited occurrence" record. Stored there, an "All events" edit would overwrite them, and an occurrence with only a note would count as edited when dragging. Moving an occurrence carries its note; splitting a series sends each note to its side; deleting an occurrence or shortening the range removes it, and undo brings it back. Turning repeat off joins the two memos into the single field, common notes first. The widget and the watch join them the same way. Memos saved earlier with "This event only" become that date's notes.

Checked on iPhone only so far; the iPad edit pane, the foldable, and right-to-left languages are still to be looked at.

## 2026-11-15 — month, week and day on iPhone too; timetables get week and day

The month · week · day menu used to live only on wide single-pane screens like an iPad in portrait. On iPhone and a folded Duo a calendar opened on the month and you tapped a date to reach its week. Now the same menu sits at the top right on iPhone, sharing one value with the wide layouts. Month is still the default.

![iPhone calendar month view with a "Month" menu next to Today](/blog/timetable-calendar-plan/iphone-month-menu.png)

Timetables get the menu too, with only Week and Day. A timetable is a repeating week with no dates, so laying it out four times on a month grid tells you nothing new.

The timetable day view reuses the calendar's: one weekday column, a weekday strip on top (no date numbers, the shown day in a filled pill), and swiping the grid or the strip steps through the visible weekdays. The pager keys pages by date, so the timetable borrows this week's date for that weekday — keeping only the weekday would make Friday → Monday slide in backwards.

![iPhone timetable day view: Monday highlighted in the strip, one column filling the screen](/blog/timetable-calendar-plan/iphone-timetable-day.png)

Checked as still screens in the iPhone simulator only; swipes, the folded Duo and devices are next. With the menu, Today and the ⋯ button side by side, long calendar names get truncated in week and day views.

## 2026-11-15 — pick the scope before you change anything

(Taken one step further on 2026-11-16: the question now comes when you select the event, not after the first drag.)

Two days ago a drag stopped asking. The bar was easy to ignore, and that was the problem: a drop quietly landed as "this event only", and someone who meant to move the whole term found out a week later. Now **you always pick the scope — once.**

| You do | What happens |
|---|---|
| Select a repeating event | Nothing is asked |
| First drag or resize of it | After the drop: this event · this and following · all events · cancel. The block waits where you dropped it |
| Cancel | Back where it was, nothing left to undo |
| Drag again while still selected | No question, the scope you picked |
| Open the edit sheet | The scope card at the top already has that scope checked; the checkmark saves without asking |
| Deselect or pick another event | Forgotten; the next drag asks again |

![Right after the drop: the "This is a repeating schedule" alert with three scopes and cancel](/blog/timetable-calendar-plan/scope-first-alert.png)

Starting from the edit sheet works the same way. A repeating event opens with a scope card on top; until you pick a row, title, color, weekdays, times, repeat and alerts are dimmed. Memos stay editable — which memo field you type in already is the scope.

![First open of a repeating event: the scope card with a hint, the rest dimmed](/blog/timetable-calendar-plan/scope-card-locked.png)

![After choosing "All schedules" while dragging: the card has it checked](/blog/timetable-calendar-plan/scope-card-remembered.png)

What lost: keeping the silent default (fast, but wrong commits surface late), asking at the checkmark (it asks "how far?" after you've already edited), and remembering the scope per app or calendar (one careless drag days later moves a whole term).

The memory lives in the per-window selection state, not the grid, so the grid, the iPhone sheet, the iPad popover and the wide-screen edit pane all read the same value. It holds the scope plus the block ids it covers, follows an id when "All schedules" moves the block to another weekday, and is dropped when the selection leaves those blocks. The scope bar under the grid stays, and a scope picked there is remembered too.

Checked on the iPhone simulator end to end; the screen check caught a missing one-line hookup that unit tests passed over. iPad popover, the edit pane, Duo and devices are still to do.

## 2026-11-16 — the pane loses its buttons again; edits save when the selection ends, as one undo step

The X and checkmark are gone from the wide-screen edit pane, but this is not a return to save-as-you-type. Edits in the pane show on the grid as a preview and are saved once, at the moment the selected event loses the selection: a tap on empty space, another event, `+`, a week swipe, going home.

![iPad landscape timetable: a selected block on the left, and an edit pane whose header shows only the title, no X or checkmark](/blog/timetable-calendar-plan/pane-no-buttons.png)

Everything done after selecting is one group. Rename in the pane, drag the block, resize it, change the alert, deselect: one undo takes all of it back. Pressing undo while the event is still selected discards everything since the selection and keeps the selection. Undo does what X used to do.

| You do | What happens |
|---|---|
| Change a value in the pane | The block follows. Not saved yet |
| Drag the block with unsaved edits | No question. The edits are saved first, then the drag goes on |
| Deselect | Everything is saved; one undo restores it all |
| Undo while selected | Everything since the selection is discarded |
| Leave a new-event draft | Created if it has a title, dropped if not |

### Grouping undo by pausing registration

A drag has to be saved on release, because scope handling and group drags all run on saved state. That makes three drags and one form edit four undo steps. Turning off undo registration at each edit path would have meant fifty-odd call sites in the grid alone. Instead the document's `UndoManager` is paused in one place: on selection, keep a copy of the document and call `disableUndoRegistration()`; when the selection ends, call `enableUndoRegistration()` and register a single "restore the copy" action if the document changed.

Two things bit. Calling `undo()` while registration is paused throws away its redo counterpart, so undo and redo close the group first and reopen it after. And "changed" must ignore modification timestamps, because merely selecting a block stamps one to raise its stacking order.

The save itself is owned by the selection state, not by the form disappearing. The form only reports "what I would save now"; the function that changes the selection saves it before changing anything.

### Repeat settings follow the scope too

Changing weekdays, interval or range used to apply to the whole series whatever scope was picked. Now "this event only" locks the repeat controls, "this and following" splits the series at that date and changes only the later part, and "all" changes everything.

## 2026-11-16, evening — a repeating event asks for its scope when you select it

Asking after the first drag left three places that asked about scope, and a drag preview that did not match the answer. Now tapping a repeating event in an unlocked calendar shows "This event only · This and following · All events" at the tap, before it is selected. Pick one and the event is selected with that scope; tap outside and nothing is selected. A touch and hold shows the same menu and does not lift the block.

The scope then applies to everything until the selection ends, including delete and duplicate, which no longer ask again.

Changing the scope mid-selection had three candidates: not allowed, rewrite everything so far with the new scope, or cut there. We cut there. What you did so far keeps its old scope, what you do next uses the new one, and the undo group splits at that point. Rewriting was good for fixing a wrong pick, but hard to predict after several drags and edits.

The pane's save and undo grouping were checked with a finger probe on iPad landscape. The scope menu on calendar screens, touch and hold, the foldable iPhone and Mac have not been seen on screen yet.

(This menu was removed the same afternoon: the block was selected 0.58 seconds after the tap, so selection stopped asking and defaulted to "All events". On 2026-11-26 the question came back for taps only, with a different menu. See the 2026-11-26 afternoon section.)

## 2026-11-16, night — dragging a moved occurrence back to its own weekday kept the time and lost the day

A screen recording came in. A weekly event sits on Tuesday and Wednesday; the Tuesday block is dragged to Monday and a little earlier. Both blocks take the new time, but the dragged one is back on Tuesday. Later in the same recording the same drag works.

"Sometimes, then it stops" sounds like timing, so the release path got read first and nine drag variants were run in the simulator. All passed. It was not timing.

The difference was in the data. An occurrence carries two dates: the **original date** the rule gives it and the date it is **placed** on. Move Monday's occurrence to Tuesday with "This event only" and it has original = Monday, placed = Tuesday. With the same time it draws as one group with Wednesday, indistinguishable from a plain Tue/Wed series.

An "All events" weekday change measures how far the series moved from the original date, so that editing a moved occurrence still moves that weekday of the series. Drag the block sitting on Tuesday to Monday and both the original date and the drop date are Monday. The shift is zero, and the weekday code returns early on zero. The new time is saved; the placed date stays Tuesday.

An earlier fix in the same family put "the occurrence being edited lands where it was dropped" inside the part that only runs for a non-zero shift, and its test dragged to a third weekday. Dragging back to the original weekday is the one direction where the shift is zero, and it was not in the table.

It also explains why it cleared up: moving the block to any other weekday once has a non-zero shift, the earlier fix runs, and the moved occurrence is tidied into a plain one. The next action erased the state that caused the bug.

The fix is one place: when the series weekday is unchanged but the placed date changed, move that occurrence to the drop date. If that is its original date and its content matches the rest, the per-occurrence record is removed.

This is verified by unit test only: the same sequence gives "Tue/Wed, new time" before and "Mon/Wed, new time" after. Whether the recording's data was in exactly this state is not confirmed; the symptom and the way it cleared up both fit.

## 2026-11-17, early morning — the month ↔ week transition jolted on iPad only

A screen recording from an iPad in portrait: tapping a date in month view jolted on the way into the week. Frame by frame, the top bar vanished during the transition while the whole month moved up by the bar's height, then snapped back down at the end. The flying event blocks started and landed a little too low and jumped up when the overlay lifted. iPhone was fine.

The transition is a picture laid over the real screen for half a second. The week header and grid record where they are, and the root lines the picture up with those numbers. To make both sides speak the same coordinates, the root opened a named coordinate space and the inner views measured in it.

On iPad the navigation stack lives *inside* the calendar root (the split layout needs it there); on iPhone it sits outside. A view inside the stack cannot see a name declared outside it, and SwiftUI does not complain — it quietly returns screen coordinates. Logged side by side, the "named" frame equalled the global one to the decimal, and the root sat 32pt (the status bar) below the top of the screen. That was exactly how far the blocks were off.

The vanishing bar was separate: the month picture remembered only its size and was drawn at the root's top. On iPad the month view starts under the bar, so the picture covered the bar and sat one bar-height too high.

The fix: measurements are stored in screen coordinates and the root's screen origin is subtracted when they are read (subtracting on write would pin them to a stale origin after rotation), and the month picture remembers its top edge as well as its size. On an iPad Pro 13 simulator recording the bar stays put and the copy's blocks match the real ones frame for frame; iPhone is unchanged. Not yet checked on a device.

## 2026-11-17, midday — what you select in the week shows in the month, and a selected series survives week changes

On iPad landscape, [Month | Week] shows both side by side, yet selecting an event on the right left the month on the left unmarked. You picked a scope (This event · This and following · All events) without seeing which dates it reached.

Now the month chips get the same selection outline as the grid block — an ink line with a thin ground-colored band inside so it reads on light chips and in dark mode. The scope decides which chips: this event only, the series from that date on, or the whole series.

![All events: every chip of the series is outlined](/blog/timetable-calendar-plan/month-selection-all.png)

![This event only: one chip](/blog/timetable-calendar-plan/month-selection-this-only.png)

Changing weeks used to drop the selection every time. With "This and following" or "All events" you picked the series, not one occurrence, so now swiping, Today, or tapping a date in the month selects the same series' occurrence in the new week (same weekday first) with the same scope.

![Next week: the same weekday's occurrence stays selected](/blog/timetable-calendar-plan/month-selection-next-week.png)

If the new week has no occurrence the scope covers, the grid has no selection, so taps and the toolbar behave as with nothing selected. The month outline stays, and coming back to a week with an occurrence selects it again. "This event only" still clears on week change.

Alternatives we dropped: putting other weeks' occurrences into the selection set (it would become a multi-selection and close the edit pane), keeping an invisible selection in empty weeks (tapping empty space would then deselect), and moving the "and following" start date along as you swipe (going back would lose the selection). The one ordering trap: move the remembered scope to the new occurrence before changing the selection, or the default "All events" overwrites it. Checked on the iPad Pro 13 simulator; iPhone, Duo, Mac and devices are still open.

## 2026-11-17, evening — a sagging thread ties a moved occurrence to where it came from

Move one occurrence of a repeating event with "This event only" and selecting it shows a dashed outline at its original slot. With "All events" two moved occurrences get selected together, and two outlines in the same color cannot tell you which block came from which. Each selected occurrence now draws its own outline, and a thread connects outline and block.

![Monday's block selected with All events: dashed outlines on Tuesday and Thursday, each tied by a sagging green thread to the block that was moved to Friday and Wednesday](/blog/timetable-calendar-plan/thread-selected.png)

The thread is a 14-segment rope, pinned at both ends, with gravity and viscous damping on the middle. Its length is the distance plus a little slack (10% when horizontal, 2% when vertical), and that length follows the distance about 0.45 seconds late. Pull the block away and the rope goes taut and thin, then slowly sags again; bring it closer and it droops, then slowly shortens.

| Situation | Thread |
|---|---|
| Select the block | Spins out from the original slot |
| Drag away | Goes taut, then relaxes; light haptic ticks while pulling |
| Drag closer | Droops, then shortens; no haptics |
| Outline and block touch | No thread |
| Reduce Motion | Static sag, no swing |

![After dragging the series to 12:30: four blocks share the time, and the thread from Tuesday's outline to Friday's block hangs behind Wednesday's block](/blog/timetable-calendar-plan/thread-after-drag.png)

What lost: numbered badges (you have to read and match), highlight-on-tap (needs an action, and tap already deselects), and a spring-following endpoint (the end detaches from the block on fast drags). The rope steps inside the drawing tick, so its end is never a frame behind the block. Mid-drag motion and haptics are not yet checked on a device.

## 2026-11-17, night — the original slot shows faintly before you select anything, and tapping it picks the event

The outline and thread from this evening only appeared once a block was selected, so finding which blocks had been moved meant tapping them one by one. Now every moved occurrence in the week shows a faint dashed outline at its original slot and a faint thread to the block. Selecting one makes only its own pair bold.

![Week view with nothing selected: faint dashed outlines on Tuesday and Thursday at 11:00, each tied by a faint thread to the blocks moved to Friday and Wednesday](/blog/timetable-calendar-plan/home-faint-always.png)

Something always on screen needs a rule for who gets the tap. The rule follows the drawing.

| At that spot | Drawn | Tap |
|---|---|---|
| No other event | Faint outline only | Same as tapping the moved occurrence — select when unlocked, info card when locked (since 2026-11-24 an unlocked tap opens a menu instead; see that section) |
| Another event | The event covers the outline | The event gets it |
| Bold outline of a selected occurrence | Above other blocks | Not a target — deselects, as before |

![Unlocked grid after tapping Tuesday's faint outline: Friday's block is selected and the outline and thread are bold](/blog/timetable-calendar-plan/home-faint-tap-selects.png)

Faint outlines sit under the blocks; threads stay in one layer above them and only change opacity per strand. Threads under the blocks would break behind anything in between. Faint and bold threads in separate layers would each keep their own rope state, so every select and deselect would re-spin the thread from its origin.

The outline check runs after the normal event lookup, not inside it — otherwise drags, hover and the pointer menu would all treat an empty outline as a block. Long-press there still creates a new event. The cost: on iPhone a single tap inside a faint outline no longer creates an event.

Checked on an iPhone simulator, locked and unlocked. A tap where another event overlaps the outline, dark mode, iPad and real devices are still unverified.

## 2026-11-17, late night — a Wednesday nobody deleted was empty; the weekday move was deleting it

A user's Mon / Wed / Fri series was missing its first Wednesday — in the week view, in the month view, and with no outline. The exported file showed two entries in the series' deleted-occurrence list, both Wednesdays right inside the span edges. The user had deleted neither.

Moving all occurrences to another weekday can pull the start date earlier, which brings other weekdays into the series' span. The old code blocked those dates by writing them into the same list a user's deletions go into. It looked right at that moment, but the record lived on and later edits turned it into an unexplained hole.

| Change | Now |
|---|---|
| Extending the span | The other weekdays in between just appear, like Google Calendar |
| What is still blocked | Only dates that would duplicate the adjacent piece of a split series |
| Deleted occurrences | A faint dashed outline at their slot; unlock and tap it (with nothing selected) for an "Undo Delete" menu (at first a single tap restored it) |

![A faint dashed outline where the deleted Monday occurrence was](/blog/timetable-calendar-plan/deleted-trace.png)

![After tapping the outline, the occurrence is back; one undo deletes it again](/blog/timetable-calendar-plan/deleted-restored.png)

Marking auto-written records in their own field would have changed the save format on both platforms; tapping to restore also fixes the records already out there. The tests had only checked the state right after the move. Lesson kept: for "an event vanished", ask for the exported file first.

## 2026-11-18 — the first and last occurrence of a repeating event end in a knotted thread

A repeating event that starts on Wednesday leaves Monday and Tuesday of that week empty. That is correct, but it reads as "where did Monday's event go?". The block now says "it starts here" itself.

![Week view — a short thread in the event color leaves the first block toward earlier days and the last block toward later days, ending in a knot; in the first and last columns it goes up or down instead](/blog/2026-11-09-timetable-calendar-plan/series-edge-knot.png)

- From the **first occurrence** a short thread in the event color sticks out toward earlier days and ends in a knot; from the **last occurrence**, toward later days. Occurrences in between and one-off events have none.
- It is faint until you select the event, then bold — the same grammar as the dashed outline and thread of a moved occurrence.
- With no day column on that side (a start in the first column, an end in the last) the thread goes up or down instead.
- Deleted occurrences do not count, and the sides flip in right-to-left languages.

The first version was a 3pt bar inside the block's edge, and it lasted less than a day. Anything drawn on the block has to fight the block's color: a darkened bar vanished on navy events, and picking black or white by brightness produced a color that was close to, but not the same as, the overlap hatching. The knot is drawn outside the block on the grid's ground, in the event color as is. Month-view chips are left as they are.

## 2026-11-18, night — selecting a repeating event threads its blocks together for the week

> This thread was removed on 2026-11-23. Blocks selected together now show only the selection outline. What follows is the record of adding it; the 2026-11-23 section says why it went.

With knots in place, the next question was whether blocks of the same repeating event could simply be tied together.

![Week view — selecting a Tue/Thu repeating event draws a thin thread in its color from the left edge through both blocks to the right edge](/blog/2026-11-09-timetable-calendar-plan/series-thread-selected.png)

Select an occurrence and that event's blocks in the week are joined by one thread in the event color. On a side where the event continues into another week the thread runs off the grid's edge; on the side of the first or last occurrence the knot stands instead. A running thread means "continues", a knot means "ends here".

Threading every repeating event all the time lost: a Mon/Wed/Fri event crosses the Tue and Thu columns, and a handful of them covers the grid. Only the selected one is threaded. Unlike the sagging, swaying thread of a moved occurrence, this one is a thin fixed curve — the two mean different things, and dragging a series should not pay for per-frame physics. It passes under other events' blocks.

## 2026-11-20 — hold a dragged event at the edge to change weeks; in month view, drag a chip to another date

Dragging could change an event's day and time but never its week. Moving something to next week meant opening the edit form and retyping the date. Two additions close that gap.

**Week view.** Hold a dragged block against the left or right edge of the grid for 0.7 seconds and the week changes under it. The block stays under the finger and is saved where it is dropped. Keep holding and it advances one more week every second. A small chevron beside the block fills its ring while you wait.

![Week view — an event block held at the right edge; a › mark beside it is filling its ring and the date row already shows the next week](/blog/2026-11-09-timetable-calendar-plan/drag-week-edge-dwell.png)

**Month view.** Long-press a date cell for 0.4 seconds and its chip lifts above the finger. Drop it on another date and the event moves there, keeping its time. Holding at the top or bottom edge turns the month.

![Month view — the chip from the 19th floats above the finger, a faint copy stays in place, and the 18th is outlined as the drop target](/blog/2026-11-09-timetable-calendar-plan/month-chip-lifted.png)

### The week swaps in place instead of sliding

Swiping between weeks slides the grid. Doing the same during a drag pushed the dragged block a full page away from the finger, because the one live grid — including the layer that receives touches — moves as a unit. So the week swaps in place, and the chevron and a haptic carry the "you moved" signal.

Nothing about the drag is carried across weeks either. At the moment of the flip the event itself is saved one week over, same weekday and time. A block's identity is "series + original date", so it is still the same block in the new week and the grid simply keeps dragging it. Undo is registered once, on release, against the state before the drag — three weeks crossed is still one undo, and undo follows the event back to its week.

### A repeating event only crosses weeks as a single occurrence

Dragging "all events" of a series into next week means nothing; the series is already there. Only one-off events and occurrences scoped to "this event only" cross. With any other scope the edge shows a toast asking you to switch scope — the app does not change the scope silently.

Month view is different: there is no scope bar, and since new events repeat weekly by default, most chips are occurrences. Blocking them would leave the feature unused. Moving one chip from one day to another points at that day, so only that occurrence moves — and the toast says so.

![Month view — one occurrence moved from the 23rd to the 26th while other weeks are untouched; a toast reads "Moved this schedule only" with Undo](/blog/2026-11-09-timetable-calendar-plan/month-chip-moved-toast.png)

The toast carries Undo because month view has no undo button and no lock. Three things guard against accidents: a longer press than week view's 0.2 seconds, the need to reach another cell, and Undo right there. Asking for scope on drop lost — the post-drag alert was removed four days earlier.

### You don't have to hit the chip

A month chip is about 15pt tall. Pressing anywhere in the cell lifts the chip nearest the finger. Events folded into "+3" cannot be lifted; week view handles those.

One snag: a cell's tap still fires after a long press is released, which would open week view the instant a chip was dropped. The tap that ends a drag is swallowed, and month paging is locked while a chip is held — both through one shared reference, because view state arrives a frame late within the same gesture.

### A moved occurrence leaves a mark in its original week

One gap showed up right after shipping: moving an occurrence to next week left its original slot simply empty, with no way to tell a move from a deletion or where it went.

![Week view — a faint dashed outline and destination date where the Tuesday occurrence used to be, with a sagging thread running from the outline off the right edge](/blog/2026-11-09-timetable-calendar-plan/away-home-trace.png)

The original slot now keeps a faint dashed outline with the destination date inside. A deleted occurrence uses the same outline, so that one line of text is what says "moved, not deleted". Tap the outline and choose "Undo Move" to return the occurrence (this was a long press until 2026-11-24). One-off events leave no mark; the date itself moved.

The first version had only the outline and the date — with no block in that week there seemed nothing to tie a thread to. But a lone outline did not say where it led, so a thread now runs from the outline to the grid edge on the side of the destination week and is cut off there; in the destination week the same thread runs from the block toward the original week. It is the same rope that joins an occurrence moved within a week.

Verified with scripted touches in the simulator. Haptics and feel on a device, the iPad two-pane layout and right-to-left screens are not yet checked.

## 2026-11-21 — dragging changes the pattern; the period gets its own chip

With a repeating event selected as "this and following" or "all events", it was unclear what a drag changed: the **pattern** (weekday, time) or the **period** (from when to when). One word, "scope", covered both, and the period was not visible anywhere in week view.

Now they are separate. A drag only changes the pattern. Selecting a repeating occurrence shows a **period chip** above the scope bar with the start and end dates.

![Week view — a period chip with start and end dates under the selected repeating event, above the scope bar](/blog/2026-11-09-timetable-calendar-plan/period-chip.png)

Tapping the chip opens three actions, anchored on the occurrence you selected:

| Menu | Effect |
|---|---|
| Start from (that day) | earlier occurrences go away |
| End on (that day) | later occurrences go away |
| Choose Dates… | opens the edit sheet at its Repeat card |

![The period chip menu — Choose Dates, End on, Start from](/blog/2026-11-09-timetable-calendar-plan/period-chip-menu.png)

Changing the period never asks for a scope: the period belongs to the whole series. It also keeps the pattern. A biweekly event anchors its "on" weeks to the week of its start date, so moving only the start date by a week would flip every week. The chip aligns the stored start to the first slot on or after the day you picked, so the first occurrence is what you expect.

In the wide landscape month-and-week layout the month pane draws the period too: a thin line along the top edge of each day in the period with a knot at each end. It is display only.

![iPad landscape — the month pane shows the period line with end knots; the week pane shows the same period in its chip](/blog/2026-11-09-timetable-calendar-plan/month-period-band.png)

### Later the same day, half of it came back out

The first version had more: "Choose Dates…" opened its own calendar sheet, and the month pane had start and end fields under the grid that you tapped before tapping a date. Then came the question: is this really better than the edit sheet?

Partly. Seeing the period, and ending a series in two taps, beats the edit sheet. But the separate sheet was the same calendar the edit sheet already has, and the month fields were a mode you had to learn that also shrank the grid.

So the edit sheet is the one place where the period is edited. The chip shows the period and keeps its two shortcuts, and "Choose Dates…" opens the edit sheet scrolled to its Repeat card (disabled for "this event only", where that card is locked).

![Choose Dates opens the edit sheet at the Repeat card — interval, weekdays, start and end dates, calendar](/blog/2026-11-09-timetable-calendar-plan/period-opens-edit.png)

That exposed a mismatch: the chip kept a biweekly event's "on" weeks, while moving the start date in the edit sheet flipped them. The edit sheet now keeps the beat too when only the period changes; change the weekdays or interval as well and the picked start date becomes the new anchor.

What lost: the separate period sheet and the month fields (duplicates of the edit sheet), draggable handles on the month line (they fight the month swipe and chip long-press), dropping "this and following" (a common edit becomes two steps), and a confirmation when shortening (one undo brings it back).

Verified on iPhone and iPad simulators; the edit-sheet change is covered by unit tests only.

## 2026-11-22 — the period chip and the scope bar became one pill

Selecting a repeating occurrence stacked two extra rows above the bottom buttons: the period chip and the three-way scope bar. On an iPhone that hid more than an hour of the grid.

![Before — the period chip and the scope segments stacked in two rows above the buttons](/blog/2026-11-09-timetable-calendar-plan/scope-two-rows.png)

We built three options and screenshotted them on the same event:

- **One pill for scope and period, menu on tap** — chosen.
- **A scope menu in the middle of the bottom toolbar** — hides nothing, but on iPhone the toolbar overflowed and clipped the lock button at the left edge.
- **Keep the three segments, drop the chip** — leaves no home for the two period shortcuts.

![The toolbar option — the toolbar runs past the screen and the lock button is clipped](/blog/2026-11-09-timetable-calendar-plan/scope-toolbar-clipped.png)

The pill shows the current scope and the series period. Tapping it opens a menu: the three scopes next to the pill, the period section above with the same shortcuts the chip had.

![After — a single pill reading "All events · Nov 16, 2026 – Jan 10, 2027"](/blog/2026-11-09-timetable-calendar-plan/scope-pill.png)

![The pill menu — period section on top, scopes below with a check](/blog/2026-11-09-timetable-calendar-plan/scope-pill-menu.png)

The cost is one extra tap to change scope. Selecting an occurrence already defaults to "All events", so scope changes are rare, while the extra row was in the way every time.

One catch showed up right away. The first version dropped the period when it didn't fit, and choosing the longer "This and following events" made it vanish on a Korean iPhone. Now `ViewThatFits` tries the long form, then a numeric form with years ("26. 11. 16. – 27. 1. 10."), and only then drops it. The lesson: tap through every value a control can show, not just the default.

![After choosing "this and following" — the period shortens to the numeric form instead of disappearing](/blog/2026-11-09-timetable-calendar-plan/scope-pill-following.png)

Checked on the iPhone simulator in Korean and German. Arabic, iPad split view, the unfolded Duo, Mac, dark mode and real devices are still to do.

## 2026-11-23 — the thread between repeating blocks is gone; the selection outline already said it

The thread added five days ago has been removed. Select a repeating event and the same event's other blocks in that week get the selection outline, with no line between them.

Monthly and yearly repeats are what broke it. The rule was "unless this is the end of the series, the thread runs off the grid's edge", meaning "it continues into the next week". True for a weekly event. A monthly event has one block in the week and its next occurrence four weeks away, so a single block sent a thread off both edges toward weeks that held nothing.

Two fixes were on the table:

- **Run off the edge only when the adjacent week has an occurrence.** That stops the false claim, but what the remaining thread says is what the outline says.
- **Remove the thread.** It answered "what got selected with this?" Blocks selected together were already drawn with the same outline as the picked block (handles and the time pill stay on the picked one). The outline also shows scope: one block for "This event only", the whole week for "All events". The thread tied the whole series regardless.

We removed it. Of two marks saying the same thing, the thread was the less accurate one. It was also costly to keep: it had been raised a layer so other events would not cut it, given its own spring so its ends would not outrun a dragged block, and drawn into the neighbouring week's picture so it would not break mid-swipe. An outline travels with its block and needs none of that.

What is lost is the "continues into other weeks" signal. The knots on the first and last occurrence stay, so no knot reads as "continues". The sagging thread between a moved occurrence and its original slot also stays; it means "moved from here", which an outline cannot say.

This has been built and unit-tested, not yet checked on screen.

## 2026-11-24 — tapping a dashed outline opens a menu; long-press restore is gone

Move or delete one occurrence of a repeating event with "This event only" and a dashed outline stays at its original slot. Getting it back meant holding that outline for about a second. Nothing on screen said so, and it was the same gesture that creates a new event on an empty slot.

Now a tap on the outline opens a small menu right there.

![Week view: tapping the dashed outline of an occurrence moved to another week shows "Undo Move" and "Select Moved Event"](/blog/timetable-calendar-plan/home-trace-menu.png)

| Tapped slot | Menu |
|---|---|
| Original slot of a moved occurrence | Undo Move · Select Moved Event |
| Slot of a deleted occurrence | Undo Delete |

"Select Moved Event" selects the block that was moved, jumping to its week if it lives in another one.

The first draft also had "Select this repeating event". It was dropped: there is no block at the outline to select, and tapping any other block of the series already does it. A deleted slot has a single item but still goes through the menu, because a restore on one stray tap is exactly what was removed a week ago.

Long-press restore was removed rather than kept alongside. Two ways to do one thing means two things to keep verifying, and one of them stays hidden. Long-pressing an outline now creates an event, like any empty slot.

The outline is still the lowest-priority target: another event on that spot gets the tap, and with something selected the tap only deselects. The menu first reused the system edit menu (`UIEditMenuInteraction`) already used for secondary clicks; on November 27 it became a drawn vertical card (below).

Checked on an iPhone simulator. iPad, dark mode, right-to-left languages and real devices are unverified.

## 2026-11-24, night — an occurrence moved several weeks away: the thread does not cross the weeks in between

An occurrence moved to another week with "This event only" sends a thread from its outline to the edge of the grid, and from the moved block to the opposite edge. One week away or five, it looked the same, and the destination week showed a direction but not where the block came from.

The thread still stops at the edge of the week, and nothing is drawn in the weeks in between. A thread passing through them would be a line with nothing to select, at a height nobody can justify when the two slots sit at different times. Counting knots or varying thickness lost too: you have to count, and past four weeks it stops reading.

| Where | What you see |
|---|---|
| Destination week | A date chip where the thread meets the edge. Tap it to jump to the original week |
| Thread to the adjacent week | Ends in a dot at the edge, as before |
| Thread to a week two or more away | Fades out with no end dot |

![Destination week: the thread from the block runs to a date chip at the left edge](/blog/timetable-calendar-plan/away-origin-chip.png)

![Original week: the thread from the outline of an occurrence moved two weeks ahead fades before the right edge](/blog/timetable-calendar-plan/away-thread-fade.png)

The chip works on a locked grid too, since it only changes the week in view. The original week already had "Select Moved Event" in the outline menu, so that side is unchanged.

Checked on an iPhone simulator with the grid locked. The chip of a selected block, mid-drag, dark mode, iPad, right-to-left languages and real devices are unverified.

## 2026-11-26 — ‹ › on either side of the pill: step to the previous or next occurrence

The pill under the grid says which repeating event is selected. Getting to that event's next occurrence still meant swiping weeks and finding the block again — one swipe for a weekly repeat, several for monthly, yearly or every-other-week ones.

The pill now has a `‹` on its left and a `›` on its right. Tapping one selects the previous or next occurrence of the same series, and switches weeks when that occurrence lives in another one.

![The first occurrence selected — two buttons flank the pill, the left one dimmed because nothing comes before](/blog/2026-11-09-timetable-calendar-plan/occurrence-step-first.png)

![After three taps on the right button — the next week is showing, its Monday occurrence is selected and the pill is still up](/blog/2026-11-09-timetable-calendar-plan/occurrence-step-next-week.png)

What we settled:

- **Order** follows the date the rule generated, so an occurrence moved to another day still comes in its own turn.
- **Deleted occurrences and ones on hidden weekdays** are skipped.
- **The chosen scope travels with you.** Tapping another block is a new selection and sets the scope again (it reset to "All events" when this was written; from the afternoon of the same day a tap asks, see the next section); these buttons move the same selection sideways, and editing occurrences one at a time is the main use.
- **At the ends** of the series the matching button dims and stops responding.

The buttons sit outside the pill. A menu entry would have matched our own earlier note ("add to the pill's menu first"), but stepping is something you do several times in a row. Inside the pill was not an option: the pill is the label of a SwiftUI `Menu`, and buttons inside a menu label do not receive taps. The cost is 96pt of width, so on an iPhone the pill falls to its two-line form more often. The period text never drops.

One implementation detail: occurrences are computed from the rule, and the rule only walks forward. The next occurrence is a short walk from the following day. The previous one is found by widening a window — five weeks back, then fourteen months, then from the series start — instead of walking the whole series.

Checked on the iPhone simulator: stepping within a week, crossing into the next week, coming back, the dimmed button on the first occurrence. Not yet checked: carrying "This event only", moved occurrences, the iPad edit pane, dark mode, right-to-left languages, a real device.

## 2026-11-26, afternoon — tapping a repeating event asks for the scope first, in a menu we drew ourselves

For ten days a tap on a repeating event selected it as "All schedules" without asking. Moving a single occurrence took an extra trip to the pill, and dragging without looking moved the whole series. The request: ask on tap, and outline the tapped event while the question is up.

| You do | What happens |
|---|---|
| Tap a repeating event | The block gets an outline and a menu opens beside it. Pick a scope and the event is selected with it |
| Tap outside the menu | Menu and outline go away. Nothing is selected |
| Tap an occurrence already moved on its own | Selected as "This schedule only", no question |
| Touch and hold | Lifts at once, scope "All schedules" |

![Right after tapping a repeating event: only the tapped block is outlined, and the three scopes are listed beside it](/blog/2026-11-09-timetable-calendar-plan/tap-scope-menu.png)

![A quarter second after choosing "All schedules": every occurrence is selected and the pill is up](/blog/2026-11-09-timetable-calendar-plan/tap-scope-selected.png)

Touch and hold stays unasked. It flows straight into a drag, and a menu would have to cut that drag off.

### Three system menus, none kept

- **`confirmationDialog`** was the version removed ten days ago: its button action runs after the dismiss transition, so the block was selected 0.58 seconds after the tap.
- **`UIEditMenuInteraction`**, already used for the dashed-outline menu. From a finger tap it is the horizontal copy-and-paste strip, and items that do not fit go to the next page. In English one item filled the strip, so a pick-one-of-three menu became a pager. The outline menu has two short items and never showed it.
- **A button menu.** A transparent button over the block, opened with `performPrimaryAction()`. All three items show and the action is immediate, but on iOS 26 the menu grows out of its button and covers it. We moved the anchor below, above and beside the block; the menu landed on the block every time, hiding the outline.

So the menu is a card the grid draws: right of the block, else left, else below or above, kept inside the visible area. It takes no touches. The grid's gesture layer hit-tests the card's frame, and a tap while the menu is up either picks a row or just closes it.

The paging never showed in Korean, where the items are short. System menus change shape between pointer and finger, and again with item length. A new menu gets captured with a finger tap in the longest language.

Checked on an iPhone simulator with a block in the leftmost column. The other screens and VoiceOver were covered the same night (next section).

## 2026-11-26, night — three things the drawn menu left out

The scope menu is a picture, and the gesture layer under it hit-tests its frame. Fingers worked. Running the screens we had skipped showed three paths that are not a finger on the grid.

- **VoiceOver.** Accessibility activation does not go through the hit test, so the picture had nothing to activate. Each row now has a button action, the block's "select" action opens the same menu, focus lands on the first row, and the escape gesture just closes it.
- **Taps outside the grid.** The weekday header sits outside the gesture layer, so tapping it opened the settings sheet with the menu still up. A probe on the folded screen found it when its "outside tap" landed on the header. The header and the time axis now only close the menu.
- **Right-to-left languages.** The grid pins its coordinates left to right, and the card inherited that: Arabic items hugged the left edge. Only the text inside the card follows the app language now.

![Korean: tapping a block in a right-hand column opens the menu on its left](/blog/2026-11-09-timetable-calendar-plan/tap-scope-menu-ko.png)

![Arabic: the menu still sits beside the block and its text is right-aligned](/blog/2026-11-09-timetable-calendar-plan/tap-scope-menu-ar.png)

Checked on iPhone (Korean, German, Arabic, dark), the iPad landscape pane and the folded foldable, tapping left, middle and right columns: the menu never covers the block. VoiceOver wiring is pinned by a test but was not driven by hand; Mac and a real device are still open.

## 2026-11-27 — the thread's end covered the title, so it now lands just inside the block's edge

An occurrence moved with "This schedule only" is tied to the dashed outline of its original slot by a thread. That thread ran from the outline's center to the block's center, which is where the title sits. A thread coming up from an outline lower in the same column crossed half the block and put its end dot on the title.

The block end now sits 7pt inside the edge. The 6pt dot is wholly inside the block, so it still says "this one", and it never reaches the title. The outline end stays centered; an outline has no text to cover.

| Outline is | Thread lands |
|---|---|
| above or below | just inside the facing edge, where the center-to-center line crosses it |
| to the side, higher | inside the top corner of that side |
| to the side, level or lower | inside the bottom corner of that side |
| block too short to hold the dot | center |

![Wednesday and Friday blocks: each thread ends at a dot just inside the top edge, titles untouched](/blog/2026-11-09-timetable-calendar-plan/thread-end-inside-edge.png)

Side arrivals go to a corner because a same-time move to another day brings the thread in at exactly title height, and in a narrow column the title fills the width. Level arrivals take the bottom corner because the thread sags, and a sagging line reads naturally arriving from below.

Three alternatives lost: edge-to-edge at both ends (dropped three days earlier: short threads vanish into the column lines), a dot straddling the border (ambiguous between stacked blocks), and measuring the title to steer around it (the end would wander with font size and line count).

Not yet checked: the jump between corners while dragging a block past its outline's height, dark mode, iPad and a real device.

## 2026-11-27 — switching weeks sent the date chip sliding across the grid

With an occurrence moved to another week, switching weeks made the edge date chip show up as an empty capsule near the middle of the grid and slide to the edge. Blocks and outlines changed instantly; only the chip travelled.

It looked like a bad insertion transition. Measuring the chip in frames of a screen recording said otherwise: it sat on the line between where it stood in the previous week and where it belongs in the new one. It was not appearing, it was moving.

An occurrence keeps its id across weeks, on purpose, so a block dragged past the edge stays under the finger. The chip was identified in `ForEach` by that same id, so the origin week's "12. 9. →" chip and the destination week's "← 12. 5." chip were one view to SwiftUI, and the position spring added a day earlier interpolated between them.

The fix is the identity: occurrence id plus which end it is plus the date it shows. A week change now removes one chip and places another, in place (`.transition(.identity)`). The dictionary of measured chip widths moved to the same key, otherwise the outgoing chip's `onDisappear` clears the width the incoming chip just reported. Within a week the chip still follows its block with the spring.

Every earlier check had stayed inside one week, and both weeks look right in a still. A layer with a position spring now gets a recording of the first 0.3 seconds after a screen change.

## 2026-11-27 — the outline menu is a vertical card too: one menu shape per grid

After the scope menu became a drawn vertical card, the same grid had two menu shapes. Tap a repeating event and a vertical card appears; tap the dashed outline next to it and "Undo Move | Select Moved Event" appears as a horizontal strip.

The outline menu now uses the same card: same width, row height and glass, only the row count differs. Placement follows the same rule — right of the target, else left, below, above.

![Tapping a dashed outline opens a two-row vertical card beside it](/blog/timetable-calendar-plan/trace-menu-card.png)

![The scope menu on a repeating event — the same card with three rows](/blog/timetable-calendar-plan/scope-menu-card-en.png)

### Splitting by role lost

My first recommendation was to keep both: vertical for picking one of several, horizontal for two short actions, since the strip covers less of the grid. It lost on two counts.

- **People see shape before role.** "Choice versus action" is the builder's taxonomy. On screen it is just two different menus alternating in the same place.
- **The strip breaks in long languages.** The pagination that pushed the scope menu off the system menu was waiting in the outline menu as well. A vertical fallback only when the items do not fit would make the shape depend on the language, which is worse.

A two-row card covers a little more of the grid than a strip. We accepted that.

### When the card has to dismiss itself

The system menu closed on any outside touch. A drawn card needs each case spelled out: a tap outside, a tap on the day header or time axis, a long press that creates an event, locking the grid, and the outline itself disappearing after a week change or an undo.

The last one needs care. The value that decides whether the card shows must not read the outline list, because the outline list already reads that value to draw the active outline in ink. So visibility looks only at selection and lock state, and a separate observer on the card watches whether its outline still exists.

The secondary-click menu for pointers stays a system menu; with a pointer it is already a vertical list.

Checked on iPhone in English. Long languages, right-to-left languages, iPad and foldables are still to do.

## 2026-11-28 night — selecting a moved occurrence and changing weeks dropped the selection every time; an hour-old fix caused it

Select an occurrence that was moved to another week, go back to its original week, and the dashed outline there should stay selected; return and the occurrence is selected again. Instead the selection was lost on every week change, by chip or by swipe.

![The original week after arriving with a moved occurrence selected — the dashed outline, thread and date chip stay in black](/blog/timetable-calendar-plan/carry-parked-home-week.png)

### A value added to a trigger also changed for another reason

Earlier that evening we fixed a neighbor bug: select first, then move the occurrence, and the carried selection stayed stale. The carry is recomputed only when an `onChange` input bundle (selection, scope, lock) changes, and moving changes none of them. So we added "is the selected occurrence a moved one" to the bundle.

That value is looked up in **the week on screen**. On the first evaluation after a week change the selection still belongs to the old week, the lookup finds nothing, and the value flips from true to false. The bundle changed, so the carry is recomputed, without an occurrence to read, and returns "nothing to carry", erasing what it held. The week-change handler that runs next has nothing left to continue.

Unmoved occurrences never flip that value, so only moved ones broke, and the unit test from the earlier fix passed.

### Guard the computation, not the trigger

Removing the value and recomputing at each of the four ways to move an occurrence lost; so did reordering the `onChange` handlers, and reading the value from the whole plan (another input changing in the same evaluation reopens the hole). The fix: with a single selection that is not in the week on screen, do not recompute. That only happens right after a week change, and the handler takes over from there.

### The earlier fix shipped without looking at the screen

It was checked by a unit test on the input alone. This time a UI test selects the moved occurrence, goes to the previous week and comes back, and we looked at all three captures. Verified on iPhone by swiping; the chip path, iPad and a real device are still to check.

## 2026-11-28 late night — drag a block while its menu is open, and the menu still remembered the block from before the drag

An occurrence moved as "This schedule only" leaves a dashed outline at its original slot; tapping the outline opens a menu with "Undo move" and "Select moved schedule". With that menu still open, drag or resize the moved block, then tap "Select moved schedule": the block snapped back to where it was before the drag.

The menu held the block **by value**, captured at the tap. A struct copy does not hear about later saves. The menu item passed that copy to the selection routine, which filled its editing snapshot from it, and the grid redrew the old position.

A day earlier this could not happen. As a system menu it blocked other input while open. Then two changes landed together: the menu became a card the grid draws itself, and tapping the outline also selects the moved block. A hand-drawn card blocks nothing and the block is already selected, so it drags right away. We only tested "open, then pick".

The first fix was one line: at the moment of the tap, look the block up again by id. But a block moving under an open menu was odd in itself, so drags and long presses no longer start while the menu is up. An attempted drag just closes the menu, the same as a tap outside the card. Closing the menu and letting the drag continue lost: a tap outside only dismisses, so a drag that goes through would split the grammar. The lookup stays as a guard.

The rule we kept: a custom menu loses what a modal one gives for free, namely nothing else happening while it is open. Decide which gestures to block, and tap each item after each one you leave. A menu should hold an id, not a value. This fix is covered by a unit test only; it has not been checked on screen yet.

## 2026-11-29 — the edge date chip covered a neighbour's title, so it now picks a spot that avoids titles

An occurrence moved to another week leaves a date chip ("← 12. 2.") at the grid's edge. That chip sat on top of the title of whatever event was in the edge column, and not by chance: the chip stood at the mid-height of the vacated slot, titles are centered in their blocks, and other occurrences of the same series share the same time. If one of them was in the edge column, the chip always covered its title.

The chip now picks a spot within the vertical span of the slot (or of the arrived block):

| Order | Spot | When |
|---|---|---|
| 1 | Inside the top | Default — a same-time occurrence has its title in the middle, so the top is free |
| 2 | Inside the bottom | Another event's title sits at the top spot's height |
| 3 | Middle | Top and bottom are both taken |

It avoids the title of every event in the edge column, repeating or one-off. A fixed "always at the top" rule was the first idea, but a one-off event can put its title at any height.

![Two occurrences moved into next week — the two date chips at the left edge stack inside the top of the block and the Drill titles stay readable; the selected block's thread runs from its top corner to the chip](/blog/2026-11-09-timetable-calendar-plan/edge-chip-above-title.png)

### A decoration that chooses its spot tends to flicker

Two days earlier the thread's end was hopping between a block's top and bottom corners on its own, because a rule's boundary sat exactly where its input normally rests. This change adds two more such choices (the chip's spot, and the thread corner that follows from it), so three rules went in with it.

- **The spot is chosen from saved events only.** A block being dragged, or a spring's in-between value, never feeds the decision. During a drag the chip keeps its spot and follows the block; it re-picks once after the drop.
- **Common layouts stay off the boundary.** Back-to-back events touch at exactly the same coordinate. The chip is inset 4pt and needs only 1pt of clearance from a title, so adjacent events always count as "not overlapping".
- **A choice that follows from another is passed along, not re-derived.** A chip at the top means the thread lands on the block's top corner. Deriving that again from heights would put a 52pt-tall block exactly on the old boundary, so the chip's spot hands the corner over as a value.

Avoiding titles live during a drag lost: the chip would jump every time the dragged block crossed a title's edge. Moving the chip into the time-axis gutter lost because the right edge has no gutter, and pushing the title aside lost because titles would shift on every selection.

Checked on an iPhone simulator in both weeks. Motion during a drag, iPad, Arabic and real devices are unverified. A chip pushed down by stacking can still cover a title, and very short events only have room for the middle.

## 2026-11-29 evening — in a period-based calendar the original-slot outline slid off the bottom of the screen

In a period-based calendar, moving one occurrence of a repeating event with "This event only" made the dashed outline of its original slot slide downward and vanish on release. The thread that ties the outline to the block came up from somewhere below the screen. Time-based calendars were fine.

### Two coordinate systems, and one input path skipped the conversion

Period mode keeps two sets of numbers. Storage uses wall-clock time (10:00 is minute 600); the grid draws in virtual minutes, where each period is a 60-minute cell (period 2 starts at 60). The host converts the week's events before handing them to the grid.

The original-slot outline is not in that list. It is computed from the recurrence rule, so the grid asks the store for it directly, and that path never passes the conversion. Minute 600 landed on the virtual axis as-is, several screens down.

The "slide" was a layer hand-off. During the drag, the solid outline comes from the pre-drag block, already in virtual minutes. On release the original-slot layer takes over under the same occurrence id with a wall-clock value, and the position spring animated from the right place to the wrong one.

The compiler cannot see it: both values are the same event type. In time-based mode the conversion is the identity, so the screen is right too.

### One layer missed it, three more copied it

Four layers had the same hole: the slot of an occurrence moved within the week, the slot of one moved to another week, the slot of a deleted occurrence, and neighbouring-week occurrences that slide in while a daily series is dragged. The first one missed it and the later ones were modelled on it.

The fix is a one-line function: an event read from the store for drawing is placed in grid coordinates first. It is applied once, where each list is built, because drawing, hit targets, threads and date chips all read the same lists. The store keeps returning wall-clock values, since the month view and selection logic read them that way.

![A period-based calendar — the dashed outline sits in Tuesday's period 3 cell and the thread runs to the block moved to Friday, with the outline's menu open](/blog/2026-11-09-timetable-calendar-plan/period-outline-in-slot.png)

### Every check had been run on a time-based calendar

The sample data, the automated probes and the manual checklist for calendars were all time-based. So there is now a launch setting that makes the sample calendar period-based, and a probe that taps the Tuesday cell at the height of the unmoved Monday block and expects the outline's menu. It was confirmed to fail on the old code first.

Two rules came out of it. If a view receives converted values but also reads the store itself, those values go through the same conversion. And a new drawing layer gets one capture in a setting where the conversion is not the identity.

Verified on an iPhone simulator for an occurrence moved within the week (outline, thread, menu). The release motion, the other three layers and iPad go through the same function but were not looked at.

## 2026-12-01 — select "All events" and the grid edge now says the selection runs past this week

Selecting a repeating event with "All events" or "This and following" outlines its blocks in the visible week. The screen is one week, though, and nothing showed that last week's and next week's occurrences were selected too. A small black half-capsule now sits at the left and right edge of the grid.

![Week view with a repeating event selected as "All events": black half-capsules pointing outward at both grid edges; the selected block is in the edge column, so both sit just above it at the same height](/blog/2026-11-09-timetable-calendar-plan/reach-mark-both-sides.png)

| Scope | Earlier edge | Later edge |
|---|---|---|
| All events | if occurrences remain in earlier weeks | if occurrences remain in later weeks |
| This and following | none (unless the selection was carried from an earlier week) | if occurrences remain in later weeks |
| This event only | none | none |

![Same week, Tuesday selected as "This and following": Monday has no outline and only the right edge has a mark](/blog/2026-11-09-timetable-calendar-plan/reach-mark-following.png)

The mark stands at the selected block's height and is not tappable. Stepping to the previous or next occurrence is already the job of the `‹` `›` buttons beside the info pill.

### This is not the thread coming back

On 2026-11-23 the thread between repeating blocks was removed, and the "continues into other weeks" signal went with it; no knot was supposed to read as "continues". In use, that answers "does this series continue" but not "how far does my selection reach". With "This and following", earlier weeks are out of scope, yet a knotless block looks the same on both sides.

The thread lost for three reasons, and the mark is built against each. The thread spoke by shape, and for monthly events it flowed toward weeks with no occurrence; the mark is switched on by walking the recurrence rule, skipping deleted occurrences, and it means "there is more that way", not "next week". The thread repeated what the outline said; the mark only speaks about what is outside the week. The thread rode every block; the mark is fixed to the edge and follows the selected block vertically only.

Two other options lost: a mark in the date header row (no overlap, but no visible tie to the event), and dotted tails from each outline toward the edge (three occurrences, three tails, and it looked like the thread).

### The first capture showed the mark covering its own block's handle

The mark tries the block's middle height first, then top, then bottom, avoiding titles in the edge column. When the selected block itself was in the edge column, the mark covered its corner and the end of its resize handle. In that case it now stands just above the block, or just below when there is no room.

That fix exposed another mismatch: only the left mark moved up, so the two marks sat at different heights. Each edge had been choosing its own spot. The height is now chosen once, and when one side has to move, the other moves with it.

Checked on iPhone in Korean. iPad, the folding iPhone, right-to-left languages and period-based calendars are not yet checked.

## History

- 2026-11-09, early morning — calendar phase 1: week assignment, day-only exceptions, month view, virtual timetable.
- 2026-11-09, afternoon — assignment sheet folded to one row per item with drill-in picking; timetables picked with the card/list picker.
- 2026-11-09, evening — date-range assignment, calendar preview with bands and legend, timetable color palette, no blue one level in.
- 2026-11-10 — preview and range pages removed; the calendar sits at the top of the sheet and the range is tapped on it.
- 2026-11-10, evening — assignment model dropped; the calendar holds dated events: weekly/biweekly repeat, two edit scopes, three delete scopes.
- 2026-11-11 — week strip shows year and month only; weeks change by swiping the date row under fixed weekdays. Fixed title and date numbers disagreeing in Islamic-calendar regions.
- 2026-11-11, later — the calendar opens on the month view; tapping a date opens its week, ‹ year-and-month on the strip goes back. Week/month toggle removed, view mode no longer stored.
- 2026-11-11, morning — the date row and the event grid slide together when changing weeks, and swiping the grid works too. The date row is no longer a scroll view (fixes next week's dates leaking under a side toolbar, and a paused release being read as a flick).
- 2026-11-11, midday — month → week lifts the tapped week row into the week header; week → month settles it back. Back returns to the month you entered from (the title's month once you swipe out of it). Fixed a spring completion firing before settle and a bottom toolbar that lingered.
- 2026-11-11, evening — in the month ↔ week transition the color bars grow into their event blocks and shrink back; the real blocks hide meanwhile (derived from the replica's state). The block image is centered in the growing frame.
- 2026-11-11, night — the repeat range calendar is a single month card paged with ‹ › or a swipe; cells and presets jump to their date's month. "Show more months" removed.
- 2026-11-12 — calendar ported to Android: the same `calendars.json`, system back returns to the month, week swiping with one live grid and picture neighbors, the alarm window also rolls when an alarm rings. Fixed a selection cleanup that never ran for calendars, a remove-alarms row that stayed disabled with calendar-only alarms (iOS too), and blocks fading on a week change.
- 2026-11-12 — editing a repeating event offers three scopes too. "This and following" splits the series at that date (the later half keeps the id; one undo merges it back). Fixed a phantom occurrence from moving a weekday and a leftover single-day event from deleting "following" at the first occurrence.
- 2026-11-12, midday — removed the two-year length cap on repeat ranges; the 2100 date ceiling is gone too. The edit sheet no longer counts occurrences (count removed from the summary line and the alert, the 50-per-day limit dropped, dots only for the visible month).
- 2026-11-12, evening — wide landscape screens split in half: month | week, then week | day after tapping a date. The day pane is a picture; one live grid. Fixed a split that survived rotation (it measured its own content).
- 2026-11-12, night — four split pairs picked from a top-right menu only; tapping a date no longer switches to week | day. The edit pane opens on one tap, replaces the popover, and saves as you edit (undo per field, scope and style asked once). Day | Edit narrows the live grid to one column.
- 2026-11-13 — three split pairs (Week | Day and its day picture removed). Portrait shows the picked pair's left view full screen, with the menu reading Month · Week · Day. Timetables split into Week | Edit on wide landscape screens.
- 2026-11-13, afternoon — week strip above the day view (filled circle on the shown day, tap to jump). The grid slides a day at a time with the finger, neighbors visible. Today goes to today's date. Fixed an infinite redraw from a per-render closure in the environment.
- 2026-11-13, morning — edit pane color reaches the top and spans the pane (wide layouts hide the bar background). Day strip, day-grid text scale and the Month | Week weekday letters use the week header's metrics. Fixed the popover appearing beside the pane after switching documents.
- 2026-11-13, midday — month day cells show title chips instead of color bars (titles cut without an ellipsis, line count from the cell's height, a gray "+n" last line on overflow). The month ↔ week transition is chip ↔ block, with folded events leaving from the "+n" line. The day cell is one accessibility element (42 cells had become 88 elements and a UI test tapped the wrong week).
- 2026-11-13, midday — new events in the edit pane: touch and hold an empty slot (or `+`) saves immediately and opens the event in the pane, no draft, no X or checkmark; back out with Delete Event or undo. Double-tap no longer creates while the pane is visible. Popover and iPhone sheet unchanged.
- 2026-11-13, midday — fixed a block dragged from the open edit pane snapping back (the disappearing form compared against its live input). The pane follows a drag. The timetable split's title sits over the left pane (inside the toolbar, still tappable), and the edit pane reaches the toolbar row.
- 2026-11-13, evening — two ways to put a timetable into an in-app calendar: "Calendar in This App" in the export sheet (new or existing calendar) and Import Timetable in the calendar menu. A copy as weekly repeating events; no alarms, no update.
- 2026-11-13, night — fixed a block dragged to another weekday still snapping back (the repeat-rule part of the reference is pinned at open time; a form the pane replaced doesn't save on teardown). Fixed a hang when unlocking in the wide split (the toolbar title item's width comes from layout, not from its own measured position).
- 2026-11-13, night — removed the scope alert after dragging or resizing a repeating event. The drop applies to that occurrence only and a scope bar under the grid changes it; the choice lasts while the selection does, and a scope change stays one undo step. Delete and the edit sheet still ask.
- 2026-11-14 — fixed the scope bar collapsing into a left-aligned chip after picking "This and following" (full overlay width, bold-width segments, chip ink). Checked the iPad split, folded Duo, Arabic, dark mode and "This and following".
- 2026-11-14, afternoon — the edit pane is back to X and checkmark: edits save on the checkmark, X discards, the pane clears afterwards, and new events are drafts again. The button row sits below the toolbar row (in it, the checkmark was covered and X ignored taps).
- 2026-11-14, evening — a repeating event has two memos (all dates, this date), shown in that order on the block and the locked info card. Saving only memos never asks for a scope: common notes reach the whole series (the later part for "This and following"), date notes stay on that occurrence. Older "This event only" memos become date notes.
- 2026-11-15 — month · week · day menu for calendars on iPhone and the folded Duo (same value as wide screens); timetables get week · day (no month), with a weekday strip and one swipeable column.
- 2026-11-15, early — scope comes first: the first drag or resize of a repeating event always asks (cancel restores it), the choice lasts while the event stays selected and is shared by drags, the sheet and the edit pane; the edit sheet unlocks only after picking a scope (memos excepted).
- 2026-11-16 — the edit pane drops X and checkmark again: pane edits save once when the selection ends, and everything done while selected is one undo step (undo registration paused on the document's `UndoManager`, one snapshot on close). Repeat settings follow the picked scope.
- 2026-11-16, evening — a repeating event asks for its scope on selection (tap or touch and hold; tapping outside selects nothing). Delete and duplicate reuse it. Changing scope mid-selection cuts there.
- 2026-11-16, night — fixed: dragging an occurrence that had been moved with "This event only" back to its original weekday under "All events" saved the new time but left it on the moved day (series shift measured from the original date was zero, and the early return skipped the placed date).
- 2026-11-17, early morning — fixed the iPad-only jolt in the month ↔ week transition: the named coordinate space did not reach through the navigation stack inside the root (measurements came back 32pt off in screen space), and the month picture drew over the bar. Measure globally and subtract the root origin on read; draw the month picture from the real month view's top.
- 2026-11-17, midday — month chips outline what is selected in the week, per scope; "This and following" / "All events" selections carry across week changes (same weekday first), with no grid selection in weeks the scope does not reach.
- 2026-11-17, evening — moved occurrences selected together each show their original-slot outline, tied to the block by a sagging rope in the event color: its length trails the distance by 0.45s, so it goes taut and relaxes as you drag. Light haptics while pulling taut; no thread when they touch; static under Reduce Motion.
- 2026-11-17, night — original-slot outlines and threads of moved occurrences are always shown faintly and turn bold on selection; a faint outline is the lowest-priority tap target (taps select that occurrence unless another event is there). Threads stay in one layer and only change opacity.
- 2026-11-17, late night — a first-week Wednesday nobody deleted went missing: the weekday move was writing auto-deletions. Removed them (only an adjacent split piece blocks a date) and deleted occurrences now show a faint outline you can tap to restore.
- 2026-11-18 — a knotted thread end in the event color marks the first and last occurrence of a repeating event (faint, bold when selected; vertical where there is no neighbouring column). The edge bar tried first vanished on dark event colors.
- 2026-11-18, night — selecting a repeating occurrence threads that event's blocks for the week; the thread runs off the edge where the event continues and a knot stands where it ends. Fixed thin curve, selected event only.
- 2026-11-20 — holding a dragged block at the left/right edge for 0.7s changes weeks (one-off events and "this event only" occurrences; one undo; the week swaps in place). In month view a 0.4s press lifts the nearest chip to drop on another date — a repeating occurrence moves alone, with Undo in the toast.
- 2026-11-20, later — an occurrence moved to another week leaves a faint dashed outline with its destination date in the original week; long-press the outline to bring it back.
- 2026-11-20, evening — a thread now runs from the outline of a moved-away occurrence off the edge toward its destination week, and from the moved block back toward its original week.
- 2026-11-21 — dragging a repeating event changes only its pattern. The period shows on a chip above the scope bar with two shortcuts (start from / end on that day, no scope question, biweekly phase kept); "Choose Dates…" opens the edit sheet at its Repeat card (a separate period sheet and month-pane date fields were removed the same day). The wide month-and-week layout draws the period line on the month pane. The edit sheet keeps the beat when only the period changes.
- 2026-11-22 — the period chip row and the scope segment row merged into one pill (scope · period, menu on tap). The toolbar-middle option lost because it clipped the lock button. A numeric period form keeps the period visible next to long scope names.
- 2026-11-23 — removed the thread joining a selected repeating event's blocks. With monthly and yearly repeats a lone block sent the thread off toward empty weeks, and the selection outline on co-selected blocks already shows the same thing, scope included. End knots and the moved-occurrence thread stay.
- 2026-11-24 — tapping an original-slot outline opens a menu (moved: Undo Move · Select Moved Event; deleted: Undo Delete). Long-press restore removed; long-pressing an outline creates an event.
- 2026-11-24, night — the thread of an occurrence moved several weeks away does not cross the weeks in between. The destination week gets a date chip at the thread end (tap to jump), and a thread to a week two or more away fades out instead of ending in a dot.
- 2026-11-26 — `‹` `›` beside the scope pill step to the previous or next occurrence of the same series, switching weeks when needed. The chosen scope carries over; deleted occurrences and hidden weekdays are skipped.
- 2026-11-26, afternoon — tapping a repeating event asks for the scope in a menu beside the block (outline on the tapped block only; a moved occurrence is selected as "This schedule only" unasked; touch and hold does not ask). The edit-menu strip paged its items and a button menu covered the block, so the menu is a drawn card.
- 2026-11-26, night — scope menu follow-up: usable with VoiceOver (row actions; "select" opens the menu), header and time-axis taps only close it, Arabic text alignment. Checked in Korean, German, Arabic, dark, the iPad pane and the folded foldable.
- 2026-11-27 — the thread of a moved occurrence lands just inside the block's edge (the facing edge, or a corner when it arrives from the side) instead of the center, where it covered the title. The outline end stays centered.
- 2026-11-27 — the edge date chip slid across the grid on a week change: it was identified by an occurrence id that survives the change, so its position spring interpolated between the two weeks. The chip is now keyed by id, end and date.
- 2026-11-27 — the dashed-outline menu moved from the horizontal system strip to the same vertical card as the scope menu. Splitting by role (choices vertical, short actions horizontal) lost: alternating shapes, and pagination in long languages.
- 2026-11-28 night — a regression dropped the selection of a moved occurrence on every week change: a value added to an `onChange` input was read from the week on screen and flipped on the change itself, erasing the carried selection. The carry is no longer recomputed when the selected occurrence is not in that week.
- 2026-11-28 late night — with the outline menu open, dragging or resizing the moved block and then tapping "Select moved schedule" snapped it back: the menu held a copy of the block from when it opened. Drags and long presses are blocked while the menu is up, and the action looks the block up by id.
- 2026-11-29 — the edge date chip covered titles in the edge column. It now takes the first of top, bottom, middle that clears every title; the spot is chosen from saved events only (unchanged during a drag) and decides the thread's corner.
- 2026-11-29 evening — in a period-based calendar, moving an occurrence with "This event only" sent its original-slot outline sliding off the bottom, with the thread rising from off screen. The grid draws in virtual minutes but the slot was read from the store in wall-clock time and placed as-is. One function now converts what the grid reads itself (moved, away and deleted slots, neighbouring-week occurrences).
- 2026-12-01 — when a selection made with "All events" or "This and following" also covers occurrences outside the visible week, a mark stands at the grid edge. It restores the "continues" signal dropped with the thread on 11-23, driven by the recurrence rule instead of a drawn line; it stands just above the block when the selected block is in the edge column, and both marks always share one height.
