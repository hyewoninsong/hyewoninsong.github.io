---
title: "Leave the app and it closes like a book; unfold the phone and the book opens"
date: 2026-12-24T03:52:42+09:00
app: "superpdf"
tags: ["devlog", "swiftui", "design"]
summary: "Come back after a while and a hardcover wearing your document's first page is closed over it; tap and the cover swings open, then pages riffle to where you were. On an unfolded iPhone Duo the bookshelf gets an inside cover on its left. The settings sheet now picks one or two columns from its own width."
---

Come back to SuperPDF after more than two minutes and a hardcover wearing the first page of your document is closed over it. Tap or drag and the cover swings open as a board, then pages riffle to the one you were reading. Unfold the phone and you get an open book instead: an inside cover on the left, your bookshelf on the right.

## The cover is a lid, not a navigation

| When | What you see |
|---|---|
| Cold launch | Front cover |
| Back after the chosen delay (now, 1, 2, 5 min, never; default 2) | Front cover |
| Tap or drag the cover | The cover swings open and pages riffle to your place, see 2026-12-23 (fades with Reduce Motion) |
| Unfold the phone | An open book: inside cover + bookshelf, no front cover |
| Open a book while unfolded | The inside cover slides away; reading gets the whole screen |

Returning never sends you home. The book you were reading is still open under the cover.

## Open book only on an unfolded iPhone

Unfolded is read from size classes, not the device name: a phone that reports regular width and height. It also needs at least 560pt, so each half keeps 280pt. We passed on three alternatives. A closed cover in the middle of an unfolded screen contradicts the request. A permanent inside cover beside the reader would halve the two-page PDF spread. An open book on iPad would halve the bookshelf for nothing.

## The settings sheet looks at its own width

![Folded portrait: groups stack and the five-way control drops below its label](/blog/superpdf-book-cover/settings-narrow.png)

![A wide sheet: two columns, and each label shares a line with its control](/blog/superpdf-book-cover/settings-wide.png)

Folded landscape and the unfolded form sheet report different size classes, and the sheet's width changes with its detent anyway. So the layout is `ViewThatFits(in: .horizontal)` with the wide arrangement first. Nothing is measured and fed back into state.

At first the wide layout never won. `ViewThatFits` compares ideal widths, and a long footer's ideal width is the whole sentence on one line. Pinning each column with `frame(minWidth: 240, idealWidth: 240, maxWidth: .infinity)` fixed it. Two smaller catches: the row rule stopped at the control's edge in the stacked layout, and SF Symbols tinted with `colorMultiply` stayed black until they were drawn white first.

## Where it stands

The folded simulator would not rotate to landscape under test, so the wide layout was checked on iPad. Folded landscape and a real unfolded Duo still need a look on device.

## 2026-10-30 — The cloth cover became a sheet of tracing paper

This sheet and its curl were replaced by a hardcover on 2026-12-23. When the cover closes and the landing setting are unchanged.

The first cover was a cloth binding with a name label. It looked nice but never showed you which book was waiting. Now the cover is one translucent sheet over the open document's first page, with the book's title on top. Tap or drag it and it curls away with the same page curl the two-page spread uses, revealing the sharp first page before handing over to the reader.

![Back from the bookshelf: a translucent sheet over blank paper](/blog/superpdf-book-cover/cover-blank-paper.png)

With no document open, the sheet covers blank paper for now. Where you land after the turn is a setting, "When the cover turns": **last-read page** (default) or **first page**. Always landing on page one would match what was under the sheet, but would lose your place every time.

The first page is rendered off the main thread from the file and pre-blurred, since a page curl snapshots the whole view and a live blur view is risky there. The page controller gets its two pages once; SwiftUI updates only swap images and text.

## 2026-11-03 — The page under the sheet now matches the page you read

The page used to grow every time the sheet turned. Under the sheet it sat inside the safe area with an extra 20pt margin, while the reader uses the whole board. The sheet had worked out that position on its own, so the two never agreed.

The sheet now places the page the way the reader does, using the document's typical page shape and then the first page's own. The paper shadow is gone and the background matches the reader. On a two-page spread or in split view, the page can still sit somewhere else on screen.

## 2026-12-23 — A hardcover that swings open, then pages riffle to where you were

The tracing-paper sheet had two problems. A blurred first page under grey film read as a smudge on the folded screen, and it curled like paper when turned. No book cover bends like that.

The cover is now the document's first page, sharp, with only a board finish on top: a hinge groove by the spine, a slanted light, an edge line. With no document open you get a matte white board that looks like the app icon: its five colour bars and the name in bold.

![The cover with no document open: a white board with the icon's five colour bars and the app's name](/blog/superpdf-book-cover/cover-icon-board.png)

That cover changed twice the same day. Brown cloth with gold foil came first and read as dated. On the white board the bars were first drawn as thin 9pt lines and looked like underlines in body text, not a logo; they now keep the icon's own thickness, spacing and corners.

| What | How |
|---|---|
| Cover | Swings about the spine as one rigid board. Its 7pt edge shows while it turns |
| Pages | Start when the cover is half open, one every 0.07s, bending as they go. Eight at most |
| Your page | Lies open when the last leaf lands. Under 1.3s even across 800 pages |

This also settles October's dilemma: nothing jumps after the turn, because the pages themselves carry you from the cover to your place. With "first page" chosen, only the cover opens.

Leaves were rigid at first and looked like a row of doors. Each page is now cut into fourteen vertical strips with their own angles; the spine side leads and the fore edge trails by up to 82°. Per-strip `rotation3DEffect` gives every strip its own vanishing point and the seams open, so cover, edge and strips are all projected from one eye and placed with `projectionEffect`. Android does the same with `Matrix.setPolyToPoly` and `drawBitmapMesh`, from the same numbers.

Not yet seen on a real device: frame rate, the drag-to-open feel, sepia and night paper.

## 2026-12-24 — The page you land on already has your marks

A screen recording came back the day after the hardcover shipped to a device. The cover opens, the pages riffle, your page lies open, and the highlights and text boxes on it are missing. A beat later they pop in with the buttons, as if the ink appeared after the book was opened.

Marks in this app never go into the PDF; the reading view draws them as a layer over the page image. The page under the cover was the PDF page alone, so the marks only showed once the cover faded out over the real screen.

The cover does not draw marks itself now. It puts the reading view's own mark layer over the landing page and asks the reading view for that page's marks, palette and paper tone when it is shown, so an underline drawn just before leaving is there too. Android calls the same drawing functions its reader page uses.

Two alternatives lost. Baking the marks into the cover's page image means two drawing paths, and any difference in a text box font or a hand-drawn wobble makes the marks shift as the cover lifts. Punching a hole to show the real screen underneath brings the marks for free, but the toolbar and page-number pill show through under the turning pages.

The riffling leaves stay bare: each is on screen for 0.42s and is bent as a strip mesh. Checked frame by frame on the simulator and emulator; a real device comes with the next build.
