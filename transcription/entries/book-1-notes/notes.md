# Notes: book-1-notes

Heath's notes on Book I's Definitions, Postulates and Common Notions, the note on Postulate 5,
the axioms added after Euclid, the principle of continuity and Dedekind's postulate.
Printed pp. 155–240, PDF 168–253, in `source/entries/book-1-notes.ptx`.

## What was done

- Pass 1: read every page image with `./scan pagetext` beside it (the library text was tried on
  PDF 168–169 and was no better: both OCRs turn all Greek into nonsense). Manifest in `manifest.md`.
- Pass 2: transcribed page by page. Prose from the OCR checked against the page image. **All Greek
  was read from zooms at 211–216 dpi**; every formula, relation sign and figure label from the page
  image, zoomed to 300–600 dpi where dense. Figures cropped with `./scan crop` (55 assets, each
  checked on its PDF and re-cropped where a label was clipped or body text crept in).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counts in the file: 86 page comments (one for each PDF page 168–253), 55 figures, 35 `md`
  displays, 11 "As printed" comments. No UNREADABLE marks.

## Structure (for the reviewer)

- The chapter has no printed heading. It begins at "DEFINITION I." on PDF 168, under the Common
  Notions (entry `book-1-definitions`), and ends at the foot of the text on PDF 253. No text on
  those pages belongs to anything else, so there is no `left-out.yml`.
- Each centred heading ("DEFINITION 1.", "DEFINITIONS 8, 9.", "POSTULATE 5.", "COMMON NOTION 4.",
  "AXIOMS OR COMMON NOTIONS.", "OTHER AXIOMS INTRODUCED AFTER EUCLID'S TIME.") is a `section`.
  Bold run-in headings ("Pre-Euclidean definitions.", "Ptolemy.", "Hilbert's system.") and the few
  italic ones ("Application of Dedekind's postulate to angles.") are titled `paragraphs`. The
  numbered heads of PDF 175–177 keep their numbers in the title ("1. Homoeomeric lines"). The
  centred sub-heads "19." and "20." (PDF 200) are `paragraphs` titled "19" and "20".
- Postulate 5: the text before the first bold head is an `introduction`. "Noteworthy attempts to
  prove the Postulate." (printed directly above "Ptolemy.") is a `subsection` holding the
  paragraphs Ptolemy … Legendre. "Alternatives for Postulate 5." is a second `subsection`.
- Each note opens with Euclid's Greek and then Heath's italic translation, in separate `p`s. In the
  translation the roman-set defined word is a `term`, and the rest is `em`.
- Typeset classification trees (PDF 173, 174, 191, 202) are cropped as images. Every label, Greek
  included, is in the `description`.
- Blocks the page sets without a heading: Dedekind's postulate (PDF 249) is an `axiom`; the two
  italic statements on PDF 250 and 251 are `theorem`s; "LEMMA." (PDF 232) and "Lemma." (PDF 251)
  are `lemma`s. "Proof of theorem." (PDF 252) is a `proof` with `@ref` to the theorem and the
  printed title. PreTeXt will print headings ("Theorem", "Axiom") that the page does not.
- Hand-labelled displays: Lambert's (1), (2) (PDF 226) and (α), (β), (γ) (PDF 251–252) carry
  `\tag`s and ids. The references to them are `xref text="custom"`.
- A quotation that runs over several paragraphs is printed with an opening mark on every paragraph
  and a closing mark only at its end. It is written `lq` at each paragraph and `rq` at the end
  (Saccheri PDF 198–199, Ptolemy PDF 217–218, Proclus PDF 220–221, Ingrami PDF 240–241, and
  others). A quotation interrupted by a figure (PDF 235) is also `lq`…`rq`.
- Figures are placed after the paragraph they stand beside. On PDF 187 the circle figure for
  Bolyai's construction comes after the paragraph that runs over onto PDF 188.

## References

- "Def. N", "Post. N", "C.N. N" for Euclid's principles: `xref` to the `book-1-definitions` ids
  (`book-1-definitions-definition-N`, `-postulate-N`, `-common-notion-N`). "Def. 3 above" and
  "under Def. 4" (Heath's own notes) go to this entry's sections.
- "the text above (p. 155)" (PDF 236): `xref text="custom"` to `book-1-definitions-section-common-notions`.
- Book I propositions: printed text + `<!-- XREF: book-1-propositions, Proposition N -->`.
- Books III and XI: `<!-- XREF: Volume II|III, Book …, not in this book -->`.

## Looks wrong in the original (kept, with an "As printed" comment)

- PDF 169: "Mathematisches su Aristoteles"; PDF 176 fn 2: "Abhandlungen sur Gesch."; PDF 202:
  "Beiträge sur Terminologie". All three were read at 600 dpi: the letter is an s, with no descender
  (the book's italic z has a long curled one). "zur" is meant. ch1 PDF 17 has the same slip,
  reviewed as a misprint. **For the reviewer:** this is the fourth occurrence, so the "s" may be
  how this fount sets italic z in a German title rather than four separate misprints.
- PDF 188: "a remarkable series of closely argued proposition": there is a gap at the line end and
  no s ("propositions").
- PDF 200: "with the varient σκαληνής" ("variant").
- PDF 219: "therefore they meet towards A, B" (it should be A, C: the lines are AB, CD).
- PDF 236: "the axiom about equals added to unequals quoted below (e)". That axiom is (f).
- PDF 242: Hilbert's postulate (10) prints "(bc) = (b'c')" and "(ac) = (a'c')" with "=", where
  postulate (9) and the rest have ≡. Kept as "=".
- PDF 245: "the whole is the equal to the sum of its parts" ("is equal").
- PDF 252: "O'M is not greater than R" and "Hence O'M = R": R where R' is meant (it is R' two
  lines before).

## Readings to check (faint marks, no question raised)

- PDF 168: the "p." of "p. 95, 21" is broken and looks like "D.".
- PDF 175: ἵππου πέδη is printed without a visible iota subscript. PDF 189: κεκλασμένη, before
  γραμμῇ, also shows none. Both are kept as printed.
- PDF 177: the cissoid's equation has blurred exponents. It is read y²(a + x) = (a − x)³, which the
  curve requires.
- PDF 179: a stray grave-like mark over ἴσου is ignored.
- PDF 196: the opening bracket before πρὸς τὴν is misshapen like a brace and is read "[".
- PDF 208: "Anal. post. I. 10, 76 b 41". The 6 is broken (the OCR read 75), and the zoom shows 76.
- PDF 215: the second e of "Jahrhundert" is broken.
- PDF 216: there is a speck over the final e of "De sectione".
- PDF 231: "the triangle AB'C'". The prime on the last C is faint or missing. It is read C', which
  the argument requires.
- PDF 234: "2e sér." is printed with a superscript e and is flattened to "2e", because PreTeXt has
  no superscript in text.
- Spelling of the Arabic name: the print has **an-Nairīzi** (macron on the second i only, final i
  dotted; 600 dpi on PDF 197 and 203). It is written so throughout. Naṣīraddīn aṭ-Ṭūsī (PDF 221)
  has dots below and macrons in the bold face.
- A reader's pencil marks (margins of many pages, a note after "DEFINITION 7." on PDF 184,
  underlining on PDF 232 and 248) are not transcribed.

## Judgments

- "text-/books" at a line end (PDF 168): the entry prints both "textbooks" (PDF 179, 182) and
  "text-books" mid-line (PDF 192, 202, 204), so the hyphen is kept.
- Terms: the defined word in each translation; also tore, anchor-ring, spire, ring (PDF 176);
  asymptotic/symptotic (PDF 174); barb-like, hollow-angled (PDF 201); solid rhombus (PDF 202);
  pole (PDF 198); diagonal (PDF 198); three-side, triangle (Ingrami, PDF 188); angular sector,
  cluster of straight lines/rays, plane, parallel, angle, flat angle (Veronese/Amaldi, PDF 193–194);
  opposite, transversal, parallel (Veronese, PDF 206–207); parallel (Lobachewsky, PDF 220); the
  three hypotheses of Saccheri (PDF 224); Playfair's Axiom (PDF 233); equal (Ingrami, PDF 241);
  Postulate of Dedekind (PDF 249).
- Letters set upright inside Hilbert's italic statements (AB, r, a, (ab), π) and inside other
  italic enunciations are written as ordinary math.
- Greek letters as labels (Wallis α, β, γ, π on PDF 223–224; Plato's (α), (β), (γ) on PDF 239;
  ω, σ, δ) are clearly Greek in the zooms.
- "≧" on PDF 250 (OK ≧ R) is written `\geqq`. Hilbert's "≡" is `\equiv`.

## Renumbered divisions

None carries a printed label that PreTeXt changes, but PreTeXt will number the sections
(chapter number, then 1, 2, …). The printed label is kept in each title ("Definition 1",
"Postulate 5", "Common Notion 4"), with ids `book-1-notes-definition-N`,
`book-1-notes-definitions-N-M`, `book-1-notes-postulate-N`, `book-1-notes-common-notion-N`,
`book-1-notes-common-notions-2-3`. Later entries that cite "the note on Def. 23" and the like
can link to these ids.

## Conventions to add

- A multi-paragraph quotation printed with an opening mark on each paragraph is written `lq` at each
  paragraph and `rq` at the end. A quotation broken by a figure is also `lq`…`rq`.
- Euclid's Greek enunciation and Heath's italic translation at the head of each note go in separate
  `p`s. The defined word is `term`, the rest `em`.
- Hilbert's ≡ is `\equiv`; ≧ is `\geqq`.
- The Arabic commentator is spelt "an-Nairīzi", as printed.
- Typeset classification trees are cropped as images, with all their labels in the description.

## Upstream

- Nothing new beyond the known gaps: PreTeXt has no superscript in text ("2e sér."), and a
  heading-less statement must become a block that prints a heading.
