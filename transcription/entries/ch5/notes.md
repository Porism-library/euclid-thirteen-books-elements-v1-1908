# Notes: ch5, Chapter V. The text (PDF 59–76, pp. 46–63)

## What was done

- Pass 1: read every page image (PDF 59–76) beside `./scan pagetext` (and the library text
  for PDF 59–62); manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch5.ptx`. Prose from the OCR, checked line by line against
  the page images; every Greek word, every footnote, and every doubtful letter zoomed (200–600
  dpi). OCR errors fixed from the image include: "he i is spent responsible" → *he is
  apparently responsible* (PDF 70), "it had pment suffered" → *already* (PDF 70), "ey the
  remark" → *by* (PDF 70), "XI. 4" → *XII. 4* (PDF 68), "1x. 1§" → *IX. 15*, "II. 10" →
  *III. 10* (PDF 72), "V. Scholia" → *IV. Scholia* (PDF 74: the page prints IV.), "Tite Ide"
  → *III. 11* (PDF 72), "XII. §" → *XII. 5* (PDF 73), "triangle LN" → *LMN* (PDF 72), the
  footnote on PDF 59 ("Paralipomena zu Euklid"), "(8)" → *(δ)* (PDF 66), "Thcon" → *Theon*.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No displays, no figures, no tables, no theorem-like blocks. 13 footnotes (PDF 59: 2, 61: 2,
  62: 1, 63: 3, 67: 1, 71: 2, 72: 1, 75: 1). Nothing left out (no `left-out.yml`): the chapter
  fills PDF 59–76 alone, and the rest of PDF 76 is blank.

## Structure: judgments to check

1. **Footnote on the chapter heading** (PDF 59): "THE TEXT¹". It hangs on the first words,
   "It is well known".
2. **Outline labels.** The chapter has no printed sections. It is an outline: the MSS (1)–(8)
   (PDF 60–63, heading lines with a hanging indent), papyri 1.–3. (PDF 63–64), Heiberg's rules
   I./II. with (1)–(3) and (a), (β), (γ), (δ) (PDF 64–65), Theon's alterations I.–IV. with 1.,
   2. and (a)–(f) (PDF 67–69), and the interpolations I.–VII. (PDF 71–75). As in ch4, every
   label is kept as printed, at the head of a `p` of its own (or of the paragraph it begins). I
   did not use sections, `ol` or `dl`: the levels mix (a roman I. holds 1. and 2., which hold
   (a)–(e)), several "headings" are whole sentences, and an `ol` would print its own labels.
   The four cases (a)–(δ) on PDF 65 are set as an indented block on the page. They are plain
   `p`s, with a comment saying so.
3. **Italic headings.** Theon's alterations I.–IV. (PDF 67–69) print the words after the
   numeral in italic. They are `em`. The interpolation heads I.–VII. (PDF 71–75) are roman, as
   printed.
4. **Internal references**: "under (2) and (3)" (PDF 65) → `xref` to `ch5-agreement-2` and
   `ch5-agreement-3` (PDF 64). "the last class (δ)" (PDF 66) → `xref` to
   `ch5-disagreement-delta` (PDF 65). All three use `text="custom"` with the printed label.
5. **Terms**: "the ἔκθεσις or setting-out … the κατασκευή or 'construction' which generally
   follows the διορισμός or 'particular statement' of the conclusion" (PDF 64) are given as
   `term`s (Greek and English, each its own term). The sentence names each part and says what
   it does. "exposition (the re-statement of them with reference to the figure)" (PDF 69) and
   "as they are called in the text, common notions (κοιναὶ ἔννοιαι)" (PDF 75) are `term`.
   Not terms: "conclusion (συμπέρασμα)" (PDF 71, a gloss on a word in use), "porism
   (corollary)" (PDF 67), and Proclus' description of a porism (PDF 74, a definition quoted
   from elsewhere for a word used throughout). Later italic uses ("exposition", PDF 73;
   "common notions", PDF 75) are `em`.
6. **Titles**: *Papyrus Herculanensis*, *The Oxyrhynchus Papyri*, *Fayum towns and their
   papyri*, *Proem to Geometry*, *Variae Collectiones*, *Prolegomena*, *Elem.*, *Optics*,
   *Phaenomena*, *Data* and the journals and books in footnotes are `pubtitle`. Inside the
   italic quotation on PDF 59 ("has been proved by me in my edition of the Elements at the end
   of the sixth book") the whole is `em`, and "Elements" stays plain inside it.
7. **Latin**: italic Latin (*clericus*, *quaterniones*, *quod erat demonstrandum*, *ex aequo
   in proportione perturbata*, *componendo*, *ipsissima verba*, *a priori*) is
   `foreign xml:lang="la"`. Roman Latin in quotation marks ("more magistellorum ineptorum",
   "Euclidem ab omni naevo vindicare") is left plain, as printed.
8. **Letters**: the points of figures (*AD*, *LMN*, Φ, Ω, *B*Φ, K, *V*, *Z*, PDF 64, 68, 72)
   are `m`. Heiberg's siglum for the later hand of F, φ (PDF 60), is `\phi`. Manuscript sigla
   (P, F, B, V, b, p, q, f, L; "BVpq") are plain text. (β), (γ), (δ) are `m`, and the italic
   (a), (b), … are `em`.
9. **Footnote 1 on PDF 63**: the bracketed restoration "[εἰς τ]ὰ τοῦ Εὐκλείδου …" is
   transcribed with its brackets. The apostrophe of κατ᾽ is the koronis ᾽, as ch4 writes the
   same title.

## Faint marks (sensible reading kept)

- PDF 70: in ἁπτέσθω the breathing on the alpha is small and looks more like a smooth
  breathing than a rough one. It is read as rough (ἁ), as in ἅπτεσθαι on PDF 68, with a comment.
  The reading of this mark changes the spelling of the word, so a reviewer may want to look at
  it (box about x 600–720, y 1335–1375 on the 150-dpi image).
- PDF 63, end of the paragraph on papyrus 2: a small tick after "the part of a word" is a
  speck, not a footnote mark (the page has three notes, and their marks are elsewhere).

## What looks wrong in the original (kept as printed)

- **PDF 65**: the first of the four cases under II. (2) is printed "(a)", an italic Latin a.
  At 600 dpi it is the same glyph as the "(a)" on PDF 62, not a Greek α, though the cases that
  follow are (β), (γ), (δ). It is kept as "(a)", with an `As printed` comment.
- PDF 74: "two places (XI. 35 and XI. 26)" is in that order on the page (zoomed). It may be a
  slip for XI. 25 or the like. Kept, with no comment, since it is not certainly wrong.

## References

- Books I and II are in this volume. References to them carry `<!-- XREF: book-1-propositions,
  Proposition N -->` (I. 14, I. 35–41, I. 4, I. 15 Por.), `book-1-definitions, Definition 15` (I.
  Def. 15, twice) and `Common Notion 1 (probably)` for "Axiom 1" (PDF 75). II. 4 and II. 5 point
  to `book-2-propositions`.
- Books III–XIII (Volumes II and III) are outside the book. Each reference carries
  `<!-- XREF: Volume II|III, Elements …, not in this book -->`, and so do "my notes on XI. 37 and
  XIII. 6", "my note on XIII. 1" and "my note on that definition" (VII. Def. 10).
- The ranges of Books that describe what a manuscript contains ("the *Elements* I.—XV.",
  "Books VII.—XV.") get no XREF: they describe manuscripts and refer to no passage.
- "Cf. p. 32, note 8, above" (footnote 1, PDF 63) → `<!-- XREF: ch4, page 32 (PDF 45), footnote
  8, … -->`. That footnote in ch4 has no `xml:id` (it is the long note on Wachsmuth's Vatican MS.,
  `ch4.ptx` around line 187).

## Renumbered divisions

None.

## Conventions to add

- Italic letter labels "(a)", "(b)" in prose are written `(<em>a</em>)`. The Greek case
  letters "(β)" are written `(<m>\beta</m>)`.
- Manuscript sigla (P, F, B, V, b, p, q) are plain roman text, not math.
- Long dashes between figures in the text (15—118, 13th—14th c., I.—XIII.) are `<mdash/>`, as
  printed (the existing dash rule extended to the main text).
- References to Books III–XIII: `<!-- XREF: Volume II (or III), Elements …, not in this book -->`.
