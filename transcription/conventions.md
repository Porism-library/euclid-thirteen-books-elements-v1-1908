# Transcription conventions: The Thirteen Books of Euclid's Elements, Volume I

One reading of every glyph for the whole book, so that entries transcribed separately agree.
Started from the survey's glyph census; reviewers add rules and settle open ones here.

The places in the scan these rules were read from are pictured in the catalog: `surveys/euclid-thirteen-books-elements-v1-1908-glyphs.png`.

## Glyphs

- **a / α**: Italic a slants, with a straight right-hand stem and a small foot; α is upright, rounder and heavier, with no stem: its right side is two short curved strokes meeting at a point. The book uses α, β, γ for coefficients and italic a, b for lines, often in the same formula. Write: `a, \alpha`. (see PDF 385, 386)
- **b / β, y / γ, z**: β is upright, with a tall looped stem descending below the line; italic b is lower case without a descender. γ is upright with a loop at the bottom; italic y slants, with a straight tail. Italic z has a long curled descender and looks like ʒ, not like the old-style figure 2. Write: `b, \beta, y, \gamma, z`. (see PDF 385, 386)
- **o / σ**: σ has a flat stroke from the top to the right; italic o is a plain closed oval. σ is used for a small length in the notes on Dedekind's postulate. Write: `o, \sigma`. (see PDF 251)
- **π / Δ / <**: π here is italic and small, set with a flat top bar; Δ is an upright capital delta (area of a triangle). The less-than sign is small and sits on the x-height, not a ≤ or ≺; it is used with italic capitals (OM < R). Write: `\pi, \Delta, <`. (see PDF 226, 251)
- **I (small capital) / 1 (old-style)**: The small-capital roman I used for Book numbers in citations and running heads ('[I. 34]', '[I. Def. 1') is the same height and shape as the old-style figure 1 at this resolution. Tell them apart by position: the Book numeral comes before the period, the proposition, definition or postulate number after it ('Post. 1', '[I. 29]'). Line numbers and footnote numbers are always figures. Write: `I, 1`. (see PDF 393)

## Markup

- **Greek**: polytonic Greek in prose and footnotes is `<foreign xml:lang="grc">…</foreign>`, accents and breathings as printed. A Greek word that is the title of a work is bare text inside `pubtitle` (ὑπομνηματισμοί, Διαδοχαί). (see PDF 14, 16, 17)
- **Quotations with a footnote mark**: `fn` is not allowed inside `q`, so a quotation that holds a footnote mark is written `<lq/>` … `<rq/>`. Every other quotation is `q`, and an inner one is `sq`. (see PDF 14, 15, 17)
- **Dashes**: the short range dash (287–212, 410–485 A.D.) is `<ndash/>`. The long dash, used for ranges in the footnotes (p. 68, 6—20) and as a parenthetical dash, is `<mdash/>`, as printed. (see PDF 14, 15, 17)
- **Small capitals**: B.C., A.D., MS., Book numerals (Book XIV.) and other small-capital roman numerals (vol. v., Pappus VII.) are written in ordinary capitals. (see PDF 15, 18, 19)
- **Titles**: a cited work printed in italic is `pubtitle`. *Elements* is `pubtitle` where it is italic and plain where the page prints it roman (inside quotations from Proclus). (see PDF 14, 15)
- **Heiberg's Euclid**: "Heiberg's Euclid" (his edition) is printed in roman and is written as plain text, not `pubtitle`. (see PDF 19)
