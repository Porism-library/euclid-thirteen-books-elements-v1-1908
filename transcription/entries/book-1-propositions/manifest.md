# Manifest: book-1-propositions

Book I, Propositions 1–48, each in Heath's translation followed by his textual notes (small
type, keyed to the margin line numbers of the translation) and his commentary.
Printed pp. 241–369, PDF 254–382 (PDF N = printed N − 13). The entry starts on a fresh page
under the heading "BOOK I. PROPOSITIONS." and ends at the foot of p. 369; Book II begins on a
fresh page (PDF 383).

## 1. Front matter

None. Title as printed: "BOOK I. PROPOSITIONS." (written "Book I. Propositions").

## 2. Divisions

- One `section` per proposition, title "Proposition N", id `book-1-propositions-proposition-N`
  (N = 1–48), comment `<!-- Original: PROPOSITION N. -->`.
- Inside each section: the enunciation as a `proposition` block (statement only), id
  `book-1-propositions-enunciation-N`; Euclid's construction and proof as plain `p`s (no
  "Proof" is printed); the textual notes as `p`s; Heath's commentary as `p`s, with bold
  run-in heads as titled `paragraphs` (ids `book-1-propositions-proposition-N-<words>`).
- Corollaries ("PORISM.") are `corollary` blocks inside their proposition's section.

## 3. Numbered items

- Propositions 1–48: printed with arabic numerals in old-style figures.
- No numbered equations. Figures are unnumbered: every figure is a `figure` with an empty
  caption, id `book-1-propositions-figure-<words>` and asset `book-1-propositions-figure-K`
  (K in page order).
- Footnotes: `fn`, comment `<!-- Original: footnote N -->`.

## 4. Numbering

The book's publication file is used unchanged; PreTeXt will number the sections (e.g. 3.1–3.48
inside the part) and the proposition blocks. The printed number is kept in each title.

## 5. Macros and notation

Plain geometry: capital italic letters for points, lines AB, angles "the angle ABC", a few
algebraic passages (Heron, Pappus, Prop. 47's commentary). No macros expected.

## 6. Bibliography

None; works are cited inline (`pubtitle`).

## 7. Figures

One or more per proposition, plus commentary figures; listed in notes.md with their PDF pages.
Cropped by hand with `./scan crop` (box in points = 150-dpi pixels × 0.48).

## 8. Render risks

Polytonic Greek throughout (textual notes and commentary).

## 9–11. Unreadable / looks wrong / judgments

Kept in notes.md as the work proceeds.
