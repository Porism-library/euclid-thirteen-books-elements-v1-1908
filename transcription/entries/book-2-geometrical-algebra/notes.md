# Notes: Geometrical Algebra (book-2-geometrical-algebra), PDF 385–387

## What was done
- Read the job, the skill (SKILL.md, scans.md, pitfalls.md) and `transcription/conventions.md`.
- Read the OCR text of PDF 385–387 and looked at each page image. Checked all prose against the image,
  with zooms of every display and of the Greek, Latin and italic words.
- Wrote the entry from the heading "GEOMETRICAL ALGEBRA." (partway down PDF 385) to the end of the text
  on PDF 387, where the rest of the page is blank. Nothing on these pages belongs to neither neighbour,
  so there is no `left-out.yml`.
- `./scan validate`: clean, and every reference has its target.

## Judgments for the reviewer
- **Title** (PDF 385): printed in small capitals as "GEOMETRICAL ALGEBRA.". Written as "Geometrical Algebra"
  (capital A, as the small capitals show), with no full stop.
- **Identities 1–10** (PDF 385–386): set as an `ol` with `marker="1."`, each item holding one `md`. The "or"
  line of 5–10 is a second `mrow`, and both rows are left-aligned on `\amp`, as the page indents the
  "or" line under the formula above it. A list keeps the printed labels 1.–10. at the left. Hand `\tag`s on
  `md`s would have moved them to the right as (1) … (10).
- **α vs a** (PDF 385): in "αx + βy + γz + … = d", "αx + a = b", and "where α represents …, if α is ½ or ⅓
  …, or if α is 2, 4", the coefficient is the upright, round α, and the constant in "αx + a" is italic *a*.
  This is the distinction the conventions file describes and is clear on the zooms. In the "or" lines of
  5–10 (PDF 386) every letter is α/β. In the first lines every letter is italic a/b.
- **z** (PDF 385): "x, y, z" in the text and "γz" in the display show the ʒ-shaped italic z the conventions
  file describes. The OCR read it as "s".
- **Broken marks kept at their sensible reading** (PDF 386), each with a comment in the source:
  - identity 7, second line: the "+" before (α − β) has a broken vertical stroke.
  - identities 8 and 10, first lines: the closing brace is broken.
- **Terms**: "square" and "oblong" (inside the quotation from Theon), "plane number", "sides", "length",
  "breadth" (PDF 385). The Latin names of Heron's two varieties, *dissolutio* and *compositio*, are written
  as `term` + `foreign xml:lang="la"` (PDF 386). "application of areas" is a `term` where it names the
  problem (first use, PDF 387). The second use is `em`. Italic *product*, *rectangle*, *algebra*, *geometrical*,
  *algebraical* (twice), *splitting-up*, *combination*, *operation*, *ratio* are `em`, as is *gnomon* inside
  the link text.
- **References**:
  - "the above note on the *gnomon*" (PDF 385): `xref` to `book-2-definitions-section-definition-2`.
  - "I. 47", "I. 44, 45": `xref`s to `book-1-propositions-proposition-47/44/45`. "part of the note on
    I. 47" points to the note after that proposition, as `book-2-definitions` already does.
  - "Book I." and "Book II.": `xref`s to the parts `book-1` and `book-2`.
  - Books V. and VI.: `<!-- XREF: Volume II, not in this book -->`.
  - II. 1, II. 10, II. 11, II. 14: `<!-- XREF: book-2-propositions, Proposition N -->`, because that entry
    is not yet transcribed.
  - "Conics, II. 23 and III. 29" refers to an outside work: plain text. The OCR read it as "11. 23 and
    11. 29". The image shows II. and III.
- **an-Nairīzī** (PDF 386): the macrons on the last two i's are small but visible at 600 dpi. I could not
  check this spelling against other entries.

## Looks wrong in the original
Nothing confirmed. "Pappus' proof of the same the point of view from which Apollonius regarded them"
(PDF 386) is as printed. It reads awkwardly but is grammatical ("proof of the same [lemmas]"). The OCR
dropped "Pappus'" there.

## Unreadable
None.

## Renumbered divisions
None.

## Conventions to add
- A numbered column of formulae whose labels are not equation numbers (here 1.–10., one per proposition)
  is an `ol marker="1."` with one `md` per item, continuation lines as further `mrow`s.
