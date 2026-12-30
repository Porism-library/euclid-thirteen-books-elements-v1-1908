# Notes: Book II. Propositions (`book-2-propositions`)

PDF pages 388–423, printed pages 375–410. Model: Claude Opus 5.5.

## What was done

- Read every page image beside `./scan pagetext`. The OCR is poor on Euclid's large italic
  letters (e.g. "BE" read as "FE", "CB" as "CA", "DB" as "DA" in Props. 3, 6, 8), so every
  lettered line of Euclid's text was read on the page image, and the dense Prop. 8 proof (PDF 403)
  and all formulas were read on zooms (in `zoom/`).
- Structure follows `book-1-propositions`: one `section` per proposition, enunciation in a
  `proposition` block, Euclid's lines as short paragraphs, bracketed margin citations at the end of
  the sentence as `xref`s (`[I. 46]` → `book-1-propositions-proposition-46`, `[I. Post. 5]` →
  `book-1-definitions-postulate-5`, `[C. N. 1]` → `book-1-definitions-common-notion-1`), "Q. E. D." /
  "Q. E. F." as their own paragraph, textual notes as paragraphs beginning with the margin line
  number and an `alert` lemma. Margin line numbers are not transcribed.
- "Book II." in the commentary is an `xref` to the part `book-2` (as in `book-2-geometrical-algebra`);
  "Books I. and II." (PDF 423) are `xref`s to `book-1` and `book-2`.
- 35 figures cropped and described. Validation (`./scan validate`): clean; every reference has its
  target.
- Displays counted page by page against the scan; the counts match (PDF 389: 1, 396: 2, 397: 4,
  398: 3, 399: 1, 400: 5, 401: 3, 402: 2, 411: 4, 412: 5, 416: 2, 423: 1).

## References outside the book (left as printed with `XREF` comments)

XIII. 10, IX. 15 (PDF 390); IV. 15 (PDF 394); IV. 10, 11, VI. 30 (PDF 416); III. 35 (PDF 418);
VI. 13 and Book VI. (PDF 423). All in Volumes II/III.

## Looks wrong in the original (kept as printed, with an `As printed` comment)

- PDF 397 (p. 384): "must not be greater that (½a)²"; "than" is meant. Confirmed on a zoom.
- PDF 405 (p. 392): "And, since the angle GEF is half a right angle." ends in a clear full stop,
  though the sentence runs on to the next page ("and the angle EGF is right, ..."). A comma is meant.

Kept without comment, as they are not clearly misprints:
- PDF 416 (p. 403), Prop. 11: "to the square on HA. therefore the given straight line AB ..."; the
  second sentence begins with a lower-case "therefore" after a full stop.
- PDF 408 (p. 395): "KM (the square on AC)" and the rest of that alternative proof as printed.

## Judgments for the reviewer

1. **Fraction denominators, PDF 412 (p. 399)**: "√2, viz. 1/1, 3/2, 7/5, 17/12, 41/29, ....". The
   numerators are clear; the denominators are tiny and blurred even at 600 dpi. They are written as
   1, 2, 5, 12, 29, which their shapes allow (two-digit for the last two) and which are the a's of
   the text. A comment in the source says so. Please check against a better copy if available.
2. **Subscripted volume numbers**, PDF 413 and 414: "Bibliotheca Mathematica 1₃, 1900" and "Cantor,
   Geschichte der Mathematik, 1₃, p. 437". Both subscripts are read as 3 (written `<m>1_3</m>`); the
   Cantor one could be a 2 at this resolution. Whether the main figure is the small-capital I or the
   figure 1 cannot be settled by shape (conventions note the two look alike); written as 1.
3. **"MNΞ"**, PDF 396 (textual note to Prop. 5): the letters of the MSS. figure are Greek capitals in
   bold, written `<foreign xml:lang="grc">ΜΝΞ</foreign>`.
4. **Bold headings in the commentary** ("Geometrical solution of a quadratic equation", "'Side' and
   'diagonal' numbers ...", "Important deductions from II. 9, 10") are `paragraphs` with that title,
   running to the end of the proposition's section. The first completes the sentence before it
   ("their bearing on the"), which is kept ending in "the". The `paragraphs` titles carry no final
   period.
5. **Text beside figures**: a figure set beside a run of lines is placed after the paragraph it
   stands beside (or before the next), with a comment naming the lines. The figure on PDF 404 stands
   beside the first alternative proof of II. 8 but is lettered for the second; it is placed after
   the second's opening paragraph.
6. **Displays of the form "the rectangle BE, BF = rect. BA, BC / = sq. on BO."** (PDF 400): the first
   line begins at the margin with words, the second is aligned under the "=". Set as text "and
   therefore the rectangle" followed by a two-row `md`. Similarly "then ax − x² = the rectangle AH /
   = the gnomon NOP" (PDF 396) and the "or" lines (PDF 411, 416) as aligned `mrow`s.
7. **Multiplication points**: "AC . CB" (PDF 400), "2 . 2 + 3", "2 . 5 + 7" (PDF 412), "1 . 1 + 1",
   "2 . 1 + 1" (PDF 411) and "√(2 . 25)" (PDF 412) are written `\cdot`.
8. **Surds**: "a√(3/2)" (PDF 400) has the radical over the whole fraction; "√(2.25)" and "√(50 − 1)"
   (PDF 412) carry visible overlines over the whole expression.
9. **Ranges**: the long dash of "1826—9", "pp. 61—68", "II. 1—3", "II. 1—8", "pp. 948—950" etc. is
   `<mdash/>`, as the conventions file says for the long dash; "1584–1667", "1622–1703", "1707–83"
   (PDF 414) are printed with the short dash and are `<ndash/>`.
10. **Terms**: only "side" and "diagonal" numbers (PDF 411, "what were called ...") are marked
    `term`. The italic statements (Data Prop. 85, the "application" problems, Pappus's theorem, etc.)
    are `em`. *Elements* inside Proclus quotations is roman and plain.
11. **Faint marks** (no comment needed): a speck after "number." (PDF 390), "squares'on" (PDF 414),
    "line'" in the enunciation of Prop. 6 (PDF 398). Read as nothing.

## Renumbered divisions

None.

## Conventions to add

- Multiplication point in arithmetic and in rectangle products (2 . 25, AC . CB): `\cdot`.
- Textual-note lemmas in bold small type: `alert`, as in `book-1-propositions` (already the practice).
- Volume numbers with a subscript edition number (I₃): `<m>1_3</m>` inside the citation text.
