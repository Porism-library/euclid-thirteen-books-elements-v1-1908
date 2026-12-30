# Notes: book-2-definitions

## What was done

- Read PDF 383–385 in both text layers (Tesseract and the library's), checked against the page
  images; Greek and italic words read from zooms (in `zoom/`).
- Entry runs from the heading "DEFINITIONS." (PDF 383, below "BOOK II.", which is the part's
  heading in `main.ptx`) to just before "GEOMETRICAL ALGEBRA." (PDF 385). Nothing on these pages
  belongs to neither neighbour, so no `left-out.yml`.
- Structure: Euclid's two definitions as an `ol` in the chapter's `introduction` (following
  `book-1-definitions`), then a section for each of Heath's notes ("DEFINITION 1.",
  "DEFINITION 2."), following `book-1-notes`.
- Two figures cropped from PDF 384 (`assets/book-2-definitions-figure-1`, `-2`), no captions
  (none printed), with descriptions.
- `./scan validate`: clean; every reference has its target.
- No displays on these pages (the displays on PDF 385 belong to the next entry). Display count: 0 = 0.

## Judgments for the reviewer

- **Terms** (PDF 383): "contained" (Def. 1) and "gnomon" (Def. 2), printed in a heavier face, are
  `<term>`. PDF 384: "Heron … defining a *gnomon in general* as any figure which …" made
  `<term>gnomon in general</term>`, since the sentence gives a definition (Heron's); it could also
  be read as `em` (a definition reported, of a word already defined). Other italics are `em`.
- **Figure placement** (PDF 384): both figures are set beside the text, in the middle of
  paragraphs. Each is placed after the paragraph it stands in (the first after the paragraph ending
  "time of day known.", the second after the paragraph ending "p. 34, 13—15)." on PDF 385).
- **"Heron of"** (PDF 384, line "Heronof Alexandria (1st cent. A.D.)"): the space is very narrow
  on the page (tight justification); written "Heron of".
- **"p. 34"** (PDF 385, first lines): the period after "p" is worn, so it looks like a raised dot. Read as "p.".
- **"Vol. v."** (PDF 384): a small-capital numeral, written "Vol. V." by the conventions. "II."
  (Herodotus II. 109, Scholium II. No. 11) and "I. 12", "I. 47" are small-capital Book numerals.
- **Ellipses** "1, 2, 3, 4 …;" and "10…(the common" (PDF 385) are `<ellipsis/>`; the page prints
  no space between "10…" and "(".
- **Greek** read from zooms: Def. 2 has "παραλλη-λογράμμων" broken across lines in the print
  (joined) and "ἓν" with a grave accent, as printed. "ἰθύτερος", "ποτάγορα ἀλλάλοις" (Doric) are as printed.

## Cross-references

- "Eucl. I. 12" (PDF 384): `xref` to `book-1-propositions-proposition-12`.
- "note on I. 47, p. 351" (PDF 384): `xref` to `book-1-propositions-proposition-47` for "I. 47". The
  paragraph on p. 351 has no `xml:id` and lies in another entry, so "p. 351" carries an
  `XREF` comment (book-1-propositions, page 351 (PDF 364), the paragraph on the gnomon and the Pythagoreans).
- Heron Def. 59, Theognis 805, Herodotus II. 109, Heiberg's Scholium, Theon ed. Hiller: works outside the book, written as
  printed. Heiberg's Euclid is plain text, following the conventions.

## Looks wrong in the original

Nothing.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- Ellipses in prose sequences ("1, 2, 3, 4…") are `<ellipsis/>` (PDF 385).
