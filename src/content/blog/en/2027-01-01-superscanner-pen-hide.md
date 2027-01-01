---
title: "Hiding coloured-pen notes on a score, and erasing the fingers in the photo — black print is not grey"
date: 2027-01-01T19:00:49+09:00
app: "superscanner"
tags: ["devlog", "image-processing", "design"]
summary: "A scanned score kept every lesson note written on it. The result screen now has a Pen step that hides or shows whatever was written in a coloured pen, and fingers holding the page are erased on their own. The first rule wiped the staff lines off a page with no notes at all, because photographed black ink is not grey. 13 pictures."
---

A score with lesson notes in orange pen used to scan with the notes baked in. Now you can hide whatever was written in a coloured pen, bring it back, and the fingers that held the book open are gone without asking.

![Two score pages with orange pen notes, held open by fingers](/blog/superscanner-pen-hide/photos.jpg)

## A Pen step in the row

The row of steps under the result went from seven to eight. Pen sits between Colour and Dust.

![The result screen; the fifth step in the row is Pen](/blog/superscanner-pen-hide/screen-row.jpg)

It has two choices, Hidden and Shown, and it starts on Shown. A scanner that silently deletes what you wrote is not one you trust.

![The Pen step open: Shown on the left, Hidden on the right](/blog/superscanner-pen-hide/screen-choices.jpg)

![The same page with the pen shown and hidden](/blog/superscanner-pen-hide/shown-hidden.jpg)

![Close up: the circle, the wavy arrow and the handwriting are gone, the print stays](/blog/superscanner-pen-hide/zoom.jpg)

## Pen and print are told apart by colour

Recognising handwriting by shape was never an option: printed music is full of slurs, grace notes and fingering numbers that look handwritten. Colour is the difference. Print is black; lesson notes are usually not.

1. Divide each pixel by the paper colour around it. Warm light and shadow drop out and paper becomes white.
2. Measure how far the three channels are spread. Black print is dark in all three; orange pen is bright in red.
3. Start from pixels that are certainly coloured and grow into their fainter neighbours, so a whole stroke is taken.
4. Replace those pixels with the grey of their **brightest channel**.

Step 4 is what keeps print under the pen. Where orange crosses paper, red is as bright as paper, so it becomes paper. Where it crosses a note head, every channel is dark, so the note stays. Any pen colour works. Black pen and pencil do not: with no colour there is nothing to tell them from print. And a title printed in colour hides along with the notes.

## It shows what it is about to hide

The app [replays what each correction does](/en/blog/2026-12-31-superscanner-steps-found/). Switch Pen to Hidden and the marks light up in teal over the old picture before it fades to the new one.

![Whole page: before, pen marked in teal, after](/blog/superscanner-pen-hide/show.jpg)

![Close up: the orange notes turn teal, then disappear](/blog/superscanner-pen-hide/show-zoom.jpg)

Teal because blue, purple and orange were already taken by shadow, rim and faint marks, and marking an orange pen in orange shows nothing.

## Fingers go without a switch

Nobody wants a finger in a scan, so there is no setting. The rule is a thick skin-coloured blob that enters from the edge of the frame. Skin tones printed inside the page never touch the edge and are left alone.

![Corners set wide so the fingers are in the frame: original, what will be erased in purple, result](/blog/superscanner-pen-hide/finger.jpg)

![The finger at the top, erased](/blog/superscanner-pen-hide/finger-top.jpg)

![The thumb at the bottom, erased](/blog/superscanner-pen-hide/finger-thumb.jpg)

Print the finger covered does not come back; that patch becomes blank paper. The quilt and the facing page's shadow in the top right are not skin, and are not fully cleaned.

## The first rule erased staff lines on a page with no notes

On the two annotated pages the first rule looked right. The problem only showed when Hidden was switched on for a page with nothing written on it.

![A page with no pen: shown, hidden by the first rule, hidden by the rule now](/blog/superscanner-pen-hide/brown-print.jpg)

![The whole page; teal in the third panel is what the first rule took for pen](/blog/superscanner-pen-hide/brown-print-page.jpg)

141,393 pixels changed. **Photographed black ink is not grey.** Under warm light this page's print came out at (0.33, 0.30, 0.26), browner on thin lines, with two to three times the noise. A few pixels crossed the "certainly coloured" line, and one seed spread along every connected staff line. The synthetic test image used pure black, so the tests passed.

Three fixes:

- Measure colour against **the page's own print colour**, not against grey.
- Raise the thresholds by **the page's own print noise**.
- A blob with only a few certain pixels is sensor grain, not a stroke.

One more mistake on the way: measuring noise at the 95th percentile. With fingers in the frame, skin owned that tail, the threshold tripled, and neither pen nor fingers were found. The median fixed it.

Hiding now leaves the print of three unannotated pages identical to the pixel. The lesson is an order of work: a rule that erases something gets tried first on a photo where nothing should be erased.

## New scans start in black and white

New scans now start in black and white instead of colour; for sheet music the strokes are crisper and the paper fully white. Colour stays as a choice, because black and white only sees brightness, and a shown pen turns black.

![The same spot: pen shown in colour, shown in black and white, hidden in black and white](/blog/superscanner-pen-hide/bw.jpg)

A circle becomes a black ring fused to the note. Keep notes as notes with Colour; get a clean score with black and white plus Hidden. Pages already saved open as they were saved.

## What is left

Where the pen crosses a thin staff line at an angle the line can lose a pixel or two, and the faintest stroke ends can survive as dots. Pens other than orange and other skin tones have only been checked on synthetic images so far.
