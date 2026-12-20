---
title: "Handwriting turns into type as you write — and the better model was taken back out"
date: 2026-12-20T17:44:00+09:00
app: "superpdf"
tags: ["devlog", "swiftui"]
summary: "The pen tool got one toggle. With it on, what you write on a page becomes typed text in the same spot a few seconds later. The device does the reading. A model on the Mac read slightly better, but the price was sending handwriting off the device, so it was removed."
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

Reading queues up one group at a time, even if five pile up, so text appears in the order you wrote it.

## Swap the contents, don't delete and recreate

Deleting the ink and inserting a new text box is less code. Two things ruled it out.

Every mark on a page has a node in the mind map. Delete and recreate, and the node loses its place. Swapping the mark's kind and contents keeps the node where it was — an image node becomes a text node.

And undo. Recognition gets things wrong, and undo is the only way back to your handwriting, so it has to take exactly one step.

The answer isn't trusted blindly either. Code checks whether the text could have come from that ink: too many characters for the ink's width, or more lines than strokes, and it's thrown away. That keeps an arrow from becoming a sentence.

## The OCR model was the worst reader

The first plan was to have a model on the Mac do the reading, not the device. Two models were already running there under Ollama: a large text model and a small one made for reading text in photos. Reading handwriting sounded like the small one's job. It reads a full exam page well in 6–8 seconds.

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

## The better reader was removed

By the table, the large text model should do the reading, so that is what was built. It only runs on the Mac and the pen lives on the iPad, so a fixed address was set up with a small relay on the Mac. The model server itself was never put on the internet — it has no authentication, so anyone could run, pull or delete models. The relay accepted one job: a picture of handwriting in, the text out. The app in the simulator converted handwriting through that address in 1.6 seconds.

Then it came out. Look at the table again: the device got every Korean sentence right. The gap is one letter in an English line and a single-letter group. The price of that gap:

- With the feature on, pictures of your handwriting leave the device.
- The Mac and its tunnel have to be up. When they are not, the device reads anyway.
- A public address has to be defended, and a key shipped inside an app is not a secret.
- The large model wavered too: the same "H" was read correctly once and wrongly once.

Four samples do not justify that. Reading now happens on the device only. Handwriting never leaves it, and there is no server and no setting.

## What's left

The accuracy table used handwriting fonts, not a real pen. A few dozen samples of real pen writing through both readers would show whether the gap is worth a server. Until then, a group with a single letter may stay as handwriting.

## 2026-12-20 — Writing you resume joins the text box before it

Groups close on time alone, so pausing two seconds in the middle of a sentence split it into two text boxes, and two nodes in the map. Now, when a newly read group sits where a continuation would, it is appended to the previous text box instead of becoming its own.

Position decides, measured in line heights.

| Where the new ink starts | How it joins |
|---|---|
| Same line, within 0.35 line heights of the previous ink | No space |
| Same line, within 2 line heights | With a space |
| The line right below, near the left edge of the text | On a new line |
| Anywhere else | Its own text box |

After a two-line group, the distance is measured from the end of the last line, not the longer one above. Ink more than three times larger or smaller is treated as something else. The box keeps its top-left corner and grows; the resumed ink and its node go away. Undo is still one step: the box gets its old text back and the continuation returns as handwriting.

Three alternatives lost. A longer closing delay makes conversion slower and still splits on a longer pause. Re-reading the combined ink would help single letters, but the ink is discarded on conversion, so the storage format would have to keep it. Joining any nearby text box would erase boundaries the user made — only boxes converted from handwriting in this sitting, and untouched since, are candidates.

The three thresholds were checked with straight strokes, not real pen writing. If spacing comes out wrong, 0.35 is the first to tune.

## History

- 2026-12-20 — Handwriting to text; the Mac model was added, then removed for on-device reading.
- 2026-12-20 — Resumed writing joins the previous text box.
