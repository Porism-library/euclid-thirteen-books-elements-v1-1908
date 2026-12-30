# Notes: greek-index (Index of Greek words and forms), PDF 424–425

## What was done
- Pass 1: manifest written (`manifest.md`). The entry occupies the whole of PDF 424 and 425;
  nothing on either page belongs to another entry, so there is no `left-out.yml`. Running head
  ("412 INDEX OF GREEK WORDS AND FORMS") and the digitizer's blue underlining of page numbers
  and its "Digitized by Google" mark are left out.
- Pass 2: both text layers (Tesseract and the library's) are nonsense for the Greek and poor for
  the italics, so every entry was read from zooms at 400 dpi (strips of about ten lines), with
  600-dpi zooms of doubtful places. 156 entries, one `p` each, in the printed order; page comments
  `<!-- page 411 (PDF 424) -->` and `<!-- page 412 (PDF 425) -->`.
- Pass 3: `./scan validate` clean; every reference has its target.

## Markup choices
- Each index entry is a `p` (no list element; one paragraph per entry keeps the printed
  run-on structure with its colons). Line-end hyphens inside entries joined
  (defini-tion, pro-position, indeter-minate, quadri-laterals, rect-angle, exceed-ing,
  παρα-βολὴ, represent-ing, sub-stantive, λαμ-βανόμενον, κεκλασ-μένη, πεμ-πάδος).
- Greek is `<foreign xml:lang="grc">`; elision written with the keyboard apostrophe (ἐπ' ἄπ., ἐφ' ἓν)
  as the other entries do (U+2019 draws a PreTeXt warning).
- Italic English glosses are `<em>`; italic *q.v.*, *ibid.*, *see*, *n.* are `<em>` too.
- `pubtitle`: *Treasury of Analysis*, *Data*, *Introduction to Harmony*, *Sectio canonis*, and
  Euclid's περὶ διαιρέσεων (Greek title bare inside `pubtitle`, per conventions). Greek
  headwords that are themselves titles (εἰσαγωγὴ ἁρμονική, κατατομὴ κανόνος,
  ἰσομέτρων σχημάτων, περί) are kept as `foreign`, being headwords. "the Treasury of
  Paradoxes", printed roman in quotation marks, is `q`.
- No `term`: the English after each headword is a gloss (translation) of the Greek, not a
  definition in the text's sense. Reviewer may wish to confirm.
- Q.E.D., F. (small capitals) in ordinary capitals, per conventions.
- Page references: each printed page number is followed by
  `<!-- XREF: entry, page N (PDF N+13) -->`, the entry chosen from the survey's page map; ranges
  ("161–2") are `<ndash/>` with a comment naming both pages. Ambiguous ones:
  - 155 (μονὰς προσλαβοῦσα θέσιν, PDF 425): p. 155 holds both the end of Book I definitions
    and the start of the notes; marked "book-1-notes, probably".
  - 370, 371 (πόλος, στάθμη, τόρνος, περιεχόμενον, ὑπό): assigned to book-2-definitions
    (pp. 370–372); p. 370 also holds the Book II heading.
  - "122–3 n." and "23 n.": the comment says "footnote"; *n.* stays after the comment.
- "see gnomon", "q.v." cross-references to the English index have `<!-- XREF: english-index, Word -->`.

## Readings a reviewer should check
- Breathings and accents of the Greek are at the limit of the scan; where the zoom did not settle
  them, the standard form was written: ἀμερής (PDF 424; looks possibly grave), ἑκατέρᾳ ἑκατέρᾳ
  (PDF 424; rough breathing not distinguishable from smooth), ἀψίς (PDF 424; smooth written),
  δείγματα (PDF 424), ἑλικοειδής, ἑτερόμηκες (PDF 424, rough written), ἀφῃρήσθω (PDF 425).
- PDF 425, πρός entry: "geometry" — the o looks like a u ("geumetry"); taken as a worn/broken
  letter and written "geometry", with a comment. If the reviewer judges it a wrong-fount u,
  it should become "geumetry" with an As-printed comment.
- PDF 425, ὅρος entry: ὁρισμος printed without the final acute (600-dpi zoom); kept, with
  `<!-- As printed -->` comment.
- PDF 424, ἄπειρος: "Aristotle on τὸ ἄπειρον 232–4" (the library OCR says 331-4; the image shows 232–4).
- PDF 425, λοιπός: page 245 (library OCR 345; 600-dpi zoom shows 245).
- PDF 424, δεδομένος: no comma after the headword ("δεδομένος *given*,"), as printed.
- PDF 425, μῆκος: comma after "length," before 158–9, as printed.
- PDF 425: παράδοξοι τόποι (plural) in its own entry, παράδοξος τόπος (singular) under τόπος, as printed.

## Renumbered divisions
None.

## Conventions to add
- Greek elision mark: keyboard apostrophe U+0027 (ἐπ' ἄπ.), not U+2019.
- Index entries: one `p` per entry; each page number followed by an XREF comment with the entry
  id and printed/PDF page.
