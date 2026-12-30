# Notes: book-1-propositions

Book I, Propositions 1–48, each in Heath's translation with his textual notes and commentary.
Printed pp. 241–369, PDF 254–382, in `source/entries/book-1-propositions.ptx`.

## What was done

- Pass 1: job, skill references (scans, pitfalls, identifiers, figures) and the neighbouring entries'
  conventions read; manifest written (`manifest.md`).
- Pass 2: transcribed page by page from `./scan pagetext` checked against every page image. All Greek,
  every formula and every label read from the image, zoomed (205–600 dpi) where dense or doubtful.
  Figures cropped by hand with `./scan crop` (box = 150-dpi pixels × 0.48); a sample of crops
  (2, 22, 61, 69, 133) was viewed and is clean.
- Pass 3: `./scan validate` is clean; every reference has its target.
- Counts in the file: 129 page comments (one for each PDF page 254–382), 48 sections, 134 `figure`
  elements (135 assets; figures 5 and 6 are the two panels of one `sidebyside`), 43 `md` displays.
- No `left-out.yml`: the entry begins on a fresh page (PDF 254) and ends at the foot of PDF 382
  (Book II begins on a fresh page, PDF 383). Nothing on those pages belongs to anything else.

## Structure (for the reviewer)

- Heading "BOOK I. PROPOSITIONS." → chapter title "Book I. Propositions".
- One `section` per proposition, title "Proposition N", id `book-1-propositions-proposition-N`.
  The enunciation (italic on the page) is a `proposition` block, id `book-1-propositions-enunciation-N`;
  PreTeXt prints a heading "Proposition" the page does not. Euclid's setting-out, construction and
  proof are plain `p`s (no "Proof" printed); the centred conclusion lines are joined into sentences.
- The margin line numbers of Euclid's text (5, 10, 15 …) are not transcribed; the textual notes keep
  their printed numbers ("3.", "1—3.") and the bold lemma words are `alert`.
- The bracketed margin citations ("[Post. 3]", "[I. 4]", "[C. N. 1]") are written at the end of the
  clause they stand against, each an `xref` (Post./Def./C.N. → `book-1-definitions-*`, I. N → this entry).
  C. N. is italic on the page and is wrapped in `em`.
- Bold run-in heads in the commentary are titled `paragraphs` (ids `book-1-propositions-proposition-N-<word>`).
- Statements the page sets in italic without a heading are `theorem`/`lemma`/`corollary` blocks:
  obliques (after I. 21), the ambiguous case and its corrected form (I. 26), parallel/perpendicular sides
  (I. 30), the two polygon corollaries (I. 32, numbered "1." "2." in the text), Heron's area theorem
  (I. 38), the trapezium theorems (I. 41), Pappus' extension (I. 47), Heron's lemmas (I. 47), the lemma
  for I. 19. Porism of I. 15 → `corollary` titled "Porism" (brackets kept).
- Proposition 40 is bracketed as a whole in the text; the opening bracket is written at the start of its
  enunciation and the closing one after its "Q. E. D." (comment in file).
- Multi-paragraph quotations: `lq` … `rq` (as book-1-notes).
- Figures: unnumbered, empty captions, `description` written from the picture. Figures beside a
  paragraph are placed after it.

## References

- Other entries: Book II propositions as printed + `<!-- XREF: book-2-propositions, Proposition N -->`;
  Book II Def. 2 → `book-2-definitions`; Books III, IV, VI, VII, X → "Volume II/III … not in this book".
- book-1-notes targets used: `book-1-notes-other-axioms-continuity` ("p. 235"),
  `book-1-notes-postulate-2` ("p. 196"), `book-1-notes-common-notion-4` ("pp. 224—5"),
  `book-1-notes-common-notion-4-hilbert` ("pp. 229—230"), `book-1-notes-postulate-5-proclus`
  ("p. 207"), `book-1-notes-postulate-5-legendre`, `book-1-notes-definition-2-geminus-first`
  ("pp. 160—1"), `book-1-notes-definition-23`, `book-1-notes-postulate-5`. **Check**: "p. 224" and
  "pp. 223—4" on the interpolated Common Notions (PDF 345, 363) are left as XREF comments, since I did
  not find a narrower id in book-1-notes for that passage.
- PDF 269: "the section above (pp. 136, 140)" → XREF comment to ch9 (not yet transcribed).
- In-entry page references are `xref text="custom"` to paragraph/figure ids given for the purpose
  (e.g. `book-1-propositions-proposition-1-killing` for "p. 242", `…-proposition-32-geminus` for
  "pp. 319—320", `…-proposition-47-method-b` for "p. 354").

## Readings to check (no question raised)

- PDF 262, 275, 322: "Paralipomena su Euklid", "Mathematisches su Aristoteles" (×2), and PDF 317
  "Beiträge sur Kenntnis", PDF 341 "dell' equivalensa": kept as printed with "As printed" comments,
  as book-1-notes did. **But** PDF 332 prints "Beiträge zur Kenntnis" and "Mathematisches zu
  Aristoteles" with a clear z (500 dpi) — so in this fount the "s" for z is probably not a misprint
  but the italic z in some sorts. Reviewer to decide one treatment for the book.
- PDF 279: "about 420 B.C." — the 0 is damaged (OCR read 429).
- PDF 285, 317, 331, 346, 365, 368: Cantor's volume "I₃" written `\text{I}_3`; PDF 373 "VII₃" likewise.
- PDF 281–283: scan cuts the margin/binding; clipped letters completed (comments in file).
- PDF 295: an ink blot over "als[o less] than"; "less" supplied, with an UNREADABLE comment.
- PDF 332: the full stop after "semicircle" is not visible; supplied.
- PDF 368: "IIme Congrès" — superscript "me" flattened (PreTeXt has no text superscript).
- PDF 377: "13/15ths" — numerator blurred (could be 18); 13 is read, which gives π = 3·004.
- PDF 371: Bretschneider's three-row table written as a plain `array`; on the page the odd numbers
  stand between the columns.
- PDF 374–375: the "(b)" table of squares is a `tabular` with ditto marks „ as printed.
- PDF 326: a reader's pencil "Playfair's axiom" after "impossible." — not transcribed.

## Looks wrong in the original (kept, with "As printed" comments)

- PDF 267: Pappus' proof — "(for these are the angles subtended by the equal sides AB, AC." — no
  closing parenthesis.
- PDF 287: "take D on the side of AB away from A" — C is meant.
- PDF 325: note on line 23 ends "the sum of which is equal to two right angles" — "less than" meant.
- PDF 373: "(Haben die alten Inder … gekannt? in the Bibliotheca Mathematica, VII₃, 1906, pp. 6—23."
  — the parenthesis is not closed.
- PDF 382: De Morgan's quotation "because drawing them on the same side would make the appeal to I. 7
  (on which …)" lacks a completing word (e.g. "necessary").

## Judgments

- Terms: partial (conversion), leading/converse theorems (PDF 270); corollary (PDF 291); transversal,
  Alternate (PDF 321); ambiguous case (PDF 319); equivalent, equal (PDF 341); divisibly-equal /
  zerlegungsgleich, equal in content / inhaltsgleich / of equal content, equivalent by sum/difference
  (PDF 341); locus-theorems, locus (PDF 342); application of areas, exceeding, falling-short, parabola,
  hyperbola, ellipse, apply, exceed, fall short (PDF 356); parameter (PDF 357); diameter (Apollonius,
  PDF 338); trapezium (PDF 351); geometrical algebra (PDF 360); similar numbers (PDF 370); rational
  rectangle (PDF 374); quadratrix (PDF 279).
- Greek letters (α), (β), (γ) as labels (PDF 319, 326) are clearly Greek; α, β, γ in the formula on
  PDF 371 likewise. Italic a/b/c elsewhere are Latin.
- "Tāittirīya-Saṃhitā", "Śatapatha-Brāhmaṇa", "Āpastamba-Śulba-Sūtra", "Bāudhāyana" as printed
  (diacritics read at 150–300 dpi; the length mark on the last ī of Tāittirīya is uncertain).
- an-Nairīzi spelt as in book-1-notes.

## Renumbered divisions

None renamed: sections are titled "Proposition N" with the printed number; PreTeXt adds its own
section number (part/chapter-prefixed). Other entries' references "I. N" can point to
`book-1-propositions-proposition-N`; the enunciation block alone is `book-1-propositions-enunciation-N`.

## Conventions to add

- Euclid's margin citations: written in brackets at the end of the clause, as `xref`s; "C. N." in `em`.
- Textual notes: printed line number, bold lemma in `alert`, as one `p`.
- Italic enunciation-like statements in the commentary: `theorem`/`lemma`/`corollary` without heading.
- Cantor's "I₃" (volume with edition subscript): `\text{I}_3`.
- Decide book-wide whether italic "su/sur" for zu/zur is printed so (see above).
