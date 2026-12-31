# Notes: Chapter VI, The scholia (ch6)

PDF 77–87 (printed pp. 64–74). The chapter starts at the head of PDF 77 and ends partway down
PDF 87, with the next chapter starting on PDF 88. Nothing on these pages belongs to another
entry, so there is no left-out.yml.

## What was done

- Pass 1: I read every page image next to `./scan pagetext`, and wrote `manifest.md`.
- Pass 2: I wrote `source/entries/ch6.ptx`. The prose comes from the OCR, checked against the page
  images. Every Greek word, italic, siglum and superscript was read on a zoom (zooms are in
  `zoom/`). The page comments run from page 64 (PDF 77) to page 74 (PDF 87).
- Pass 3: `./scan validate` is clean and every reference has its target.
- The page has no mathematics displays, figures, tables or numbered blocks. The four footnotes
  (PDF 77, 79 ×2, 80) are `fn`.

## Structure

- The text before "I. Schol. Vat." is the chapter's `introduction`.
- "I. Schol. Vat." (bold, on its own line, PDF 78) is a `section` titled "Schol. Vat.".
- "II. The second great division of the scholia is Schol. Vind." (on its own line, with only
  "Schol. Vind." bold, PDF 82) is a `section`. Its title is the whole line without the final
  period. The book prints no division after it, so the section runs to the end of the chapter,
  including the later hands and the printed editions. Reviewer: this is a judgment.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| I. | section 6.1 | `ch6-schol-vat` |
| II. | section 6.2 | `ch6-schol-vind` |

Nothing in the chapter refers to them as "I." or "II.".

## Markup choices (Conventions to add)

- **Superscripted sigla of manuscripts and hands** (Vᶜ, Vᵃ, Vᵇ, V¹–V⁴, qᶜ, q¹, qᵃ, qᵇ, b¹–b³, B²,
  B³, F², P², P³) are written as `<m>\mathrm{V}^{\mathrm{c}}</m>`, with the letter and its
  superscript upright as printed. Plain sigla (P, B, F, V, q, l, b, v, f, p) are plain text.
  Run-together sigla are written as printed: `PB<m>\mathrm{V}^{\mathrm{c}}</m> Vat. 192`,
  `<m>\mathrm{V}^{\mathrm{a}}</m>ql`, `Vl`, `BFb`. The siglum β (PDF 85) is `<m>\beta</m>`.
- **Lists of sigla** ("P = Scholia in P …", PDF 78, 82) are one `p` per siglum, as ch5 does. The
  printed "=" is written with spaces around it.
- **Heiberg's numbers of scholia** ("XI. Nos. 33, 35", "X. No. 269") are plain text with no XREF,
  because they point into Heiberg's vol. V, not into the *Elements*. Citations of propositions
  of the *Elements* carry XREF comments in ch5's form (Volume II for Books III–IX, Volume III for
  Books X–XIII, `book-1-propositions` for Book I).
- **Latin in italic** (vulgo, editio princeps, op. cit.) and the Latin titles quoted in roman are
  `<foreign xml:lang="la">`. The quoted Latin titles are also inside `q`.
- **Small capitals** (MSS., A.D., Book numerals, shelfmarks such as "III B, 4", "XXVIII, 2") are
  written as ordinary capitals, as conventions.md says.
- "Schol. Vat." and "Schol. Vind." are `<term>` where they are introduced as "the convenient
  abbreviations" (PDF 78).

## For the reviewer: superscript figures on PDF 84–85 (unsettled)

At this scan's resolution, even at 1200 dpi, the superscript old-style figures 2 and 3 look much
alike. I read each one by its shape: a flat foot means 2, a hooked or doubled shape means 3. Where
the shape did not decide, I took the reading that fits the argument. Each place has a comment in
the source. Please check these against a better copy:

- PDF 84, "V², V³ are the work of the copyist": fairly clear.
- PDF 84, "V³ and V⁴ are later than 13th—14th c.": hook shape, taken as 3.
- PDF 84, "VI. No. 20 of V² (in the text)": the shape looks more like 3, but the sentence says V³
  is not in f, so I wrote 2. **This is the one that changes the sense.**
- PDF 84, "F² (later scholia in F)" and PDF 85, "F² (scholia in a later hand in F)": taken as 2.
- PDF 84, "besides P³ (a quite late hand …), two late hands (P²)": taken as 3 and 2. Neither is
  certain.
- PDF 85, "b², B², b³ and B³": only B² is clearly 2. The others are uncertain.
- PDF 85, "As B³ … of b³, B³ must … in B³ are in b … in B³ which": all taken as 3.
- PDF 85, "Further, B² are earlier than Theodorus Cabasilas, who certainly himself wrote B³ as
  well as b² and b³": read 2, 3, 2, 3. Uncertain. As read, the sentence seems to conflict with
  "By the same hand (Theodorus Cabasilas) are also … B²". That conflict may come from my reading
  of the figures, so I have not marked it "As printed".

## Possible oddities in the original (kept as printed, not marked as misprints)

- PDF 82: "Schol. Vind. include scholia found in Vᵃq. l is nearly related to q". The next
  sentence speaks of "the three MSS. Vᵃql", so one might expect "Vᵃql." here. The page clearly
  prints "Vᵃq." followed by "l is". I left it unmarked because it is not plainly wrong.
- PDF 82 and 84: "represented by Vl only" and "the same source as Vl" are printed as plain V and l.

## Other readings checked on zooms (where the OCR was wrong)

- PDF 77: "Kjøbenhavn" (OCR "Kjebenhavn"); the Greek γνωρίζεται, γνώμων, ἐντός.
- PDF 79: σχηματίζεσθαι; footnote "XIV. p. 658 sqq."; "III. p. 34, 5—8".
- PDF 80: "X. 54, 60" (OCR "§4"); ἐν τοῖς ἔμπροσθεν, τοῦ ἑτοίμου ἕνεκα. The breathing on ἑτοίμου
  is small but reads as rough.
- PDF 83: ἀπορίαι.
- PDF 85: "(end of 13th c.)" (Tesseract "13th.").
- PDF 86: "Rhein. Mus. XVIII." (OCR "XVII."); "Mutin. III B, 4 and II E, 9" (OCR "111 B, 4 and 1 E, 9").

## Page reference

- PDF 80, "see p. 60 above": this points to ch5, page 60 (PDF 73), the paragraph on the remaining
  lemmas in Book X (the lemma before X. 42). That paragraph has no `xml:id`, so it is written as
  printed with an XREF comment.

## Hyphenation joined

observations, Pythagoreans, unobjectionable, interpolation, condemned, commentary (×2),
immediately, arrangement(s), incorrect, knowledge, concerned, Commandinus, cognitionem. None of
these words is hyphenated mid-line elsewhere in the chapter.
