# Notes: Chapter II, Euclid's other works (ch2)

PDF pages 20-31, printed pages 7-18. Written into `source/entries/ch2.ptx` only, plus
`assets/ch2-figure-1.pdf/.svg`. No macros were added to `main.ptx`. The chapter fills its pages from the heading on
PDF 20 to the foot of PDF 31 (chapter III begins on PDF 32), so there is no `left-out.yml`.

## What was done

- Pass 1: read the OCR text and the library's text for PDF 20-31, looked at every page, and wrote `manifest.md`.
- Pass 2: took the prose from the OCR and checked it against the page images. Every footnote, every Greek
  word, every transliterated Arabic name, every volume number with a subscript, and every doubtful letter was
  read on 300-900 dpi zooms (all of them are in `zoom/`). There are page comments at the start of each of the twelve printed pages.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counts: 53 footnotes (3+6+4+4+5+2+3+2+6+5+10+3, the same as the pages), 1 figure, 0 displays (see below),
  12 page comments, 1 internal `xref`.

## Structure

- The two opening paragraphs are the chapter's `introduction`. The run-in headings "1. The *Pseudaria*." to
  "8. The *Optics*." are sections 1-8. The run-in "9. Besides the above-mentioned works, ..." has no title, so section 9
  has an empty `<title/>`. It also holds the last part of the chapter ("Lastly, it is worth while to give the Arabians' list
  ..."), because the page starts no new heading there. PreTeXt numbers the sections 2.1-2.9, so the printed
  numbers 1-9 survive and nothing is renumbered. Each section has an `<!-- Original: N. ... -->` comment.
- **Pappus' long quotation (PDF 23-25).** Each paragraph opens with a quotation mark and only the last one closes, as printed.
  Some paragraphs hold footnotes, so the marks are `<lq/>` and `<rq/>` in every paragraph. The closing mark falls inside item III.,
  after "is given;", where the page prints it. The indented enunciations ("If, in a system of four straight lines ...",
  "If any number of straight lines ...", "if any number ...") are `blockquote`s, and "or still more generally thus:" (flush
  left on the page) is a paragraph between two of them.
- **Pappus' classes I., II., III. (PDF 25)** are narrow `dl`s with titles "I.", "II.", "III.". Class II. is cited on PDF 26 ("the
  class indicated by II. above"), and that citation is an `xref text="custom"` to `ch2-porism-class-2`.
- **Display in a footnote (PDF 24, footnote 1).** "FH : HK < (arc BH) : c" is set on its own line inside the footnote. A
  `fn` cannot hold an `md`, so it is inline `<m>`, with a comment. That is the page's only display. No other page has a
  display.
- **Figure (PDF 24).** It is printed beside footnote 1. A footnote cannot hold a figure, so the figure follows the paragraph that carries the
  footnote mark (a comment says so). It is cropped as `ch2-figure-1` (box 406, 493, 142 × 91 pt; I checked the crop),
  `width="33%"` (142 pt of a text block about 432 pt wide). It has an empty caption, as in the original, and a description.

## Markup decisions for the reviewer

- **Greek titles of works** (δεδομένα, τόπος ἀναλυόμενος twice, περὶ διαιρέσεων βιβλίον, τόποι πρὸς ἐπιφανείᾳ,
  περὶ κινουμένης σφαίρας, αἱ κατὰ μουσικὴν στοιχειώσεις, κατατομὴ κανόνος twice, εἰσαγωγὴ ἁρμονική twice) are bare text in `pubtitle`,
  following the conventions. Other Greek is `foreign xml:lang="grc"`: λόγος, ἀνόμοια τῷ λόγῳ, λόγῳ, ἔλεγχοι, πόρισμα,
  τοπικοῦ θεωρήματος, θυρεός, and the readings in the footnotes on PDF 24-25.
- **Latin and French quotations** are `foreign xml:lang="la"` / `"fr"`: Simson's two definitions, Dee's "in ipso unde descripsi
  vetustissimo exemplari", "liber divisionum", "liber de utilitate suppositus", "utilia", and Chasles' two passages. The
  chapter has no convention for these yet (see below).
- **`pubtitle`** is used for every cited work printed in italic. *Elements*, *Data*, *Porisms*, *Solid Loci* and *Pseudaria* are
  `pubtitle` only where the page sets them in italic. They are plain where it sets them in roman, which is inside quotations: "the Elements contain" (PDF 20),
  "the writer of the Elements in his Divisions" (21), "books of Porisms" (23, 26), "the Treasury of Analysis" (24), "Solid Loci"
  (29), "Euclid's Conics ... Conics" (29), "the book of Phaenomena; the book of Given Magnitudes" (30-31). Some section titles hold a
  `pubtitle`, as the heading prints the name in italic. "Simson's Euclid" and "Gregory's Euclid" are roman and plain,
  like "Heiberg's Euclid" in the conventions. "Euclid's *Optics*, *etc.* p. l." (PDF 30) has only *Optics* in italic.
- **Terms.** These are definitions given in the text: *theorem*, *problem*, *porism* (Pappus, PDF 23: "they said that a theorem is
  that which ..."); *porism* ("A porism is that which falls short of a locus-theorem ...", PDF 24); *corollary* (the first sense of
  πόρισμα, PDF 26); *porism* (Proclus, "porism is the name given to things which ...", PDF 26); *porism* ("Simson defined a porism
  thus", PDF 27); *locus* ("A locus is well defined by Simson thus", PDF 27). The later italic *locus*, *porism*, *loci* on PDF 27
  are `em`.
- **`em`**: *b* (fol. 25 *b*), *not*, *figure*, *in definition*, *notion*, *circa*, *ibid.*, *translated*, *wrote out*, *and deficient by a
  square.*, *any*, *verging*, *possible*, *constructing*, *hypothesis*, *requirement*, *two*, *of a given size*, *sc.*, Item I.'s italic
  enunciation, *existing*, *find*, *form*, *class*, *données*, Chasles' italic clause, *anharmonic ratios*, *a priori*, the italic
  focus-and-directrix statement, (*a*), (*b*), *l. c.*, *still extant*, *spheric*, *op. cit.*, *in extenso*, *etc.*, *use*, *gain*, *Eucl.*,
  *analysis*, *synthesis*.
- **Subscript series numbers**: *Gesch. d. Math.* I₃ (PDF 20), *Bibliotheca Mathematica* IV₃ (21, 22) and VI₃ (30) are
  `<m>\text{I}_3</m>` and so on, as in the Book I notes. Each subscript was read at 900 dpi as an old-style 3, which descends below the line.
- **Small capitals** (MS., MSS., Book and volume numerals) are written in ordinary capitals. "2e Série" and "1ère Partie" (PDF 20,
  28) are written on the line, since PreTeXt has no superscript in text.
- **Dashes**: the short dash in 1114–1187, 1070–1141 and 1905–6 is `ndash`. The long dash in page and proposition ranges (pp. 278—294,
  VI. 11—13, XIII. 1—5, ...) and the parenthetical dashes are `mdash`, as printed.
- **Ayn** in "ʿAbdalbāqī" (PDF 21) is U+02BF; the page prints a turned comma.
- **Line-end hyphens** are joined (propositions, controversies, restorations, problems, investigation, something, adaptation,
  conjectured, interpolated, consideration, proposition). These are kept because the entry prints them hyphenated mid-line: subject-matter (PDF 21, 29),
  locus-theorem (24, 27). Two judgment calls: **"by-/products" (PDF 28)** is joined as "byproducts", because the entry never prints the word
  mid-line. **"right-/angled" (PDF 29)** is kept hyphenated, because its companions acute-angled and obtuse-angled have a hyphen mid-line on the same line.
  Both have comments in the source. A reviewer may prefer "by-products".

## Readings to check

- **PDF 23 footnote 1 and PDF 30 footnotes 2 and 10: "zur", not "sur".** On a 450-600 dpi zoom the first letter of the
  word has a zigzag (z) shape, unlike the italic s of "des" and "Euklides" on the same line. So I transcribed *Beiträge zur
  Wiederherstellung* and *Abhandlungen zur Geschichte*. The OCR reads "sur" in all three places. The ch1 reviewer
  found an s-shaped "sur" in ch1 (PDF 17); these three look different to me, but a reviewer should compare them.
- **PDF 21, footnote 5, "al-Bağdādī".** The mark over the g is a small cup (breve or háček) at the limit of the scan. I wrote
  ğ (breve). It could be ǧ. Muḥ. (dot under h) and Qāḍī (dot under d) were read at 600 dpi.
- **PDF 24, footnote 3, "δεδομένων".** At 900 dpi the ending is a wide ω, so I read -ων, not -ον.
- **PDF 24, footnote 4, "ὑπτίου ἢ παρυπτίου" and "p. 120".** The middle digit sits on the line, like an old-style 2; the OCR
  reads "130".
- **PDF 25, footnote 2, "τοῦ ζʹ".** ζ is followed by the numeral sign (U+0374), which means the seventh book.
- **PDF 28, footnote 5, "p. 425 sqq."** I read this at 600 dpi; the library's OCR has 435.
- **PDF 29, footnote 2, "pp. 273—4"** (the library's OCR has 173). **PDF 30, footnote 4, "p. l."**: the glyph has an ascender, the height of
  the l of "Euclid", and is not the x-height old-style 1, so it is the roman numeral l.

## Not the book's (not transcribed)

- PDF 22: a speck under the t of "at Paris". PDF 23: a speck before "definitions" ("the 'definitions"), which the OCR reads as an
  apostrophe. Neither is a letter.
- PDF 30: an ink blot after "It" ("It● is not even certain"). It is not a footnote mark: all ten footnote marks on the page are elsewhere.
- PDF 31: an ink blot over the f of "of 1537".
- Pencil strokes in the margins, the "Digitized by Google" stamp, and the edges of neighbouring pages.

## Looks wrong in the original (kept as printed)

- **PDF 31: "the Heavy ahd Light"** for "and". At 600 dpi the second letter has a clear ascender, so it is an h and not a
  broken n. It has an `As printed` comment.
- **PDF 22, footnote 2: "*Bibliotheca Mathematica*, IV₃, 1905–6".** Footnote 5 on PDF 21 dates IV₃ to 1903, and PDF 30
  cites the volume of 1905–6 as VI₃, so "IV₃" here may be a misprint for VI₃. It has an `As printed` comment. I confirmed the reading at 900 dpi.

## References

- "the class indicated by II. above" (PDF 26) is an `xref` to `ch2-porism-class-2`.
- Propositions of the *Elements* outside this volume (III. 1, X. 3, 4, III. 25, VI. 11—13, VII. 33, 34, 36, 39, VIII. 2, 4, X. 10,
  XIII. 18 on PDF 26; "the notes on those propositions", XIII. 1—5, on PDF 31) have `XREF` comments saying they are in Volumes II and III,
  not in this book. The comment for the PDF 26 list follows its last item.
- The chapter has no page references to itself or to other entries.

## Renumbered divisions

None. Sections 1-9 keep their printed numbers as 2.1-2.9.

## Conventions to add

- **Latin and French quotations**: `foreign xml:lang="la"` / `"fr"` around quoted Latin or French text (as for Greek), with the
  printed italic inside as `em`.
- **Greek titles of works** that are not in the text's italic Roman (περὶ διαιρέσεων βιβλίον, κατατομὴ κανόνος, ...) are bare text in
  `pubtitle`, as the conventions already say for ὑπομνηματισμοί. I followed this throughout.
- **"2e Série", "1ère Partie"**: written on the line, without superscripts.
- **A figure printed in a footnote** follows the paragraph that carries the footnote mark, with a comment.
- **A display set inside a footnote** becomes inline `m`, with a comment, since `fn` cannot hold an `md`.
