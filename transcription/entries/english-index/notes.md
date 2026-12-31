# Notes: english-index (English index), PDF 426–437

## What was done
- Pass 1: manifest (`manifest.md`). The entry runs from the heading "ENGLISH INDEX." on PDF 426
  to the end of PDF 437. The book's colophon at the foot of PDF 437 ("Cambridge: printed by
  John Clay, M.A. at the University Press") belongs to no entry and is listed in `left-out.yml`.
  Also left out: running heads, page numbers, the signature "H. E." and "27" at the foot of
  PDF 430, the digitizer's blue underlining and "Digitized by Google", and a library's
  shelf-label stamp at the foot of PDF 437 ("73 476ST BR 4941 11/95 53-005-00"), which is not
  the book's.
- Pass 2: both OCR layers misread most page numbers (old-style figures) and all the Greek, so
  every column was read from 400-dpi zooms (strips of about 18 lines), with 600–800-dpi zooms
  where a figure or a diacritic was in doubt. One `p` per index entry, in the printed order,
  following the Greek index's model; page comments `<!-- page 413 (PDF 426) -->` …
  `<!-- page 424 (PDF 437) -->`. Two entries run over a page (Elements, PDF 429–430; Postulate,
  PDF 433–434): the page comment stands inside the paragraph.
- Pass 3: `./scan validate` clean; every reference has its target.

## Markup choices
- Each printed page number is followed by `<!-- XREF: entry, page N (PDF N+13) -->`, the entry
  taken from the survey's page map; ranges are `<ndash/>` with both pages in the comment. One range
  crosses two chapters ("19–45", Elements entry, PDF 429): the comment names ch3, page 19, to ch4,
  page 45. Footnote references ("7 *n.*") have "footnote" in the comment and *n.* as `<em>` after it.
- Propositions, postulates and common notions of Books I and II ("I. 47", "II. 9, 10",
  "Post. 5", "Common Notion 4") get `<!-- XREF: book-1-propositions, Proposition 47 -->` and the like.
  Propositions of other Books ("III. 7", "XIII. 1–5") are plain text, as they are not in this volume.
- The index's own "see …" and "q.v." references are `xref`s to the target entry (ids listed in
  the manifest). "see Postulate 5" points to the index entry "Postulate 5".
- Headwords and phrases in italic are `<em>`; titles in italic are `<pubtitle>` (list in
  manifest §6). Roman titles stay plain ("On Śulvasūtras", "Ashkāl at-ta'sīs", "Tcheou pei" in
  quotation marks).
- No `term`: an index glosses words, it does not define them (same choice as the Greek index).
- Greek is `<foreign xml:lang="grc">`. Arabic names follow Chapter VII's characters: ʿ (U+02BF)
  for the printed turned comma (ʿayn), the keyboard apostrophe for the printed apostrophe (Abū 'l,
  al-Ma'mūn, Ta'rīkh), ġ for the dotted g (Baġdādī), dot-below letters.
- Small capitals (MS., MSS., Q.E.D., Book numerals) are ordinary capitals, per conventions.
- Line-end hyphens joined: com-parison, bisec-tion, Pseu-daria, defini-tions, col-our,
  detect-ing, trape-zoids, Königs-berg, homoeo-meric, pre-Eucli-dean, etc. Kept with a hyphen at a
  line end, as compounds: "re-entrant" (PDF 426), "four-sided" (PDF 436). Reviewer may check.

## Numbers that are not pages (underlined by the digitizer, not linked)
- "Codex Leidensis 399, 1" (PDF 428) and "Leiden MS. 399, 1" (PDF 432): manuscript number.
- "Florence MS. Laurent. XXVIII. 3" (PDF 430): shelf-mark.
- "Peyrard and Vatican MS. 190" (PDF 433), "Vatican MS. 190" (PDF 436): manuscript number.
- "diameter of 5" (PDF 429, 431, 433, 434, 435): the side of the square.
- "Papyrus, Herculanensis No. 1061" (PDF 433): papyrus number.

## Readings a reviewer should check
- PDF 430, Gnomon: "(1) upright marker of sundial 181, 185, 271–2". The last range is clearly
  271–2 at 700 dpi (the first figure is a 2, unlike the 1s beside it); kept. (p. 271–2, the
  notes on I. 11, discuss the perpendicular as "gnomon-wise".)
- PDF 434, Proclus: "commentary on Eucl. I, sources of" — read as the Book numeral I (small
  capital), not page 1, though the digitizer underlined it.
- PDF 431, Hypsicles: "author of Book XIV. 5, 6" — 5, 6 read as pages (ch1), not propositions of
  Book XIV.
- PDF 427, Bayfius: "(Baïf, Lazare)" — the dot over i looks doubled; written ï.
- PDF 429 and 426: διορισμός written with the acute; the scan does not settle acute against grave.
- PDF 435, Segment: the Greek word is crossed by a stroke; read ἀψίς as the Greek index has it.
- PDF 435, Śathapatha-Brāhmaṇa, Kātyāyana Śulba-Sūtra (PDF 431): the accent over S is small; Ś written.
- PDF 434, Pythagoras: the stop after "350–4" is partly hidden by the underline; written as a colon.
- Page 155 (shared by book-1-definitions and book-1-notes): assigned to book-1-notes, with
  "probably" where the subject does not settle it (Martianus Capella, Pythagoreans, Simon);
  the Point and Aristotle-on-points entries are certainly the notes on Def. 1.
- Page 372 (shared by book-2-definitions and book-2-geometrical-algebra): Geometrical algebra
  entries assigned to book-2-geometrical-algebra, gnomon entries to book-2-definitions.
- Faint or stray marks left out, each with a comment: PDF 426 (mark under "Plato 134"), 427
  (point-like comma after "Plane Loci 14"), 430 (broken a in "obligations"), 432 (specks in the
  Line and Lundgren entries, a dot after "principii 226–7"), 433 (doubled comma after "357", a
  speck before 103), 435 (specks after "270", "329", beside "170").

## What looks wrong in the original (kept as printed)
- PDF 426: "al-Antākī" (no dot under t; Anṭākī in the ʿAlī b. Aḥmad entry).
- PDF 427: "Āpastamba-Śulba-Sutra" (no macron on Sutra; Śulba-Sūtra in the Bāudhāyana entry).
- PDF 435: "Apastamba" (no macron) in the Right-angled triangles entry.
- Missing commas as printed: "objection to I. 20 41" (PDF 430), "proof of I. 47 365–6",
  "I. 25 300", "III. 31 149", "III. 8 99" (PDF 432–433), "Post. 4 25" (PDF 433), "I. 8 263–4",
  "Eucl. II. 9, 10 399–400", "Post. 5 210–1", "I. 47 364–5" (PDF 436); "Carpus … 43: 45" (colon,
  PDF 428). These are the printer's style or slips; no comment added, as they change no sense.

## Renumbered divisions
None.

## Conventions to add
- Index entries (both indexes): one `p` per entry; each page number followed by an XREF comment
  with entry id and printed/PDF page; propositions of Books I–II get an XREF to the proposition.
- Arabic transliteration: ʿ (U+02BF) for the printed turned comma, keyboard apostrophe for the
  printed apostrophe, as Chapter VII already does.
