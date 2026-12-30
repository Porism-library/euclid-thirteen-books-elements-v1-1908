# Notes: Chapter I, Euclid and the traditions about him (ch1)

PDF pages 14-19, printed pages 1-6. Written into `source/entries/ch1.ptx` only. No macros were added
to `main.ptx`, and there are no figures and no `left-out.yml` (each page holds only this chapter, plus the
part title "INTRODUCTION." on PDF 14, which belongs to the `introduction` part already in `main.ptx`).

## What was done

- Pass 1: read the OCR text (`./scan pagetext 14 19`) and the library's text, looked at every page image,
  and wrote `manifest.md`.
- Pass 2: took the prose from the OCR and checked it against the page images. Every footnote, every
  Greek word and every italic or transliterated name was read on 300-600 dpi zooms (all of them are in `zoom/`).
  Page comments `<!-- page N (PDF M) -->` are at the start of each printed page.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counts: 19 paragraphs, 20 footnotes (4+4+3+6+2+1, the same as the pages), 0 displays, 0 figures, 0 `xref`.

## Markup decisions for the reviewer

- **Quotations that contain footnotes.** PreTeXt does not allow `fn` inside `q`. Three quotations hold a
  footnote mark where the page prints it, so they use `<lq/>` … `<rq/>` instead of `<q>`. These are the Proclus
  passage (PDF 14, three footnotes), "to make perfect … geometry²." (PDF 15), and the Arabic biography
  "Euclid, son of Naucrates … Zenarchus⁵ …" (PDF 17). Every other quotation is `q`, or `sq` for the
  inner quotes.
- **Greek** is `<foreign xml:lang="grc">` (γέγονε, ἐπιβαλὼν τῷ πρώτῳ, Πτολεμαίῳ, καὶ, σκοπός, βασιλεύς, the
  two Greek sentences in the footnotes on PDF 15). Two Greek words are titles of works and are bare text
  inside `pubtitle`: ὑπομνηματισμοί (Theodorus Metochita, PDF 16) and Διαδοχαί (Alexander, PDF 17).
  The breathings and accents were read on 300 dpi zooms. Πλατωνικός keeps its acute before the enclitic ἐστι, as printed.
- **`pubtitle`** is used for every cited work that is printed in italic: *Elements* (only where italic, from p. 2 on;
  the roman "the Elements" inside quotations stays plain, as printed), *Conics*, *Litterargeschichtliche
  Studien über Euklid*, *On the Sphere and Cylinder*, *Ecl.*, *Historia Siciliae*, *Euklid-Studien*,
  *Bibliotheca Arabico-Hispana Escurialensis*, *Ta'rīkh al-Ḥukamā*, *Fihrist*, *Abhandlungen sur Gesch. d. Math.*,
  *Lexicon Bibliographicum*, *de instituto libri Euclidis*, *Ashkāl at-ta'sīs*, and *Organon*. One is printed in roman:
  "Heiberg's Euclid, vol. v. p. 6" (PDF 19), where "Euclid" is Heiberg's edition, so it is a `pubtitle` too.
  "Comparison of the five figures" (PDF 19) is quoted as the name of a lost work inside a quotation, so it is
  left as `sq`.
- **`em`**: *some*, *therefore*, *c.*, *of Megara*, *Eudoxum*, *cum grano*, *Euclid's*, *their*, *Uclides*,
  *Icludes*, *Ucli*, *Dis*, *key of geometry*, *two books*, *conics*, *second edition*, *ibid.*, *l.c.*,
  *op. cit.*, *of Perga*, *Tyre*, *book*, *by the second*, *of the first*.
- **Terms**: the chapter defines nothing, so there is no `term`.
- **Small capitals**: B.C., A.D., MS. and the Book numerals (VII., VIII., XIV., XV., II., I., VI., v.) are written in ordinary capitals.
- **Dashes**: the short range dash in the text (287–212, 276–194, 410–485) is `ndash`. The long dash in footnote
  ranges (6—20, 10—12, 25—678, 22—3) is `mdash`, as printed. The dashes in "Euclid—regarding", "[Apollonius]—wrote",
  "all—for" and "later—but" are `mdash`.
- Line-end hyphens are joined (statements, contentious, demonstrations, immediately, information, mathematics,
  compounded, philosophers, Archimedes, Naṣīr-/addīn). Kept: "re-wrote", "three- and four-line", "well-known",
  "so-called", "al-"/"Qifṭī" (the article al- is always hyphenated), and "Arabico-Hispana" (hyphenated mid-line).

## Readings to check

- **PDF 16, line "with Euclid, when he had learnt"**: a reader's pencil stroke crosses the place after "Euclid".
  I read a comma there, and a comment in the source says so. The meaning is unchanged.
- **PDF 17, footnote 5, "sur"**: the italic first letter has the shape of the *s* in "Gesch." and no descender. The
  survey describes italic *z* as having a long curled descender, so I transcribed "sur" with
  `<!-- As printed -->`. The title is *Abhandlungen zur Geschichte der Mathematik*. If a reviewer reads a *z*
  instead, change it and drop the comment.
- **PDF 18, footnote 1, diacritics in Arabic names**: "Qāḍīzāde" (twice) and "as-Samarqandī". The dots below are
  at the limit of the scan. I read a dot under the *d* of Qāḍīzāde, which fits the book's transliteration, and none
  under the *q* of Samarqandī. This changes nothing in the sense.
- **PDF 17, footnote 1, "Siciliae"**: the first *c* is damaged in the print. I read it as *Siciliae*.
- **PDF 17, footnote 4, "al-Qifṭī"**: dot under the *t*, read on a 500 dpi zoom. Ṭūs and Naṣīraddīn are also
  read with dots below (PDF 17, 18).
- **Years with the old-style 2** (it looks like "z"): 1882 and p. 26 (PDF 14, fn 2), 1572 (PDF 17), 1892 (PDF 17),
  1276 (PDF 18), Prop. 2 (PDF 14, fn 3). Each one was read on a zoom.

## Not the book's

Pencil marks by a reader on PDF 16 (across "Euclid, when") and PDF 17 (after "Greeks :", before "philosophers",
after the closing quotation marks of the Arabic biography), the "Digitized by Google" stamp, and specks along
the left edge of PDF 15. None of them is transcribed. The library's text (`pagetext … library`) was made from
the same Google scan.

## Looks wrong in the original

- PDF 17, footnote 5: "sur" for "zur" (see above). Kept as printed.

## Renumbered divisions

None.

## Conventions to add

- Polytonic Greek in prose and footnotes: `<foreign xml:lang="grc">`. A Greek word that is the title of a work:
  bare text in `pubtitle`.
- Quotations that contain a footnote mark: `<lq/>` … `<rq/>`, because `fn` is not allowed in `q`.
- Range dashes: the short dash is `ndash` and the long dash (common in the footnotes) is `mdash`, as printed.
- Small-capital B.C., A.D., MS. and Book numerals: ordinary capitals.
- *Elements*: `pubtitle` where it is italic, plain where the page prints it roman (inside quotations from Proclus).
