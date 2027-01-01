---
title: "From a scanned score to one you can fix — score items in folders, and notes you tap to edit"
date: 2027-01-01T11:02:18+09:00
app: "superscanner"
tags: ["devlog", "design", "swiftui", "android"]
summary: "Sheet music arrived in the scanner app. A MusicXML file sits beside documents as its own item, opens as an engraved score, and lets you tap a note to change its pitch, length or accidental. Music recognition gets one measure in four wrong on dense piano scores, so the editing screen was built before the converter. 17 pictures."
---

A score flattened by the scanner can now be a **score you can fix**. It sits in a folder beside your documents, opens as engraved sheets, and lets you tap a note to change it. Reading a score out of a photo comes next, and the order is deliberate.

![Home — three score items, each a tile with a note on it](/blog/superscanner-score-editor/home.png)

## Recognition is wrong often enough that editing comes first

We ran open music-recognition programs on eight pages flattened by the app. The best was homr:

| Score | Measures that add up |
|---|---|
| Two simple pages | 80 of 80 |
| Six dense piano pages | 94 of 128 (73%) |

A measure "adds up" when its note lengths sum to the time signature. On dense music one measure in four needs a human, and this number says nothing about wrong pitches. So a Convert button alone would only hand you a draft. We split the work in three — **item and viewer, then editing, then conversion** — and left the riskiest part for last. The first two can be used right away with any MusicXML file.

## A score is its own item, not something hidden inside a scanned page

The first design tucked the score inside the scanned page. We dropped it: once edited, a score goes its own way, and a MusicXML file from elsewhere should open in the same place. Scores sort, search, move and delete like documents.

![The score screen — engraved music on an A4 sheet](/blog/superscanner-score-editor/view.png)

Verovio engraves. We do not show its SVG in a web view. Our C++ turns it into a flat list of lines, glyphs and text, and both apps draw that list natively. Zooming re-draws vectors, so nothing blurs, and each note carries an id and a box, which makes tapping a note nearly free.

![Five times zoom — still sharp](/blog/superscanner-score-editor/zoom.png)

![The same list drawn by Compose on Android](/blog/superscanner-score-editor/android-view.png)

The sheet is fixed at A4 portrait. Reflowing to the phone's width reads better, but every edit would move the note you just fixed. Notes are small on a phone; you zoom.

## You enter editing on purpose

The score is read-only until you tap Edit, so a scroll never changes a note.

![Edit mode — a tool card at the bottom, dimmed until something is picked](/blog/superscanner-score-editor/edit-mode.png)

![A picked note — blue outline, and the card names it](/blog/superscanner-score-editor/note-picked.png)

Four groups of tools: pitch (step, octave), length (whole to 32nd, dot), accidental, and note (insert after, add to chord, turn into a rest, tie). Delete acts at once.

![One step up](/blog/superscanner-score-editor/pitch-up.png)

![A sharp added — the next G in the measure gets its natural by itself](/blog/superscanner-score-editor/sharp.png)

![The note group](/blog/superscanner-score-editor/note-tools.png)

The tap targets are larger than the note heads, and each note of a chord has its own.

![Tap targets in red, one for every note](/blog/superscanner-score-editor/tap-boxes.png)

![One note inside a chord, picked and moved on a dense score](/blog/superscanner-score-editor/chord-note.png)

## The app points at measures that do not add up

Nobody should scan a whole piece for recognition mistakes. A measure whose lengths do not match the time signature gets an orange wash, and it appears and clears as you edit. Edits that break a measure are not blocked: recognised measures start out broken, and being wrong halfway through a fix is normal.

![Changing a quarter to an eighth marks the measure](/blog/superscanner-score-editor/length-beat-mark.png)

## All editing lives in one C++ place and edits the MusicXML text itself

- **Verovio's editing plus export back to MusicXML** lost: we could not tell what the round trip drops. One trial turned 27,570 bytes into 38,091.
- **Each app editing in Swift and Kotlin** lost: two copies of the rules drift.
- **Our C++ editing the MusicXML text directly** won. It touches notes, pitch, length, dots, accidentals and ties, and leaves everything else byte for byte.

The apps send only an id and an operation. Undo lives in C++, 100 steps. There is no Save button; each edit is written, and the imported file is kept as a copy.

![After quitting and reopening — the edits are there](/blog/superscanner-score-editor/after-relaunch.png)

![Dark mode — the paper stays white](/blog/superscanner-score-editor/dark.png)

On the Android emulator the score redraws 0.1 to 0.15 seconds after a tap, though every edit re-engraves the whole piece.

## Four things that went wrong

**Music signs inside text were empty boxes** — the note in a tempo mark, the flat in a chord name. The engraver emits them as letters of a music font and we drew all text in the system font. Text is now a row of runs, each with its font, and both apps carry the music font.

![Fixed: the flat and the tempo note](/blog/superscanner-score-editor/text-signs-mac.png)

![The same on iPhone](/blog/superscanner-score-editor/text-signs.png)

**The build stopped on Android only.** The engraver's XML reader used a standard number-parsing function the Android toolchain lacks. We had only built for Mac and iPhone before piling code on top. One build flag turned that path off, and a new dependency is now built once on every platform first.

**Usable tools looked switched off.** On iPhone the note pictures in the length group were pale grey while the system icons beside them were black. The shapes now get their colour directly; and the live screen confirms it (picture in the conversion section below).

![Only the picked quarter note is clear](/blog/superscanner-score-editor/pale-tools.png)

**The tie icon was a face.** Two note heads over a curve read as eyes and a smile. Stems fixed it. No test caught this; looking at the emulator did.

## 2027-01-01 — Conversion landed: tap it on a document and the phone makes the score

A document's share menu now ends with Convert to MusicXML. Pick a folder, watch the progress, and the score opens straight in edit mode. No server; everything runs on the phone.

![Convert sits at the bottom of the share menu](/blog/superscanner-score-editor/convert-menu.png)

![Progress names the current stage and offers Cancel](/blog/superscanner-score-editor/convert-progress.png)

![A photographed Chopin page opened in edit mode after 13.6 s, with two measures flagged in orange](/blog/superscanner-score-editor/convert-result.png)

![A simple page on Android, about 14 s](/blog/superscanner-score-editor/convert-android.png)

Those times are from the simulator and emulator on a Mac. A real phone has not been measured yet.

### The port matches the original byte for byte

The bar for porting homr's Python to C++ was "stop if it reads worse". Close was not enough, so each stage's output was dumped from Python and compared. On eight sample pages the intermediate images match to the pixel and the final MusicXML to the byte.

What stood in the way was mostly this kind of thing:

- **Multiply-add fuses.** On arm64 the compiler turns `a*b+c` into one instruction; the last digit changed and staff coordinates moved by a pixel. Fusing is off for the whole module.
- **Python's rounding is not C's.** `round` is banker's rounding and `//` floors. We wrote both by name.

The match is **proven on the Mac only**. The iPhone simulator matched on two pages; Android was only seen running end to end.

### It reads a fresh grey picture, not the saved one

Even for a document saved in black and white, recognition re-corrects the original in grey. Feeding the saved JPEG dropped one page from 13 to 6 correct measures out of 20; JPEG was the only difference.

### Devices short on memory are refused up front

Reading peaks above 800 MB. Refusing before starting beats dying halfway. Today that means 5 GB of RAM on Android; the line will be redrawn after measuring real phones.

### The pale tool buttons are fixed

The check promised above: the length tools now draw in the same dark ink as the arrows. Darkest pixel went from 184 to 0.

![The length group, all readable now](/blog/superscanner-score-editor/tools-dark.png)

### A photo of grass became a score

A text-only document is refused correctly. A landscape of grass, picked by mistake, became a score of one note and a few rests. Not fixed yet; a "too little was read" rule is next.

![The "score" that came out of a photo of grass](/blog/superscanner-score-editor/grass-score.png)

## What is left

It does not go to the stores yet. The ported recognition code must be published under homr's licence (AGPL-3.0) and the app must carry that address. Real-phone time and memory still need measuring. The models add about 145 MB to the app.

## History

- 2027-01-01 — score items, the score screen, editing notes
- 2027-01-01 — on-device conversion, byte-for-byte check of the port, pale tool buttons confirmed fixed
