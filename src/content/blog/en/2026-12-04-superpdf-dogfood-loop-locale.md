---
title: "Korean phone, English dates — what only showed up when we walked the app"
date: 2026-12-04T00:39:18+09:00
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

## Not yet covered

One portrait iPhone only. Dark mode, large text, the foldable and iPad each need the same seven walks, and dictation and voices need a real device.

## History

- 2026-12-04 — two rounds over seven goals; development region `ko`; tools stay while editing; Collect naming and return
