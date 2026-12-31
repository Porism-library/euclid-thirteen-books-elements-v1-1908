# Notes: ch8, Chapter VIII. Principal translations and editions of the Elements

## What was done

- I read every page, PDF 104–126, on its 150-dpi image beside the Tesseract text and the library's text,
  and zoomed (300–600 dpi) into every footnote block, all Greek, the 1482 colophon (PDF 110), and each doubtful letter.
- I wrote `source/entries/ch8.ptx`: an `introduction` (PDF 104–109) and 13 sections. It has 43 footnotes (the same number as
  the page images), 23 page comments, a `poem` for the Middle English verses, and `blockquote`s for the title-pages
  and the titles set off as blocks.
- `./scan validate`: clean, and every reference has its target.
- No figures, no macros, nothing left out (`left-out.yml` not needed: PDF 104 begins with the chapter heading,
  and PDF 126 ends with the chapter, the rest of the page blank).

## Renumbered divisions

The printed section numerals I–XIII become PreTeXt sections 8.1–8.13:

| printed | PreTeXt | xml:id |
|---|---|---|
| I. Latin translations prior to 1533 | 8.1 | ch8-latin-before-1533 |
| II. Editions of the Greek text | 8.2 | ch8-greek-editions |
| III. Latin versions or commentaries after 1533 | 8.3 | ch8-latin-after-1533 |
| IV. Italian versions or commentaries | 8.4 | ch8-italian |
| V. German | 8.5 | ch8-german |
| VI. French | 8.6 | ch8-french |
| VII. Dutch | 8.7 | ch8-dutch |
| VIII. English | 8.8 | ch8-english |
| IX. Spanish | 8.9 | ch8-spanish |
| X. Russian | 8.10 | ch8-russian |
| XI. Swedish | 8.11 | ch8-swedish |
| XII. Danish | 8.12 | ch8-danish |
| XIII. Modern Greek | 8.13 | ch8-modern-greek |

No reference inside the chapter cites these numerals.

## References

- To Book I and II entries (`xref`, custom text as printed): I. def. 1 (PDF 104); I. 1—3 (PDF 105, 108;
  linked to I. 1); I. 37, 38 and II. 8 (PDF 105); I. 8 (PDF 118); Postulate 5 (PDF 120).
- Outside this book (XREF comments): V. Def. 5 (PDF 111, 112), III. 7, 8 (PDF 112), X. 1 (PDF 121),
  VI. 27—29 (PDF 123).
- Internal: "mentioned above, under date 1550" (PDF 120) points to `ch8-scheubel-1550`; "see above"
  (Errard, PDF 121) points to `ch8-errard-1604`; "As above stated" (PDF 124) points to `ch8-simson-latin-title`.
- Left as plain text (references to a whole Book, or not to Euclid's numbering): "definitions of Eucl. I.",
  "Eucl. II., III., IV.", "the ninth prop. of Book II." (PDF 105), "Def. 32" of the MS. R (PDF 108),
  "Clavius, as already stated" (PDF 118, no particular place).

## Judgments for the reviewer

1. **Cantor's subscripts** (PDF 104 fn 7, 105 fn 3, 106 fn 1): small and worn. Read as 3 (an old-style 3 with a
   descender), giving `I₃`, the form other entries use. Same for *Bibliotheca Mathematica* `VI₃` (PDF 106 fn 4). Cantor `II₁`
   (PDF 107, text and fn 2) is clear.
2. **The 1533 title-page, PDF 113**: in the large first line, the letter in ΕΥΚΛΕΙΔΟΥ has the same
   T shape as the Τ of ΣΤΟΙΧΕΙΩΝ. The same happens in the Gregory footnote, PDF 115 (ΕΥΚΛΕΙΔΟΥ ΤΑ ΣΩΖΟΜΕΝΑ). I took it as this
   typeface's capital Υ and wrote Υ (the smaller capitals of the next line print a Y-shaped Υ). Please confirm.
   The marks after ΒΙΒΛ and ΙΕ are small right-pointing pointers, written ▸; δ̄ has a bar over it.
3. **Uncials, PDF 105–106**: "τὰ ΑΒΓ, ΔΕΖ", "ΔΕΖΘ", "ΔΕ" are written in Greek. The lone "T becomes tricentissimo"
   and the T of "ΣTU" are written as Greek Τ (Greek context, same glyph). The "U" of "ΣTU" and the whole of "KAIOCTU" are Latin
   letters, as printed (U-shaped, for the uncial upsilon).
4. **1482 colophon, PDF 110 fn 1**: abbreviations written with the nearest Unicode characters: a bar over a vowel
   as a macron (ū, ē, ā, ō, v̄), ꝝ after "elemento", ꝫ after "quoq", ꝑ in "ꝑſpicaciſſimi" (the stroke through
   the descender is faint), ❡ for the paragraph mark, ñ in "Caleñ", "Juñ", "felicit'" with an apostrophe. Long s kept
   where printed; "Augustensis" is printed with round s. In Billingsley's preface and title (PDF 122) the marks are
   tildes (toũge, Sciẽces, Mathematiciẽs) and are written so.
5. **al-Qiftī** (PDF 107): no dot shows under the t, so written without it (ch7 has al-Qifṭī).
   **Baïf** (PDF 113): the dots are run together but read as a diaeresis.
   **Briconnet** (PDF 113): printed without a cedilla, kept.
6. **Dashes**: following the conventions, ranges printed with the long dash (I. 1—3, X.—XV., pp. 60—3,
   1114—1187) are `mdash`. Short ones (1214–1294, 924–940, 1814–1818, 1905–6) are `ndash`.
7. **Terms**: "goose's foot (pes anseris)" and "peacock's tail (cauda pavonis)" (PDF 112, "is called") and
   "customers," glossed as "farmers of customs" (PDF 123) are marked `term`. Nothing else in the chapter defines a term.
8. **Latin and other italic phrases** are `foreign` (`la`, `it`, `fr`, `grc`), following ch5 and ch7. Italic titles are
   `pubtitle`, including the titles set as blocks (with the roman publisher details outside the `pubtitle`). The
   two title-pages (1533, Billingsley) are written line by line, with `em` for their italic parts.
9. **"in extenso"** (PDF 115) is roman on the page, so left plain.
10. **Footnote on "Data"** (PDF 106 fn 2) and the others follow their marks exactly. Paciuolo's quotation
    ending "smoke¹." (PDF 112) and Caiani's "Euclid²." (PDF 114) hold a footnote mark, so they are `lq`/`rq`.
11. A speckled area (perforation-like dots) on PDF 114–115 covers a few words ("at Oxford", "the text",
    "gr. 2343", "Greek and", "Books"). Each was read on a zoom and is certain.

## Looks wrong in the original (kept as printed)

- "A.D" without its final point (PDF 104, "fl. 238 A.D)"); there is a comment in the source.
- "megaresis" in Zamberti's title (PDF 111 fn 1). No abbreviation bar is visible (megarēsis would be expected). Kept.
- "Books I.—VI. XI., XII." (PDF 121): no comma after "VI.", kept.
- "Boocks" (PDF 123, Rudd's title) is the title's own spelling, kept.

## Conventions to add

- Early-print abbreviations in quoted colophons: written with Unicode medieval characters (ꝝ, ꝫ, ꝑ, ſ, macron or
  tilde as the page shows), as in item 4.
- Titles set off as a block: `blockquote` with a `p` holding the `pubtitle` and the roman imprint after it.
- A Roman-numbered list of sections (I.–XIII.) becomes numbered `section`s (see Renumbered divisions).
