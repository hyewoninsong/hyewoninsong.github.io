---
title: "Korean phone, English dates — what only showed up when we walked the app"
date: 2026-12-04T10:25:35+09:00
app: "superpdf"
tags: ["devlog", "design", "swiftui"]
summary: "Before release we used SuperPDF the way a first-time reader would, one goal at a time. Eighteen findings; the biggest was a locale bug nobody had seen for months."
---

On a Korean iPhone, SuperPDF now shows book dates in Korean, and tapping an empty area while editing no longer makes your tools vanish. Neither came from reading code. Both came from walking the app as someone who had never opened it.

## Walk goals, not screens

We picked seven things a reader arrives wanting to do — add a first book, underline and recolor, review only the underlines, jump to a known page, listen, tidy the shelf, export — and scripted each as a UI test that takes a screenshot after every action.

| Rule | Why |
|---|---|
| Before looking at a step, write one line: what did the person who just tapped expect? | Without it you describe the screen, and every described screen looks fine |
| A finding must point at the step that shows it | A suspicion from code is only a reason to add a step |
| A fix is done when the step is walked again | New problems appear one step after a fix |
| Recorded decisions are not silently reversed | They go back to the owner with a suggestion |
| Stop on a condition, not a mood | A full round with no new hesitation |

A second reviewer who had never seen the code got only the screenshots and the goals. Half of what it reported was invented; the rest was what we had stopped seeing because we knew why it was there.

## The biggest finding came from a setup mistake

The first walk ran on an English simulator and looked fine. Switching the device to Korean produced this:

- book card date: "Dec 4, 2026 at 12:14 AM", with "AM" wrapped to its own line
- downloaded size: "0 bytes"
- the system overflow button announced as "More"
- default dictation language: English

Every string in the app is hard-coded Korean, but the Xcode project still declared `en` as its development region. iOS picks an app's language from the intersection of the device languages and the languages **the app declares**. With only `en` declared, the app ran in an English locale on Korean phones: `Date.formatted()`, system-drawn button titles, and anything keyed off `Locale.current` followed it. Only our own sentences were Korean.

The fix is two lines in the project file: `developmentRegion` and `knownRegions` set to `ko`. Passing a Korean locale to each formatter would have left system strings and dictation in English.

It went unseen because every development simulator was in English, where this is the correct behavior. The walk script now sets the device language to the market's language first.

One side effect: the overflow button is now named the same as the app's own "More" row inside it, which broke a test helper that tapped by name — and means VoiceOver reads the same name twice. That stays on the list.

## The rest was about ways out and names

- Tapping empty space while editing hid the tool row and the edit button too, leaving no way out. Chrome now hides only while reading.
- The toast said underlines went to "Collect"; the menu only offered "Map only". The menu now uses the toast's word.
- Jumping from the collected list to the source took three taps to return. A "Back to Collect" button now appears for three seconds.
- A highlight opened from search arrives selected, so you can tell which one it was.
- A toggle row responded only on the switch knob. The walk itself was fooled: it tapped the label and the next screenshot was unchanged.

Of eighteen findings, eight would make a reader hesitate. Five are fixed and re-walked; three were earlier decisions with recorded reasons and went back to the owner with suggestions.

## 2026-12-04 — Ten more rounds, one condition at a time

Ten more rounds the same day, now over eleven goals (pen, crop and text boxes; folders; a twenty-page book; view settings). Each round changed one condition, and each condition surfaced a different kind of problem.

| Condition | What it surfaced |
|---|---|
| Dark mode | In vertical scroll the "Night" page tone left pages white; crop scrolled the page instead of dragging |
| Large text | Toast sentences cut off on one line; fixed-width popovers overflowing |
| iPad | The keyboard shrank the book pane, flipping a single page into a tiny two-page spread |
| Small iPhone | The toast's "View" link sat 7pt from the Done button |
| iPad + dark | Body text showed through the bottom tool row while editing in vertical scroll |

None of these would have shown on one light-mode iPhone, however many times it was walked.

### "Night" was checked and the page stayed white

Vertical scroll is drawn by `PDFView`, and the tone is applied when a page draws its tiles. On a tone change the code called `setNeedsDisplay()` on the page layers — which PDFKit ignores for tiles. A log in the draw function counted 21 draws in the original tone after picking Night, and none in Night.

It had only ever worked in light mode by accident: picking Night also switches the screen to a dark appearance, and PDFKit does discard its tiles on an appearance change. With the system already dark, nothing changed and nothing redrew.

The fix takes the same route on purpose: flip `overrideUserInterfaceStyle` to the opposite for one run loop and restore it. Pages draw from the tone, not the appearance, so the only visible effect is fresh tiles — 20 Night draws in the log.

Two habits from this: count calls to the draw function rather than trusting a screen that happened to change, and walk combinations where only one of two linked settings moves.

### A fix that needed fixing

The scrim added under the tool row on iPad stopped at the safe-area line on iPhone, with text reappearing in the home-indicator strip. A view with a fixed height does not grow with `ignoresSafeArea`. Only the final walk on a different device caught it.

### When the walker was wrong

- The test runner restarted once and silently skipped a whole goal; the summary showed ten passes and no failure. Count passes against the list.
- The app remembers the last tool, so one round's last goal changed how the next round's first goal started. Each goal now sets what it depends on and restores what it changed.
- Steps written on a phone failed on iPad where a popover becomes an inline row and a toast becomes a split view.

Forty-six findings over twelve rounds. Of twenty-two that would make a reader hesitate, eighteen are fixed and re-walked, and four touch earlier decisions and went to the owner — including that on books over ten pages the wider page counter pushes Read Aloud into the system overflow menu on a portrait iPhone. The last round ended with nothing new.

## 2026-12-04 — Closing the six deferred decisions

Findings that touched an earlier recorded decision had been left alone with a suggestion attached. Six piled up, and the answers came the same day.

The biggest was the top bar. Every reading control lives there — home, list, page number, view, Read Aloud, search, more — and seven do not fit on a portrait iPhone. iOS folds the overflow into its own menu, and once the page counter grew to "17 / 20", Read Aloud went with it. My options were to shorten the counter or reorder the bar; either way something hides. The reply was one line: can't they all just show?

They can, if the page number leaves the bar. It is now a small pill at the bottom of the page, and tapping it opens the same page popover as before. Six icons remain in the bar and all fit, even on a narrower iPhone. The foldable's vertical bar already showed the page number this way, so this extends an existing shape rather than adding one. With the space freed, iOS squeezed the book title into a one-glyph gap, so the title is blank while reading.

| What was wrong | How it closed |
|---|---|
| Page tools shown on the map-only screen | Only undo and redo remain there |
| Two identical icons side by side in the settings row | A small chevron on the one that goes back up |
| A plain drag in the underline tool turns the page or does nothing | Gesture unchanged; the "press and hold, then drag" hint returns, at most three times per launch |
| A short collected list floats mid-screen on iPad | Lists that fit are pinned to the top |
| A tiny two-page spread in iPad's stacked split | Left as is |

The last one I worked out and dropped: the top pane is wide and short, so a single page is bound by height exactly as the spread is. Same page width, just empty space beside it.

The drag hint first fired only on vertical drags, since horizontal ones turn the page. But the walk dragged along the line of text, as anyone trying to underline would. The direction test went away and the count cap took its place.

## Not yet covered

The foldable and landscape are still unwalked. Dictation and voices need a real device, as does a keyboard that appeared alongside the overflow menu in simulator tests only.

## History

- 2026-12-04 — two rounds over seven goals; development region `ko`; tools stay while editing; Collect naming and return
- 2026-12-04 — ten more rounds: dark, large text, iPad, small iPhone; page tone under system dark; bottom scrim; toast vs. Done button
- 2026-12-04 — six deferred decisions closed: page number pill on portrait iPhone, tools off the map screen, plain-drag hint, short lists pinned to top
