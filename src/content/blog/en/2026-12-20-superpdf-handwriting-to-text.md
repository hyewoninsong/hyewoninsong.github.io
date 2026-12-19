---
title: "Handwriting turns into type as you write — and the OCR model read it worst"
date: 2026-12-20T03:12:00+09:00
app: "superpdf"
tags: ["devlog", "swiftui"]
summary: "The pen tool got one toggle. With it on, what you write on a page becomes typed text in the same spot a few seconds later. A local model on the Mac reads it when reachable; otherwise the device does. The model built for reading text in photos returned one word out of three."
---

A note written in the margin with a pen is a picture. You can't search it, and it shows up in your collected notes as a scrap of ink. Now, with the text button in the pen settings row turned on, handwriting becomes typed text in the same place a few seconds after you write it.

You don't stop writing. While the previous line is being converted, you write the next one.

## The hand never waits

Handwriting in this app is saved in groups: lift the pen for 1.5 seconds and the strokes so far become one mark on the page. Conversion happens after that.

| Moment | What happens |
|---|---|
| The group closes | Ink lands on the page, exactly as before |
| In the background | The ink is drawn as black on white and read |
| It was read | The ink is swapped for text in the same spot, in the ink's color |
| It wasn't | Nothing. It stays handwriting |

Requests queue up one at a time, even if five groups pile up. The local model handles one request at a time and is shared with another app on the same Mac.

## Swap the contents, don't delete and recreate

Deleting the ink and inserting a new text box is less code. Two things ruled it out.

Every mark on a page has a node in the mind map. Delete and recreate, and the node loses its place. Swapping the mark's kind and contents keeps the node where it was — an image node becomes a text node.

And undo. Models get things wrong, and undo is the only way back to your handwriting, so it has to take exactly one step.

The answer isn't trusted blindly either. Code checks whether the text could have come from that ink: too many characters for the ink's width, or more lines than strokes, and it's thrown away. That keeps an arrow from becoming a sentence.

## The OCR model was the worst reader

Two models were already running on the Mac under Ollama: a large text model and a small one made for reading text in photos. Reading handwriting sounded like the small one's job. It reads a full exam page well in 6–8 seconds.

Unit tests all passed. In the simulator, a hand-drawn "H" never changed. No error — the model answered in half a second with nothing.

So the same images went to three readers directly.

| Written | On-device | OCR model | Text model |
|---|---|---|---|
| 오늘 회의 3시 | correct | 31 | correct |
| check page 12 | checke page 12 | page 12 | correct |
| two lines of Korean | correct | garbled | correct |
| H (three straight strokes) | nothing | nothing | H |

The OCR model dropped words and invented characters. Scaling the image up or centering it on a large white canvas didn't help. It learned from whole document pages; a tight crop of a few characters is a shape it has never seen.

The large text model, which also accepts images, got all four in about a second. Its answer is constrained to a `{"text": …}` schema.

The miss was simple: the model was picked by its name. Tests use a fake recognizer, so they pass whatever the model says. Sending the feature's real input to the server once, before wiring anything, would have shown this in five minutes.

## No Mac, no problem

The large model only runs on the Mac, and the pen lives on the iPad. So there are two engines: if our server is reachable, the model behind it reads; if not, on-device recognition does. The address is fixed in the app — an address field in settings was there at first and then removed, because there is one server and nobody using the app needs to know where it is.

The model server itself is not on the internet. It has no authentication, so anyone could run, pull or delete models. A small relay on the Mac is exposed instead, and it accepts one job: a picture of handwriting in, the text out. Model and prompt are fixed on the server, size and rate are capped, and a backlog is turned away at once — the app then reads that group on device. Pictures and text are not kept. An unreachable server isn't asked again for a minute, and if it's busy for more than 30 seconds, the device reads that one group.

## What's left

The accuracy table used handwriting fonts, not a real pen. The server path was checked on the simulator only, not on a real iPad. And with the feature on, pictures of handwriting leave the device — so it is off by default, and the settings screen says so.
