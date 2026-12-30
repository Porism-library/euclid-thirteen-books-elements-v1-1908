# Notes: Chapter III, Greek commentators on the Elements other than Proclus

PDF pages 32–41, printed pages 19–28. File: `source/entries/ch3.ptx`.

## What was done

- Pass 1: read the OCR and the library text of all ten pages side by side with the page
  images. Wrote `manifest.md`. The chapter fills its pages: it starts under the chapter
  heading at the top of PDF 32 and ends with the Aegaeas paragraph and its footnotes on
  PDF 41. Nothing belongs to a neighbour or to no entry, so there is no `left-out.yml`.
- Pass 2: transcribed the prose from the OCR, checked line by line against the page
  images. Zoomed into every footnote block (the OCR of the footnotes is poor), every
  Greek word, the Arabic names with diacritics, and the doubtful numbers.
- Pass 3: `./scan validate` is clean, and every reference has its target.

Structure: an `introduction` (the opening, before "I. Heron."); four `section`s for the
run-in heads I–IV; and a `conclusion` for the last paragraph (Aegaeas), which the page sets
off from section IV with extra space. No displays, figures, tables or theorem-like blocks.
There are 57 footnotes (5, 9, 7, 2, 2, 5, 8, 7, 9, 3 on PDF 32–41), each attached at its printed mark. A `<!-- page N (PDF M) -->`
comment marks each printed page.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| I. Heron. | 3.1 | `ch3-heron` |
| II. Porphyry. | 3.2 | `ch3-porphyry` |
| III. Pappus. | 3.3 | `ch3-pappus` |
| IV. Simplicius. | 3.4 | `ch3-simplicius` |

No other place in the chapter refers to these divisions.

## Looks wrong in the original (kept as printed)

- PDF 32, p. 19: "'a figure and a platform, but not a platform and sixpence'". The
  Pythagorean saying is "a figure and a platform, not a figure and sixpence". A reader has
  struck "platform" through in pencil; the pencil mark is not transcribed. There is an "As printed"
  comment.
- PDF 37, p. 24: "Potphyry". At 600 dpi it is a crossed t, the same shape as the t of "to"
  beside it. There is an "As printed" comment.

## Faint or damaged marks (kept at the sensible reading, with a comment)

- PDF 37, p. 24: "Porphyry" in "Two other references to Porphyry". The h is filled with ink
  and looks like a b (the OCR has "Porpbyry"). Read as h.
- PDF 36, p. 23: "in view in other notes". A speck under the i (the OCR has "jn").
- PDF 40, footnote 6: "some leaves". The m is broken by a speck (the OCR has "sonie").
- PDF 32: a reader's pencil line in the left margin hides the first letter of "another" in
  footnote 2, and touches "commentators", "He" and "important". Read as those words.
- PDF 33, footnote 7: "edited b[y]". The last letter is at the trimmed edge of the page.

## Judgments for the reviewer

1. **Numbered points as paragraphs.** "(1)" to "(5)", "1." to "5." and the sub-points
   "(*a*)", "(*b*)", "(*c*)" (PDF 33–40) are kept as words at the head of ordinary
   paragraphs, as printed. They are not made into lists. Many of them run on in mid-paragraph
   ("Another class of alternative proof is / (*b*) that which…" crosses a page within one
   paragraph), so a list would break the text where the print does not.
2. **Closing paragraph as `conclusion`** (PDF 41). It follows section IV after extra space,
   and it is not about Simplicius.
3. **Terms.** I marked these as terms: <q>four-sided triangle</q> and <q>hollow-angled</q> (PDF
   40, "called by Zenodorus the 'hollow-angled'"), and "the postulate known as the
   Parallel-Axiom" (PDF 40). Nothing else in the chapter defines a term.
4. **Latin phrases** set in italic (*ad nauseam*, *mechanicus*, *terminus post quem*, *terminus
   ante quem*, *machinationes*, *reductio ad absurdum*) are `<foreign xml:lang="la">`.
   The Latin printed in roman ("Dixit Yrinus", "philosophus Aganis", "iam antiquitus") is
   plain text, as printed.
5. **Elements inside quotations.** It is printed in roman in Proclus' words (PDF 32, "the
   writer of the Elements"; PDF 39), and in the *Fihrist* quotation "a book on the
   Elements." (PDF 37). So it is plain there, following the book's convention. In "book [the
   *Elements*]" (PDF 34) it is italic, so there it is `pubtitle`.
6. **Chapter title** has `<pubtitle>Elements</pubtitle>`, since the heading sets
   *ELEMENTS* in italic capitals.
7. **Greek titles** περὶ ἀρχῶν (PDF 37) and Συμμικτά (PDF 37) are bare text in `pubtitle`, following the convention.
   The other Greek words are `<foreign xml:lang="grc">`.
8. **Footnote 1 on PDF 36** (Greek from Proclus) is small and blurred. Accents and breathings
   are the ones the zoom shows, which agree with the standard text: εἰ δὲ λέγοι τις τόπον μὴ
   εἰδέναι…, λέγει οὖν τις ὅτι οὐκ ἔστι τόπος….
9. **Numbers settled on zooms where the two OCRs disagreed:** p. 305, 24 (PDF 33); p. 323,
   7 (PDF 33); Cantor I₂ (PDF 33, fn 6) and I₃ (PDF 33, fn 8; PDF 34, fn 1); Hamburg, 1902
   (PDF 34; both OCRs give 1901); p. 192 sqq., I. 42, 43 (PDF 34); X. 2, 10 and pp. 202—4,
   III. 2 (PDF 34); VII. 3 (PDF 36); pp. 297, 1—298, 10 (PDF 37); note 92 (PDF 38); pp.
   236—7 (PDF 39); p. 165, 24 (PDF 40); II₃, 1900 (PDF 40); p. 361, 21 (PDF 41). Old-style
   figures: 2 and 7 are told apart by the 7's descender.
10. **"B.n.s"** (PDF 38, fn 4) appears twice. Both times it is an italic n, not m (the library
    OCR has "B.m.s" the second time). Woepcke's "le Roûmi" is printed with a circumflex.
11. **Four dots** "in Euclid⁷…." (PDF 34) are written `<ellipsis/>.`, inside the quotation,
    after the footnote mark, as printed.
12. **Cross-reference**: "see my note on the proposition" (PDF 39, I. 5). I wrote it as printed,
    with `<!-- XREF: book-1-propositions, I. 5, the note on Pappus' proof -->`.

## Conventions to add

- **Ayn**: the turned comma before a transliterated Arabic name (Abū ʿUthmān, PDF 38) is
  written ʿ (U+02BF), as ch2 already does (ʿAbdalbāqī). It is not a quotation mark.
- **Roman numerals of edition volumes with a series subscript** (Cantor I₃, *Bibl. Math.*
  II₃) are `<m>\text{I}_3</m>`, as in ch2.
- **Numbered points inside a chapter's prose** ("(1)", "1.", "(*a*)") stay words at the head
  of paragraphs, not lists (see judgment 1).

## Unreadable

Nothing.
