---
title: "New timetables start with the type, and Return creates them"
date: 2026-12-17T09:08:59+09:00
app: "timetable"
tags: ["devlog", "design", "swiftui"]
summary: "The New Timetable sheet now opens with nothing selected. Pick the vertical axis and the name field appears; Return creates the timetable. Tapping outside only lowers the keyboard — and building that showed that a blocked sheet stays silent when you tap its dimmed backdrop."
---

On Oct 5, creating a timetable in SuperTimetable went in one order: pick the vertical axis (by time or by period), then type a name, and Return created the timetable. On Oct 9 that sheet became a name-only alert, and on Nov 15 the alert gave way to four illustrated steps — see the last two sections. The sections in between are kept as they were written.

## The sheet opens with nothing selected

![New Timetable sheet with both axis tiles gray, no name field, and a line under them saying the choice can be changed later](/blog/timetable-new-sheet-kind-first/no-kind-picked.png)

You see two cards and nothing else. No name field, no keyboard, and the confirm button is disabled. Tap a card and the name field unfolds under it with the cursor in place.

![After picking "by time": the tile has a blue border, the line under it describes that axis, and the name field is focused](/blog/timetable-new-sheet-kind-first/kind-picked-name-focused.png)

| You do | What happens |
|---|---|
| Tap a card | The name field appears and the keyboard comes up |
| Type a name, press Return | The timetable is created and the sheet closes |
| Tap outside the field | Only the keyboard goes down; the sheet and your text stay |
| Then tap confirm | The timetable is created |

Leaving the name empty is fine; it becomes "New Timetable", "New Timetable (2)", and so on.

## Six days ago we chose the opposite

The earlier rule preselected the type of the timetable you were looking at, so most people could type a name and be done. We reversed it.

- **Preselecting** is fast, but at the time the axis could not be changed after creation (since October 6 it can, from the Display sheet). One reason still stands: a card that is already blue reads as "decided", not "choose".
- **Showing the name field from the start** raises the keyboard immediately, so people type before they look at the cards.
- **Return only closing the keyboard** makes a one-line form ask for the same confirmation twice.

One exception: a deep link that says "create a period timetable" still opens with that type selected.

## The dimmed backdrop said nothing

There are two "outsides": empty ground inside the sheet, and the dimmed area above it. This is a short, content-height sheet, so a tap on the dimmed area normally dismisses it, taking the half-typed name with it.

The plan was to disable dismissal while the keyboard is up (`interactiveDismissDisabled`) and lower the keyboard when UIKit reports a blocked attempt through `presentationControllerDidAttemptToDismiss`. The app already had that plumbing in two other sheets.

It did not work for taps. Logging the two gestures separately:

| Gesture | Callback |
|---|---|
| Drag the sheet down | Fires |
| Tap the dimmed area | Does not fire |

On a sheet whose dismissal is blocked, a backdrop tap is dropped silently. The callback is tied to the pull-down gesture only. The two existing uses were near-full-height sheets where only the drag had ever been tested.

Backdrop taps are now caught separately: a `UIGestureRecognizer` on the window that never succeeds and only reports where a touch began. If that point is outside the sheet's frame, the keyboard goes down. The frame is measured with `convert(_:to: nil)`, because SwiftUI's `.global` space inside a sheet is relative to the sheet, not the window.

A UI test now performs all three — ground tap, backdrop tap, drag — and checks each time that the keyboard is gone, the sheet is still there, and the typed text survived.

## What is left

On iPad this is a centered form sheet with different sizing rules. The flow runs the same code, but it has not been captured on an iPad screen yet.

## 2026-10-06 — One tile for the same choice on two screens

The axis can now be changed after creation, from the top of the Display sheet. That gave the app two controls for one choice, and they looked different: large cards with a radio button and a caption in the New Timetable sheet, small icon-and-name tiles in the Display sheet.

![The New Timetable sheet before: two tall cards, each with a large icon, a radio button, a name and a two-line caption](/blog/timetable-new-sheet-kind-first/cards-before.png)

The catch is the order. Creating a timetable opens the Display sheet right away, so you met the card you had just tapped again two seconds later in another shape.

Both sheets now use the same view.

![Top of the Display sheet: the same two tiles as the New Timetable sheet, a one-line caption under them, then the day and period cards](/blog/timetable-new-sheet-kind-first/display-sheet-tiles.png)

| | Before | Now |
|---|---|---|
| Icon | 88pt / 44pt | 56pt in both |
| Selection | radio + blue border / blue border | blue icon + blue border |
| Caption | two lines inside the card / none | one line under the pair, for the selected axis |

The caption moved out of the tile for two reasons. Inside a half-width tile the French and Spanish captions wrapped, so tile height changed per language. And the Display sheet, where people come to switch, had no caption at all. Before anything is picked, that line says the choice can be changed later.

Folding the New Timetable sheet into the Display sheet lost: that sheet's point is the live timetable behind it, and before creation there is none to show.

## Shorter tiles put the name field behind the keyboard

Only the tiles changed, yet after picking an axis the lower half of the name field sat behind the keyboard.

The sheet is sized to its measured content. Picking an axis does two things at once: the name field unfolds (88pt taller) and it takes focus, raising the keyboard. Printing the measured value in the sheet title showed the content height had updated (197 → 285), but the sheet had been lifted above the keyboard at its old height.

| Variant | Result |
|---|---|
| Old tall cards (content 316 → 404) | Fine |
| New tiles (197 → 285) | Field covered |
| New tiles + 53pt bottom padding | Fine |
| New tiles + focus 0.05s later | Fine |
| Animation speed, caption transition off | Still covered |

Focus is now given 0.1s after the pick, so the sheet grows first. Why the taller content never hit this is still unexplained; we treat the old layout as lucky, not correct.

The first capture almost got waved through: a fresh simulator shows a typing-tips panel on its first keyboard, and that looked like the cause. Dismissing it and capturing the unchanged code the same way settled it.

## 2026-10-09 — The type sheet is gone: name only, pick the type after

Four days later this flipped again. The `+` button now shows a small alert with one name field, Cancel and Add. It does not ask for the vertical axis. Add creates a by-time timetable and the Display sheet opens right away; if you want periods, you pick that on the tiles at the top of that sheet.

![The Display sheet that opens right after creating a timetable — By Time is selected on the vertical-axis tiles, and tapping By Period switches in place](/blog/timetable-new-sheet-kind-first/display-sheet-after-create.png)

| | Oct 5 | Now |
|---|---|---|
| Tapping `+` | A sheet with two tiles | An alert asking only for a name |
| Vertical axis | Pick it to reveal the name field | Not asked; created by time |
| Want periods | Choose while creating | Choose in the sheet that opens next |

The Oct 6 section already described the problem: creating a timetable opens the Display sheet, which has the same tiles. Back then we made the two look alike. Once they looked alike, what remained was the same question asked twice, two seconds apart.

Type-first rested on "a heavy decision should not hide behind a light input". The weight is gone: the axis can be changed any time, and a fresh, empty timetable has nothing to lose, so switching does not even ask for confirmation.

What lost:

- **Keep the sheet, preselect By Time** — tried on Sep 29 and dropped; the tiles still show up twice.
- **Do not ask for a name either** — fastest, but the Display sheet has no name field, so renaming means a trip to the list.
- **Put the name into the Display sheet** — that sheet also opens from the day header, so the field would always be there.

The store event card for "new period timetable" is still the exception: same alert, created by period.

Eight UI tests used to tap the period tile in the old sheet. Their fixture schedules are seeded only when a timetable is created as a period timetable, so those tests now enter through the same deep link the event card uses.

## 2026-11-15 — The alert is gone: four steps, and calendars take the same path

The name-only alert was fast, and that was the problem. The axis choice lived in a settings sheet that opened right after creation and closed with one tap, so many people never noticed that a period-based timetable existed. Calendars, added since, showed nothing at all after their name alert.

Creating anything now opens one sheet with four steps.

| Step | What it asks |
|---|---|
| 1 | Timetable or calendar — two cards, each with a drawing and a line of explanation |
| 2 | By time or by period — two more illustrated cards |
| 3 | Which days, and which hours (or the period rules) |
| 4 | A name, plus a summary of the choices. The checkmark creates it |

![Step one — two cards under "What would you like to make?". The timetable card shows the same colored blocks repeating across weekdays; the calendar card shows a month of dates with colored marks](/blog/timetable-new-sheet-kind-first/steps-type.png)

![Step two — the By Time card has blocks of uneven length on a 9–12 hour scale; the By Period card has blocks that fit numbered slots exactly](/blog/timetable-new-sheet-kind-first/steps-axis.png)

Every step has a default selected, so three taps on the arrow reach the end. Nothing is forced; the steps only make sure each choice is seen once.

### The name went last

The requested order was name first. It moved to the end for two reasons: the default name depends on the kind ("New Timetable" or "New Calendar"), and a name field on step one raises the keyboard over the very drawings the steps exist to show. The last step does not focus the field on its own, and an empty name falls back to the default.

![Last step — a name field with a placeholder, a four-row summary card, and the checkmark at the top right](/blog/timetable-new-sheet-kind-first/steps-name.png)

### What lost

- **Keeping the alert and adding hints to the settings sheet.** That sheet is opened dozens of times after creation; first-run guidance there is noise every other time.
- **A fifth step for text color.** Missing it at creation costs nothing, and every extra step pushes "Create" further away.
- **Shrunken real screenshots as the art.** Lost at the time: they turn text into specks and need re-rendering per language, so the drawings were schematic. Reversed on 2026-11-26 — scaling the live views instead of baking screenshots removes both problems (below).

The settings sheet no longer opens after creation. Still unverified: iPad, the folding iPhone, dark mode, and how the captions wrap in long-worded languages.

## 2026-11-26 — The diagrams are gone: the cards show the real screens

The cards for kind and axis used schematic drawings — gray bars and digits. They did not look like the screen you get after choosing, so the picture could not answer "what will I see?". Now each card holds the real thing.

![Step one — the timetable card shows the top of a real week grid with day headers, a time axis and titled blocks; the calendar card shows the first three weeks of a month view with dates and title chips; both fade out at the bottom](/blog/timetable-new-sheet-kind-first/art-type.png)

![Step two — the same events in both cards; only the vertical axis differs: clock times versus numbered periods](/blog/timetable-new-sheet-kind-first/art-axis.png)

Eleven days ago shrunken screens lost for two reasons: tiny text and one bake per language. Both came from assuming a baked screenshot.

- **Nothing is baked.** The canvas behind the home timetable card and the calendar card's month view are already views in the app. They get sample data and a 0.62 `scaleEffect`. With no image file, language, dark mode and 12/24-hour time follow on their own.
- **Not the whole screen.** Only the top is visible — day headers and about three hours, or the month title and three weeks — and the bottom faded into the card until December (see below).
- **The sample was already translated.** The sample timetable used for store screenshots has its titles in eighteen languages. It is read in the language the app chose, not the device language; otherwise an unsupported device language gets an English app with untranslated samples.

![Arabic — the same two cards with the time axis on the right and Arabic titles, weekdays and month name](/blog/timetable-new-sheet-kind-first/art-arabic.png)

What lost: more detailed hand drawings (they drift every time the real screen changes), bundled images (18 languages × 2 appearances × 4 pictures, and blind to the time format), and offscreen rendering (blocks the main thread as the sheet appears). Still unverified: dark mode, iPad and the folding iPhone.

## 2026-12-16 — Pictures end on a row, and the last step shows what you are about to make

The four steps stay. We captured each one and fixed what looked off.

![First step: the calendar card ends exactly after the third week with every chip intact, each caption sentence sits on its own line, and the checkmark is next to the title](/blog/timetable-new-sheet-kind-first/type-cards-row-cut.png)

- **No more fade.** It was meant to say "this continues", but it smeared the last row and looked unfinished. Removing it exposed calendar chips cut in half. Months have four to six rows, so a fixed height cuts in a different place each month; the height is now derived from the row count and always ends after the third week.
- **One sentence per line.** The checkmark moved up to the title row so captions get the full width. On iPad the extra line pushed the second card off the sheet, so `ViewThatFits` joins the sentences when there is room.
- **Pressed cards shrink slightly instead of dimming.** The dimmed look was the same one used for cards you cannot pick.

![Name step: above the summary rows, an empty view of the current month drawn with the chosen settings](/blog/timetable-new-sheet-kind-first/name-step-empty-preview.png)

The name step now draws the document with the days and hours you picked. It is empty on purpose: the document opens empty, so sample events would be a lie.

Korean screenshots alone hid one bug. Captured in all eighteen languages, the bottom titles in the timetable picture were cut in half in English, Spanish, and Russian: an event running past noon centers its title right where the picture ends, and only one-line titles squeezed in. The sample events now stop at the visible noon line.

iPad, Mac, a folded iPhone Duo, dark mode, Arabic, and large text have been checked. The unfolded Duo has not.

## History

- 2026-10-05 — Type first, Return creates. Backdrop taps are caught separately.
- 2026-10-06 — One axis tile shared with the Display sheet; fixed the name field hiding behind the keyboard.
- 2026-10-09 — Type sheet replaced by a name alert; created by time, axis picked in the Display sheet.
- 2026-11-15 — Alert replaced by four steps (kind → axis → range → name); calendars share the sheet, and the settings sheet no longer follows creation.
- 2026-11-26 — Kind and axis cards show scaled-down real screens (week grid, month view) instead of diagrams.
- 2026-12-16 — Pictures end on a row instead of fading; the name step previews the document.
