# Notes: Chapter IX (ch9), printed pp. 114–151, PDF 127–164

## What was done

- I read every page image (PDF 127–164) with `./scan pagetext` beside it and zoomed
  every footnote block and every passage with Greek or mathematics. The prose
  comes from the OCR, corrected against the images. All Greek is read from the
  page images, because both the OCR and the library text turn it into noise.
- The entry runs from the heading "CHAPTER IX." (top of PDF 127) to the end of
  § 7 (PDF 164, which is the end of the page; PDF 165 is blank). Neither end page
  shares text with another entry, so there is no `left-out.yml`.
- Structure: sections § 1–§ 7; the numbered items 1–8 of § 6 as subsections; the
  unnumbered run-in heads of § 7 as titled `paragraphs`; the two run-in heads
  inside § 6.8 as subsubsections (see Judgments). See manifest.md for the table.
- One figure (PDF 155), cropped as `assets/ch9-figure-1.pdf/.svg`, with no caption
  because the page prints none.
- `./scan validate`: clean, and every reference has its target.

## Renumbered divisions

None renumbered in substance: § 1–§ 7 are sections 9.1–9.7, and the § 6 items
1–8 are subsections 9.6.1–9.6.8 (`ch9-section-6-given`, `-lemma`, `-case`,
`-porism`, `-objection`, `-reduction`, `-reductio`, `-analysis`). PreTeXt adds
numbers that the page does not print to the two unnumbered run-in heads in § 6.8:
9.6.8.1 *Reductio ad absurdum a variety of analysis* (`ch9-section-6-analysis-reductio`)
and 9.6.8.2 Analysis as applied to problems (`ch9-section-6-analysis-problems`).

## Conventions to add

- **Quotations of several paragraphs**: the print opens every paragraph with a
  quotation mark and closes only at the end. I write `<lq/>` at the start of each
  paragraph and `<rq/>` only where the page prints a closing mark, never `<q>`
  (which would add closing marks). Example: Aristotle's long passage, PDF 130–132.
- **Single quotes holding a footnote mark**: `<lsq/>` … `<rsq/>`, the single-quote
  counterpart of the convention for double quotes (PDF 135, 140).
- **Editorial angle brackets** "< and the passage >" (PDF 151) are the `angles`
  element.
- **Article titles** printed in italic (Heiberg's *Mathematisches zu Aristoteles*,
  *Paralipomena zu Euklid*, Vailati's papers, Zeuthen's *Die geometrische
  Construction…*) are `articletitle`, and the journal is `pubtitle`.
- **Cantor's** "I" with a worn subscript is written `\text{I}_3` (third edition),
  as in ch8 (PDF 128, 150, 152).
- **Bold words in the text** (definitions of problem/theorem on PDF 137, the six
  parts of a proposition on PDF 142, Analysis/Synthesis on PDF 151) are `term`s.

## Judgments a reviewer should check

- PDF 127: the h of "another" has lost its ascender ("anotner"). I read it as a
  broken letter and wrote "another", with a comment.
- PDF 128, 150, 152: the subscript on Cantor's "I" is unreadable. Written as 3.
- PDF 130, fn 1: "Proclus, p. 67. 14" has a point after 67, where the next note has
  a comma ("p. 67, 22"). Kept as printed; the mark is small.
- PDF 135, fn 2: "Nic. Eth," seems to print a comma and no point. Written as printed
  (`<pubtitle>Nic. Eth</pubtitle>,`).
- PDF 136: "*In-*/*equilibrium*" is divided at the line end and joined as
  "Inequilibrium", since the word appears nowhere else in the entry. It may be
  meant as "In-equilibrium" (Heath says he coins the word).
- PDF 137: "principle" has a broken l (it looks like "principie"). There is a
  speck after "in" in "truth in the". Both are read at their sensible readings.
- PDF 137: "problems and theorems" are set in a heavier type. Marked as `term`.
- PDF 145: the quotation marks round Data, Def. 4 are partly hidden by a reader's
  pencil brackets. Read as double quotes. Pencil brackets and strokes by a reader
  appear on PDF 128, 129, 131, 145, 146 and 154. They are not transcribed.
- PDF 150: "an-Nairīzī". The marks over the i's cannot be seen at this
  resolution. Written with both macrons, one of the two spellings the book uses.
- PDF 152, fn 1: Zeuthen "pp. 92—104". The second figure is worn and could be 1.
- PDF 159: the page closes a quotation after "present" without reopening one after
  "numbers together" (closed there). Kept as printed, with an "As printed" comment.
- PDF 160: "are, as usual susceptible" has no comma after "usual". Kept, with a
  comment.
- PDF 161: "καθ' αὐτά" is printed with a smooth breathing, as far as the zoom
  shows. Kept.
- PDF 162, fn 8: "Anal, post. II. 2, 90 a 6," appears to have commas. Read as worn
  points (`Anal. post.` … `6.`), with a comment.
- PDF 164, fn 2: Zeuthen "ch. 12, p. 262". The figures are small but consistent.
- "Translation of Proclus" (PDF 148, fn 4) and "Lardner's Euclid" (PDF 137, fn 3)
  are printed in roman and left as plain text, not `pubtitle`.
- Greek accents and breathings were read at about 2× zoom. The scan is 150 dpi
  and source resolution limits the detail, so a reviewer may want to check the
  denser footnotes again: PDF 129 fn 6, 130 fn 1, 149 fn 4, 163 fn 1.

## References to other entries and outside the book

- Euclid Book I propositions and definitions: `xref` to `book-1-propositions-proposition-N`
  and `book-1-definitions-definition-N`. Eucl. II. 11: `book-2-propositions-proposition-11`.
- Outside this volume, with `XREF` comments: VI. 28, XI. 23, XIII. 1 (and 1–5),
  XIII., V., VI., VII. Def. 7, III. 20.

## What looks wrong in the original

Nothing beyond the items above. All of them are worn type or reader's marks, not
printer's errors, except the unopened quotation on PDF 159 and the missing comma on
PDF 160, which are kept as printed.
