# Notes: book-1-definitions

Euclid's Definitions 1–23, Postulates 1–5 and Common Notions 1–5 in Heath's translation,
PDF 166–168 (printed 153–155). Prose only: no mathematics, figures, footnotes or citations.

## What was done

- Pass 1: read the three page images with `./scan pagetext 166 168`; manifest written.
- Pass 2: transcribed from the OCR text checked line by line against the page images, with
  zooms of PDF 167 (Defs. 16–18, 22–23) and PDF 168 (Post. 5 and the Common Notions).
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Structure (for the reviewer to check)

- The page prints no chapter title. "BOOK I." (PDF 166) is the part's heading, which is in
  `main.ptx` and is not repeated here. The chapter keeps the title it has in the contents.
- The three centred headings DEFINITIONS., POSTULATES., COMMON NOTIONS. are unnumbered
  `section`s with the titles in ordinary case ("Definitions", "Postulates",
  "Common notions"). PreTeXt will number them (e.g. 1.1–1.3) though the print does not.
- Each group is a numbered `ol`, with an `xml:id` on each `li`:
  `book-1-definitions-definition-N` (N = 1–23), `book-1-definitions-postulate-N` (1–5),
  `book-1-definitions-common-notion-N` (1–5). Later entries can link "Def. 15",
  "Post. 5", "C.N. 1" to these ids.
- PDF 168: Common Notions 4 and 5 are printed "[7] 4." and "[8] 5.", with the bracketed
  number at the left edge before the item's number (it is in the print, not a reader's mark).
  An `ol` cannot carry it beside the number, so it is written at the start of the item's
  text ("[7] Things which coincide …"), with a comment.

## Terms

The print sets the defined words in bold (Clarendon). Each is a `<term>`, and the span follows
the bold: e.g. Def. 19 "<term>Rectilineal figures</term>", "<term>trilateral</term> figures";
Def. 23 "<term>Parallel</term> straight lines" (only "Parallel" is bold; the thing defined is
arguably "parallel straight lines"). Def. 10 has two terms, "right" and "perpendicular". Defs. 3
and 6 have no bold and define no term, so they have none.

## Line-end hyphens

- PDF 166, Def. 13: "any-/thing" is written "anything".
- PDF 167, Def. 19: "multi-/lateral" is written "multilateral" (compare "trilateral", "quadrilateral").
- PDF 167, Def. 21: "tri-/angle" is written "triangle". "acute-/angled" keeps its hyphen, as in
  "right-angled" and "obtuse-angled", which the page prints hyphenated mid-line.

## Specks (no question raised)

- PDF 167, Def. 18: a dot before "And the centre": a speck, left out.
- PDF 168, Post. 5: a dot after the number "5.": a speck, left out.
- PDF 166, Defs. 12 and 14: small marks over "An" and "that", and a broken "is": print damage.
  Read as "An", "that", "is".
- PDF 166: pencil strokes in the left margin against Defs. 1, 2, 4, 5, 13 and 14: a reader's
  marks, not transcribed.

## Looks wrong in the original

Nothing.

## Unreadable

Nothing.

## Left out

Nothing outside the two named neighbours. "BOOK I." on PDF 166 belongs to `book-1`, and
everything from "DEFINITION I." on PDF 168 belongs to `book-1-notes`. No left-out.yml.

## Renumbered divisions

None. The three sections are unlabelled in the print.

## Conventions to add

- Euclid's numbered first principles (Definitions, Postulates, Common Notions) as numbered
  `ol` items with ids `<entry>-definition-N`, `<entry>-postulate-N`, `<entry>-common-notion-N`;
  the same pattern could serve Book II's definitions (`book-2-definitions`).
- Bold (Clarendon) defined words in Euclid's text are `<term>`.
