---
title: "Ten rules for a good screen, then 370 screenshots of our own app"
date: 2026-12-30T16:05:00+09:00
app: "hyewonpiano"
tags: ["devlog", "design", "swiftui", "android"]
summary: "We wrote down ten rules for a good screen, then used a piano academy's app (web, iOS, Android) from sign-up to the last tab as a teacher, a parent and a student. A new parent got stuck on an empty screen, saving a lesson looked like nothing happened, and a half-written note vanished on one swipe. Nine fixes, a month calendar, five before-and-after pictures."
---

A parent who has just signed up now sees "no child linked yet" and a button that takes them to linking. A teacher who saves a lesson gets a sentence — "4 lessons added" — and the new lesson is on screen. Small things, all found in one pass, because every screen had been checked when it was built and the app as a whole never had.

## Without a ruler, "awkward" is an opinion

The rules came first:

| | Rule | What breaking it looks like |
|---|---|---|
| 1 | The first screen answers the person's question | A teacher opens the schedule on Wednesday and gets Monday |
| 2 | Every action leaves a trace | Save, and the screen looks the same |
| 3 | The next step is on the screen | An empty list that only says "nothing" |
| 4 | Nothing has to be guessed | Unnamed icons, field names that vanish once typed in |
| 5 | A mistake is cheap | One tap throws away what you wrote |
| 6 | An error is said where it happened | A greyed button, red text at the far end |
| 7 | Readable and hittable | Under 16px, under 4.5:1, under 44pt |
| 8 | Same word, same place | "Edit" here, "Change" there |
| 9 | The platform's manners | Back does nothing |
| 10 | Waiting and state are shown | Uploading, or stuck? |

Then we walked the app as each kind of user, one screenshot per step: 130 on the web, 128 on iOS, 112 on Android. The one trick: before looking at a screenshot, write one line about what the person expected. The finding is the gap between that line and the picture.

Twenty-two findings. Nothing crashed; half were "you can finish, but you hesitate".

## An empty screen should say what fills it

![A new parent's schedule. Left: one line saying there are no lessons. Middle and right: why, and a button to link a child](/blog/hyewonpiano-ui-ten-rules-walk/empty-next-step.png)

A new parent saw "no lessons" and "no notes", and nothing about linking a child — the field for that was at the bottom of the fourth tab. Empty lists are now two sentences: what is empty, and what to do about it.

## Say it was saved, and show where it went

![Right after saving. Left: no sign of it. Middle: the sentence and the new lesson outlined. Right: the same on Android](/blog/hyewonpiano-ui-ten-rules-walk/saved-trace.png)

Saving a four-week repeat closed the form onto the top of the week; the new lesson was below the fold. Now a 2.5-second sentence follows every save, delete and send, and the schedule scrolls to the lesson. A sentence alone lost: if it says "added" and you cannot see it, you stop believing the sentence.

## Ask before discarding; say what is missing where the button is

![Left: "choose who receives it" right above Send. Middle and right: the question before a draft is closed](/blog/hyewonpiano-ui-ten-rules-walk/errors-and-draft.png)

A touched form asks before it closes — by the close button, a tap outside, Esc, back, or a swipe down. All of them, because a draft leaks through whichever one you forget. And buttons are no longer greyed without a reason: press, and the sentence appears right above.

## A month for "which days", a week for "who is next"

![Month view on web, iOS and Android: a Monday-first grid with a dot per lesson, and the chosen day's lessons below](/blog/hyewonpiano-ui-ten-rules-walk/month-calendar.png)

The owner asked for a calendar mid-walk. Each day shows a dot per lesson, up to three; tap a day and its lessons appear below in the same rows as the week list. Lesson titles inside the cells lost: at 390px they were 9px tall.

![Week list. Left: starts on Monday. Right: today on top, past days dimmed](/blog/hyewonpiano-ui-ten-rules-walk/opens-on-today.png)

The week list now opens on today. Past days are dimmed, not hidden — a teacher still comes back to fix Monday's record.

## Where it stands

Nine fixes, one pull request each, every one landing on web, iOS and Android together, with the sentences written once and copied to all three. Three findings were closed unfixed because the messaging feature they sat in was removed the same day — worth checking before polishing a screen. Still unwalked: large text, tablets, screen readers, and a day with no lessons.
