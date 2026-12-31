# Notes: ch7, Chapter VII. Euclid in Arabia (PDF 88–103, pp. 75–90)

## What was done

- Read the job, the skill (SKILL.md, scans.md, pitfalls.md) and `transcription/conventions.md`.
- Pass 1: read all 16 page images beside `./scan pagetext` (and the library text for PDF 88–89);
  manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch7.ptx`. Prose from the OCR checked line by line against the
  page images. Every Arabic name was checked on zooms, since the OCR drops nearly all the
  dots and macrons (Ḥajjāj, Isḥāq, aṭ-Ṭūsī, Naṣīraddīn, Marāġa ...). The footnotes were read on
  zooms.
- Pass 3: `./scan validate` is **clean**, and every reference has its target.
- Counts: 90 footnotes (4, 5, 3, 10, 3, 1, 2, 3, 1, 7, 11, 12, 8, 8, 3, 9 on PDF 88–103, the
  same as the page marks); 16 page comments; 1 table; no displays, no figures.
- Nothing left out: the chapter fills its pages from its heading to the foot of PDF 103. So
  there is no `left-out.yml`.

## Renumbered divisions

None. The four italic headings "1. Propositions." to "4. Alternative proofs." (PDF 93–94) are
`paragraphs` whose titles keep the printed number. PreTeXt numbers none of them.

## Conventions to add

- **ʿayn and hamza**: the turned comma (ʿAlī, Yaʿqūb, al-ʿIbādī, Saʿīd) is written ʿ (U+02BF), as
  ch3 already does for ʿUthmān. The apostrophe of hamza and of elision (al-Ma'mūn, Ta'rīkh,
  Abū 'l Wafā, Dā'ūd) is a plain ' (as ch1 writes Ta'rīkh).
- **Bold in prose**: the part of each commentator's name that is set in bold (PDF 98–103) is
  `<alert>`, as book-1-propositions uses `alert` for bold.
- **Raised small o after a MS. folio number** (16°, 39°, 1°, 5° ...; PDF 98, 100, 102, 103):
  written `<degree/>`. PreTeXt has no superscript in text, and validation asks for `degree`
  instead of U+00B0.
- **Series subscripts** in `Bibliotheca Mathematica` IV₃, VII₃ (PDF 101, 103) are written
  `<m>\text{IV}_3</m>`, as other entries write Cantor's vol. I₃.
- **Numbered lists of works** (Ibn al-Haitham, aṭ-Ṭūsī) are `ol marker="1."` inside the paragraph
  that introduces them. The numbered commentators 1–31 are ordinary paragraphs that begin with
  their number.

## Judgments for the reviewer

- PDF 88: the quotation from the Leiden preface ends "the earlier edition being left in the
  hands of readers." The page shows a small speck after "edition". I read it as a speck, not
  a comma, and left it out.
- PDF 88: "Hārūni" and "Ma'mūni" are printed with a plain final i (no macron), and are kept
  so. Both are marked `term` ("was known as", "bore the name").
- PDF 90: "Nazīf" in the quotation from the Fihrist has no dot under the z. On PDF 89 and 100
  the same name prints Naẓīf. Kept as printed, with an "As printed" comment.
- PDF 90: a stray mark before "The Bodleian MS." is not transcribed.
- PDF 93: "XIII. 1—3, 5, 4, ..." — the mark after 5 is small and raised, which I read as a
  broken comma. In "IX. 1—13" there is a speck over the dash, and after "Gregory" a speck
  ("Gregory and August"). Neither is transcribed.
- PDF 101: "Ismāʿil b. Bulbul" is printed without a macron on the second i. Kept.
- PDF 101: the gap in "improvement of the book of ...... on the Elements" is six dots,
  typed as six full stops.
- PDF 103: "Mansūr" has no dot under the s, though PDF 88 prints al-Manṣūr. Kept, with an
  "As printed" comment.
- PDF 97, fn 1: the Greek words are read as ἐφαρμόζειν and ἐφαρμόζεσθαι. They are small, but
  the accents can be read.
- PDF 98 fn 7 cites "MS. 2467", and fn 8 cites "MS. 2457". Both are kept as printed.
- PDF 103 fn 8: the year is read as 1902 (the OCR had 1904). Check it on the image.
- Where the page has a bracketed number, it stays as printed. In the table (PDF 92), the
  lower block opens "[XIV" and closes "?]".
- Two short rules sit under the XIII and XV rows of each column of figures. They are written
  as `bottom="minor"` on those cells. Rows XIV and XV leave the August column and the Heiberg
  XV cell empty, as printed.
- Footnote marks inside a quotation: written `<lq/>…<rq/>`, as the conventions file asks
  (PDF 98, 99, 100, 103).

## References

- Book I propositions in this volume are `xref`s with the printed label: I. 42, I. 44, I. 45
  (twice), I. 47 → `book-1-propositions-proposition-N`. II. 4 → `book-2-propositions-proposition-4`.
- All other propositions, definitions and porisms (Books III–XIII) carry
  `<!-- XREF: Volume II/III, Elements ..., not in this book -->`. I added no XREF where the
  number is not Heiberg's: Isḥāq's or Gregory's numbers (VI. 25, VI. 13 "in Isḥāq", XI. 38 "in
  Gregory", X. 117 "of Gregory's edition", "Ishaq 3, 4"), and the numbers Thābit's version uses
  (IX. 31, VIII. 24, 25, IX. 30, 31). On IX. 31 (PDF 89) and IV. 15, 16 "in O" (PDF 93) the
  comment says which numbering is meant.
- Page references:
  - "p. 77 above" (PDF 98) and "the preface above quoted" (PDF 95): an `xref` to
    `ch7-bodleian-preface`. That is the paragraph that holds the preface. It begins on p. 76.
  - "p. 49" (PDF 95): `XREF: ch5, page 49 (PDF 62)`, the description of the Bologna MS. b.
  - "p. 5 and note" (PDF 99) and "(p. 5, note)" (PDF 103): `XREF: ch1, page 5 (PDF 18)`.
  - "Chapter VIII, p. 97" (PDF 91, fn 5): an `xref` to ch8, with `XREF: ch8, page 97 (PDF 110)`.
- "(see above, No. 5)" (PDF 103) is an `xref` to `ch7-commentator-5`.

## Looks wrong in the original (kept as printed, with comments)

- PDF 91 fn 5: "Die Ubersetzungen" (for Übersetzungen).
- PDF 91 fn 6: "Alterthumswissenschfat" (for -wissenschaft).
- PDF 90 Nazīf and PDF 103 Mansūr, as above.
