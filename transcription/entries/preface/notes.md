# Notes: Preface (printed pp. v–viii, PDF 10–13)

## What was done
- Read the OCR (`./scan pagetext 10 14`) beside the four page images; zoomed the cited titles (PDF 10) and the small-capital Book numerals (PDF 12).
- Wrote five paragraphs, the signature and the date, with page comments for v–viii. The entry ends on PDF 13; the Introduction starts on PDF 14. Nothing on these pages belongs to another entry, so there is no `left-out.yml`.
- `./scan validate`: clean, every reference has its target.
- No displays, footnotes, figures, terms or cross-references to other entries in the preface.

## Judgments for the reviewer
- PDF 10: the opening "THERE" (large initial T, then capitals) is written "There".
- PDF 10: *Short supplementary remarks on the first six Books of Euclid's Elements* (an article in the *Companion to the Almanac*) is marked `pubtitle` like the *Companion*, since both are italic and the job asks for titles in `pubtitle`. `articletitle` would be the alternative, but it adds quotation marks.
- PDF 10: "to-day" is hyphenated mid-line and kept. "text-" / "books" at a line end (PDF 10) is kept as "text-books" because the preface prints "text-book" mid-line (PDF 11) and "text-books" (PDF 11, end of page). "school-" / "book" (PDF 11) is kept as "school-book" by analogy with "text-book". The entry has no other instance to settle it, so please check. "observa-tion", "alter-natives" and "arrange-ment" are joined.
- PDF 11: "GEOMETRY" in the Lardner quotation is in small capitals, for emphasis. It is written "Geometry", with a comment. It could instead be `<em>`.
- PDF 12: "*raison d'être*" (italic) is `<foreign xml:lang="fr">`.
- PDF 12: the small-capital Book numerals (vii. to x. and xiii., vii.—ix., x.) are written in capitals, as the conventions require. These are general mentions of Books in Volumes II–III, not references to places, so they have no XREF.
- PDF 12: the long dashes in "1781—8", "1824—5" and "VII.—IX." are `<mdash/>`, as printed (conventions: the long dash stays as printed).
- PDF 13: the signature "T. L. H." (set flush right) and the date "*November*, 1908." (set at the left, "November" in italic) are two plain paragraphs. PreTeXt has no signature element for a preface, so the right alignment is lost.
- PDF 13: "coöperation" is printed with a diaeresis (the OCR gave "codperation").
- Faint marks: a speck over the second e of "frittered" (PDF 11) and a dot under the "d" of "and" (PDF 13) are dirt, so the words are read normally. Pencil brackets in the margin (PDF 11, around "considered … Algebra.") belong to a reader and are not transcribed.

## Looks wrong in the original
Nothing.

## Renumbered divisions
None.

## Conventions to add
- A word set in small capitals for emphasis in prose (PDF 11, "GEOMETRY") is written in ordinary case without `em`, with a comment.
- A signature and a date at the end of a preface are plain paragraphs.
