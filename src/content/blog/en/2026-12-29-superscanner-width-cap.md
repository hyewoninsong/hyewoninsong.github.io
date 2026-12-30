---
title: "Is the 4% cap that keeps notes from being squeezed fitted to one book? Measured again on 63 unseen scores"
date: 2026-12-30T10:13:33+09:00
app: "superscanner"
tags: ["devlog", "data"]
summary: "Our score scanner stands note stems upright, and that correction once squeezed notes sideways. A cap of 4% on how much it may change widths fixed it — on six pages of one Chopin book. We swept the cap over eight settings on 63 scores it had never seen. The value stays, but the limit now applies to the whole map instead of to each round — and the same limit on heights was tried and left out. Fifteen figures."
---

The scanner that flattens photographed sheet music has one guard against notes coming out squeezed sideways: the step that stands stems upright may not change widths by more than 4%. That number was chosen while looking at six pages of one book of Chopin études. We swept it on 63 scores it had never seen to find out whether it only fits that book. The value stays at 4%. What changed is a sentence in our own documentation that said the step "does not change widths" — it does.

## With the cap off, the same corner gets narrower at the top and wider at the bottom

The same corner of the same photo, three ways: stem straightening off (spacing as photographed), the app as it is now, and the cap switched off.

[![The left edge of page 92, top and bottom systems. With the 4% cap widths change by -3.7% and +4.2%; without it by -16.5% and +13.2%](/blog/superscanner-width-cap/01-three-ways.jpg)](/blog/superscanner-width-cap/01-three-ways.jpg)

Without the cap the top system is 16.5% narrower and the bottom one 13.2% wider. With it, the same places read -3.7% and +4.2%.

## Standing stems upright corrects lean — and the sideways derivative of that correction is width

Near a book's spine, stems and bar lines lean a little. The scanner collects thin, straight, tall dark strokes and measures their lean.

[![126 strokes found on page 92, coloured by lean. The ten at the left edge average 0.040; the other 116 average 0.010](/blog/superscanner-width-cap/02-strokes.jpg)](/blog/superscanner-width-cap/02-strokes.jpg)

Most of the 126 strokes on this page are close to vertical. The ten at the left edge are not: they are halves of braces and strokes beside the clefs, the ones an [earlier post](/en/blog/2026-12-28-superscanner-stroke-neighbours/) said still get through at the edge.

The lean is spread over the page, and each column is then followed up and down from the middle row. That path is where the column really ran in the photo; in the result it becomes a vertical line.

[![Columns of the map drawn as lines. Before the cap the columns at the left edge bend and their spacing changes; after it the spacing is even](/blog/superscanner-width-cap/03-columns.jpg)](/blog/superscanner-width-cap/03-columns.jpg)

If two neighbouring columns lean alike, their paths stay parallel. If they lean differently, the paths meet at one end and part at the other, and the difference adds up over half the page height. Where they meet, the result comes out wider; where they part, narrower.

[![The sideways rate of change of the shift, as colour, on page 92. Before the cap -11% to +10%; after it ±4%](/blog/superscanner-width-cap/04-width-map.jpg)](/blog/superscanner-width-cap/04-width-map.jpg)

## The cap walks outwards from the middle column and clips each step at 4%

Along every row, starting at the middle column, the shift may change by no more than 4% of the distance covered.

[![The shift along one row. Where the red line (before) is steep, the green line (after) runs at the limiting slope until it meets the red line again](/blog/superscanner-width-cap/05-one-row.jpg)](/blog/superscanner-width-cap/05-one-row.jpg)

Flat stretches move the picture as a whole and leave widths alone. Steep stretches change widths. The capped line runs at the limit until it rejoins the original, so the broad correction survives and only the sharp bends are ironed out.

## Three questions about overfitting

- Does the cap hurt other scores?
- Is 4% balanced on a knife edge for those six pages?
- On paper whose columns really do lean differently, does the cap block a correct fix?

We ran eight settings: straightening off, 0, 1, 2, 4, 8, 16%, and no cap. Scoring shares no code with the scanner. Width is measured by finding patches of a reference picture in the result and watching how the sideways offset changes from patch to patch; lean by finding tall thin strokes in the result again.

[![Six Chopin pages: mean stem lean and largest width change against the cap setting. Lean is flat from 1% on; width jumps past 4%](/blog/superscanner-width-cap/06-chopin-sweep.jpg)](/blog/superscanner-width-cap/06-chopin-sweep.jpg)

On the six pages the value was chosen on, mean lean is 0.17° with straightening off and 0.09–0.10° at every setting from 1% to no cap. Width is another matter: the largest change is 6.1% at 4%, 12.0% at 8%, 12.8% with no cap. Loosening the cap buys no uprightness.

## On 63 unseen scores, 4% and no cap came out the same

We took six pages of recently engraved public-domain scores (Bach, Beethoven, Chopin, Mozart, Schumann) plus one string quintet page, and bent each nine ways as if photographed in an open book: the paper is given a height, and a camera looks at it from off centre. These are simulated photos, not real ones. Their advantage is that the flat original is the right answer.

[![Seven flat pages, and one of them bent nine ways](/blog/superscanner-width-cap/07-holdout.jpg)](/blog/superscanner-width-cap/07-holdout.jpg)

Three of the nine are "fanned" pages: bound leaves spreading from the spine, so the columns really lean differently near it. Those need width changes of 6–11% to stand upright — the case where a 4% cap should get in the way.

[![63 unseen scores: lean, share of places where width changed by more than 4%, and sideways error against the right answer. 4% and no cap overlap](/blog/superscanner-width-cap/09-holdout-sweep.jpg)](/blog/superscanner-width-cap/09-holdout-sweep.jpg)

Mean lean over the 63 is 0.141° at 4% and 0.141° with no cap. The error against the right answer is the same too, and 40 of the 63 come out with identical widths.

## Even on flat paper the map wants to change widths

A page that was only photographed at an angle, not bent, needs no width change at all.

[![The uncapped map on two flat pages: -10% to +19% on one, -6% to +10% on the other](/blog/superscanner-width-cap/08-flat-noise.jpg)](/blog/superscanner-width-cap/08-flat-noise.jpg)

The uncapped map still asks for -10% to +19%. The strong colours sit at the left edge and in the margins, where lean was spread into places with few strokes. Most of what the cap clips is this.

## On pages whose columns really lean, 4% did not block the fix

[![A fanned Bach page near the spine: straightening off, 4% cap, no cap, and the right answer, with vertical guides](/blog/superscanner-width-cap/10-fan.jpg)](/blog/superscanner-width-cap/10-fan.jpg)

Over the 21 fanned photos, the sideways error against the right answer goes from 7.0px with straightening off to 4.01px at 4% and 4.03px with no cap.

## The 4% is per round — two rounds stack to 8%

Looking for why, we found the wrong sentence. With the cap at 4%, some places in the result had changed by more than 4%.

[![Largest width change per page with the cap at 4%: Chopin pages up to 6.1%, fanned photos 6.3% to 9.1%](/blog/superscanner-width-cap/11-two-rounds.jpg)](/blog/superscanner-width-cap/11-two-rounds.jpg)

Straightening runs at most twice, and the cap applies to each round's fresh map. When both rounds are kept, their rates of change add up — to exactly 8.0% when we summed the two maps. We first took that stacking to be why the fanned pages were not held back; measured later, it was not — they stand just as well without it. A limit placed inside a loop is a limit on one pass; the number written in the docs should have been measured on the finished result.

## Verdict: it does no harm, but the evidence that it helps is still one book

[![Five questions and their verdicts](/blog/superscanner-width-cap/12-verdict.jpg)](/blog/superscanner-width-cap/12-verdict.jpg)

The usual face of overfitting — good on the pictures you looked at, worse on others — did not show. The value is not sensitive and it does not block real lean. So 4% stays, and the docs now say "4% a round, up to 8% when two rounds stack". At first only the docs changed: we assumed capping the two rounds together would take straightening away from fanned pages. That was a guess, not a measurement. Measured the same day, it turned out wrong, and the code changed — see the section below.

The heavier caveat: the cap actually changed the outcome on four of the six Chopin pages, and on only four of the 63 — in two of those the capped result changed more, not less. The case that needs the cap is a real book photo with non-stem strokes left at the edge, and so far that comes from a single book. Simulated photos can only say "it does no harm". When photos of another book turn up, the same table gets run again.

## 2026-12-29 — The limit now applies to the whole map; heights get none

"4% a round" became "4% for the whole map". The cap left the place where one round's map is made and is applied to the accumulated map every time a round changes it.

[![Largest width change on seven real photos. Pages that read 6.1% and 5.7% with a per-round cap read 3.1% and 3.3% with the cap on the whole map](/blog/superscanner-width-cap/13-whole-map.jpg)](/blog/superscanner-width-cap/13-whole-map.jpg)

On seven real photos the largest width change went from 6.1% to 4.2% (the excess over 4% is the measuring eye's own error). On 77 simulated photos — the earlier 63 plus 14 with a harsher fan — the worst went from 10.4% to 5.2%, while mean lean (0.144° to 0.143°) and the error against the right answer (3.45px to 3.43px) did not move, fanned pages included. Most of straightening is leaning the page as a whole, which changes no widths. The cost: on two pages the second round is now discarded as "no real gain", and their lean went from about 0.08° to 0.11°.

Levelling the staff lines has the same structure, with heights in place of widths, and had no cap. We tried one.

[![A height cap at none, 8, 6, 4, 3%: largest height change and how far staff lines still bend. One page jumps from 0.24 to 1.05 staff spaces at 4%](/blog/superscanner-width-cap/14-height-cap.jpg)](/blog/superscanner-width-cap/14-height-cap.jpg)

It went the other way. One page changes heights by 8%, and capping that at 4% left its staff lines bent by more than a staff space: the 8% was the correction, not a squeeze. A loose 8% cap reduced nothing and nudged nine simulated pages. So heights get no cap. The difference is the quality of the evidence: stems are sparse and mixed with strokes that are not stems; staff lines cover the page densely and evenly.

## 2026-12-30 — Three rules that remove the cause, and why none went in

Back to the cause. At the left end of a system the two halves of a brace and a clef's stroke stand together. They are printed 4–6° off upright, and a rule that compares each stroke with the four around it lets them vouch for one another.

**Compare with the whole page.** It worked on the squeeze, but stems near the spine really do lean together and look just as odd from the whole page's view. On simulated pages whose corner alone leans, this rule left the corner 0.1° less upright.

**Compare with the trend nearby.** Paper bends smoothly; a printed glyph differs from the stem beside it at once. Holding each stroke against its 24 nearest, with the sideways drift taken out, dropped the glyphs and kept the leaning stems. It went into the core.

[![On a real page the strokes the rule drops are brace halves and a clef stroke; on a simulated page whose top corner leans, stems and bar lines stay](/blog/superscanner-width-cap/15-trend-rule.jpg)](/blog/superscanner-width-cap/15-trend-rule.jpg)

Then: are 24 strokes still "nearby"? They reach about 33 staff spaces — a quarter of the page width, hidden behind a count.

**Write it as a distance.** With the cap off, the worst width change on real photos is 12.8% with no rule, 13.7% at 12 staff spaces, 12.7% at 18, 8.2% at 24 and 5.2% at 32. Nothing that deserves the word "nearby" works, and 32 was chosen on photos of one book.

So the core was reverted. With the cap on, all three rules gain no more than the measuring noise (mean lean 0.100° to 0.093–0.095° on seven real photos). This post began by asking whether 4% was fitted to one book; it could not end by adding another number fitted to the same book. What stays: the cause is confirmed, the tools can rerun the table when photos of other books arrive, and one untried route needs no number at all — tell strokes apart by kind (anything left of a system's first bar line is not a stem) instead of by lean.

## History

- 2026-12-29 — Swept the 4% cap over eight settings on 63 unseen scores. Value kept; docs corrected.
- 2026-12-29 — Moved the cap from each round to the whole map. No cap on heights.
- 2026-12-30 — Tried three rules that filter slanted brace and clef strokes; none adopted, since each needs another number chosen on one book.
