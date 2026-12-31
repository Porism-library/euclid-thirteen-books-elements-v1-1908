# Notes: ch4, Chapter IV. Proclus and his sources (PDF 42–58, pp. 29–45)

## What was done

- Pass 1: read every page image (PDF 42–58) with `./scan pagetext`; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch4.ptx`. Prose from the OCR checked against the page images.
  Every footnote block and every Greek phrase was zoomed (200–600 dpi). OCR mistakes that were
  fixed from the image include "deginners" → *beginners*, "ws" → *us*, "Gesch. d. Afath." →
  *Gesch. d. Math.*, "Eucl. x." → *XII.*, footnote figures (e.g. PDF 47 fn 1 "11 sqq.", fn 10
  "p. 362, 15"; PDF 58 fn 5 "426, 22").
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No displays and no figures on these pages. Nothing left out (no `left-out.yml`).

## Structure: judgments to check

1. **Footnote on the chapter heading** (PDF 42): "PROCLUS AND HIS SOURCES¹". PreTeXt allows
   no `fn` in a title, so the note hangs on the first words, "It is well known".
2. **Bold names.** The chapter sets in bold the name of each source as its discussion begins:
   "Eudemus" (head of a paragraph, PDF 48, grammatically continuing "We go on to"),
   "Geminus." (a line of its own, PDF 51), and inside sentences "Apollonius of Perga" (PDF 55),
   "Ptolemy", "Posidonius", "Carpus" (PDF 56). Only "Geminus." stands as a heading, so it
   becomes a `paragraphs` titled Geminus (`ch4-geminus`). It runs to the end of the second
   Geminus list, (16) on PDF 55, and stops where the passage on Apollonius begins. The other
   names are `alert` inside their sentences. If the reviewers want one section per source
   (as ch3 has for its numbered heads), the title would repeat the name that begins the
   sentence. That is why I did not make sections.
3. **Numbered passages** "(1)", "(2)", … are set as indented paragraphs. They are kept as `p`s
   beginning with the printed number, not `ol`: the Apollonius run goes (1)–(3), then
   "Proclus further quotes:", then (4)–(6), which an `ol` cannot continue. Several items
   also continue a sentence across items ("…of Eucl. I. 15², and / (3) to Oenopides…").
   Item punctuation is as printed (e.g. probable item (5), PDF 54, ends with "." where the
   others end with ";").
4. **Van Pesch's list** (PDF 57): `ul marker=""`. The ditto marks under "commentary on the
   Elements of Euclid" for Porphyry and Pappus are three `<rq/>` each. A typed ” sets off the
   validator's quotation-mark warning.
5. Italic entries in that list are `pubtitle` (they name works). "a discussion on the *angle*"
   is `em`.
6. **Verse in a footnote** (PDF 50, fn 3): the two lines of the distich are centred on lines of
   their own. A `fn` cannot hold lines, so they run on, with a comment.

## Doubled footnote mark

- PDF 48: the mark of footnote 5 is printed after "Simplicius says" and again after
  "…he writes as follows" (closing the same quotation). Footnote 6 is at "the circle". Only one
  note 5 is printed ("Simplicius, *loc. cit.*, ed. Diels, p. 60, 27."). It is attached at
  "says", where the quotation it cites begins. The second mark is recorded in a comment.

## Unreadable

- PDF 54, footnote 12 (item (7) of the probable passages): "ibid. pp. 126, 7—127, 1?". The
  figure after the 1 is broken (10 or 12?). Transcribed "127, 1" with an UNREADABLE comment.

## Faint or broken marks kept at their sensible reading

- PDF 55, footnote 5: "pp. 1?5, 5, 6, 14, 15". The middle figure is broken. It is read as
  105 because the same treatise *On the cochlias* is cited as "p. 105, 5" on PDF 47, fn 5.
- PDF 55, footnote 3: the "p." before "356, 8, 6" is damaged. "8, 6" is as printed.

## Readings for the reviewer

- **"Gemĭnus"** (PDF 51, last line): the mark over the i is small and nearly flat. I read it
  as a breve (Latin *Geminus*, short i, against the Greek Γεμῖνος). It could be a macron.
- **Greek accents.** At 150 dpi, and at 600 dpi in zooms, most accents are clear. These are
  uncertain and written in their standard form:
  - PDF 42 fn 1: "οἱ περί τινα (e.g. Ἥρωνα, Ποσειδώνιον etc.)". The type is heavy and the
    breathings are barely visible.
  - PDF 50 fn 3, the distich: "περικλεὲς", "εὕρετο", "ἤγαγε βουθυσίην".
  - PDF 53, the Greek word in the continuation of fn 7 (from PDF 52): printed with a mark
    over the second iota. Written "θαυματοποιϊκή" (diaeresis).
  - PDF 57: "εἰ μὲν κατὰ καιρὸν ἢ μή". The accent on ἢ is a stacked mark (breathing plus
    grave, read as ἢ).
  - Final sigma in this italic Greek fount looks like a Latin s. It is written ς.
- **"Ceria Aristotelica"** (PDF 48), the title of a work, is printed roman inside Eutocius's
  quotation, so it is plain text (cf. the convention for *Elements*).
- **"Timaeus"** is italic in PDF 43 fn 2 (`pubtitle`) and roman in the quotation on PDF 44
  (plain).
- **Term**: "he called the perpendicular the *gnomonic* line" (PDF 49). "gnomonic" is a
  `term` because a name is given there. No other definitions found. "the term axiom",
  "the term 'porism'" only mention a definition.
- **Hyphenation**: "semi-/circle" (PDF 50) is joined as "semicircle"; the chapter has no other
  instance. "second-/hand" (PDF 56) keeps the hyphen, as "second-hand" is printed mid-line on
  PDF 47 and 55. "first / hand" (PDF 48, no hyphen at the line end) is "first hand"; "first-hand"
  on PDF 56 is printed mid-line.
- Six-dot ellipses ("nouveaux......", "Plotinus says......") are two `<ellipsis/>`. The
  four dots after "Euclid²" (PDF 48) are `<ellipsis/>.`.

## Cross-references

- PDF 48 fn 1 "See pp. 20 to 27 above.": `xref`s to `ch3-heron` ("pp. 20") and `ch3-pappus`
  ("27"), the ch3 sections on Heron, Porphyry and Pappus.
- PDF 48 fn 4 "See above, p. 29." → `ch4-p-simplicius`. PDF 51 fn 3 "quoted above, p. 36."
  → `ch4-p-eudemus-not-named`.
- PDF 55 fn 15 "See above, pp. 2, 3.": XREF comment to ch1, pages 2–3 (PDF 15–16). That is
  Pappus on Apollonius and the three- and four-line locus; ch1 has no ids on paragraphs.
- References to Euclid Book I ("I. 26", "Def. 3", "Postulate 5", "Axiom 1") have XREF
  comments naming `book-1-propositions` / `book-1-definitions`. "Axiom 1" is marked
  "probably" Common Notion 1. "Eucl. XII." and "VI. 1" are marked as outside this book.

## Renumbered divisions

None.

## Conventions to add

- Ditto marks in a list: `<rq/>` for each mark.
- Bold source names inside sentences: `alert`; a bold name on a line of its own: a titled
  `paragraphs`.
- Cantor's edition subscript (*Gesch. d. Math.* I₃): `<m>\text{I}_3</m>`, as ch3 does.
