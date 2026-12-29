---
title: "Send picked pages to another document, and sort documents instead of dragging them — we built manual ordering and took it out"
date: 2026-12-29T10:34:41+09:00
app: "superscanner"
tags: ["devlog", "design"]
summary: "Pages of a scanned document can now be moved or copied to another document or folder, and several pages can be dragged to a new place at once. Documents inside a folder were draggable too, until the question of where a new scan should land was answered twice and then replaced by a sort menu. Three pictures."
---

A batch of photos becomes one document. If pages of another piece were mixed in, the only way out was to delete and shoot again. Now you tick pages and send them to another document or folder, and you reorder pages by dragging several at once. Documents are not dragged: you sort them. We built dragging for documents first and removed it.

## Tick pages, then choose where they go in one sheet

Edit puts a tick on every page and a bar with Copy and Move at the bottom. Either one opens the same sheet the home screen uses to move documents into folders. Tap a document and the pages join its end; tap "Move to New Document" and a new document appears in the folder you are looking at.

![Left: a document with two of four pages ticked. Right: the move sheet listing a folder and the documents pages can be appended to](/blog/superscanner-pages-and-sort/pick-and-send.png)

| You do | You get |
|---|---|
| Move → tap a document | Pages appended to it |
| Move → Move to New Document | A new document in the current folder |
| Select all → Move | The source document is gone. This is how documents are merged |
| Copy | New pages with the same photo, edited and deleted on their own |

Pages arrive in the order they had in the source document, not the order you ticked them. A tick does not show when it was made.

A move is cheap on disk. A page is a folder, a document is a file listing page ids, so moving rewrites two lists. The receiving document is written first. If the app dies in between, a page is listed twice, never zero times.

Copy does not make two documents point at one page. That would save space, but fixing corners or deleting in one document would change the other. The photo is written again.

## Drag one ticked page and the rest follow

A long press and drag moves a page. With several pages ticked, dragging one of them takes all of them: they close up in their own order and land where the dragged page lands.

![Left: P1 and P3 ticked. Right: after dragging P1 to the last place the order is P2 P4 P1 P3](/blog/superscanner-pages-and-sort/group-drag.png)

Dragging an unticked page moves only that page. The rule is one pure function, tested against the same table on iOS and Android. What you see mid-drag differs: on iOS the group travels together, on Android the others gather when you let go.

## Manual order for documents was built, then removed

The first request was to reorder inside folders too, so each folder stored an order list and documents could be dragged. That raised one question: where does a new scan go in a folder that has an order?

1. First it went to the front, where you see it right away.
2. Then to the back, on request. In a long folder the scan you just made now appears off screen.
3. The third request was to drop manual ordering and add sorting.

Neither end felt right because the wish was never to arrange documents. It was to find them, and sorting does that. Pages are different: their order is the content. The order list never shipped, so it simply left the file.

## The sort menu asks two questions, and no date is stored

![Left: a menu with Date Modified and Name above, Ascending and Descending below. Right: home sorted by name ascending, the folder still on top](/blog/superscanner-pages-and-sort/sort-menu.png)

The menu started as four items in a row: recently modified, oldest modified, name, name reversed. Key and direction were tangled in each label, so the menu now asks for one of each. The default is date modified, descending. Folders stay above documents in every sort.

The modified date is not stored. It is the latest write time among the document's file and its pages' settings files. Every path that changes a document already writes one of those, so there is no field to forget. The price: restoring from a backup can change all the times at once and shuffle the order.

Unnamed documents come after named ones in both name directions. Sorting them by the date text shown in place of a name would differ by device language.

## The test's finger landed on Delete

On iOS a long press on a page opens a menu first, and moving from there picks the page up. XCUITest's `press(forDuration:thenDragTo:)` could not walk that path. At 0.7 seconds the menu opened and no drag began. At 1.5 seconds the finger came up over the menu's Delete and the confirmation appeared. The tool was pressing the menu, not the app misbehaving. The group drag in edit mode, where there is no menu, was confirmed the same way.

## What is left

Dragging a single page outside edit mode still needs a hand check on iOS. Copy time for many large pages has not been measured. There is no export of only the ticked pages: copy them to a new document and share that.
