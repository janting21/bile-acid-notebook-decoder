# Worked example: Master Index, taxonomic-checklist variant (pages 1–2)

This pairs pages 1–2 of the 179-page Master Index (Fossils → Invertebrates → Agnatha →
early Chondrichthyes) with a lab-verified ground-truth transcription of the same pages.

- Verified reference transcription: `assets/master-index-taxonomic-groundtruth.csv`
- Ground-truth columns: `Page(sheet), section, BAX_number, name, sample_type, TLC, HPLC, SIRUS,
  APIES, nanoES, GCMS, NMR, num_samples, notes` — one column per technique, `X` if that cell was
  marked. This is a slightly different shape than the skill's usual `Processing_Method` single
  column; either shape is fine, but match the ground truth's *column names* (`SIRUS`, `GCMS`, not
  `SIMS`/`QE-MS`) if you produce a wide format.

## What a genuinely careful transcription of this section still got wrong

A full attempt at these two pages, done by an agent that had already read the glossary and the
q113 worked example, was checked line-by-line against the table above. Most of it was right —
species names, BAX numbers, and the plate-well-style rows all matched closely, including several
places where the agent correctly flagged uncertainty instead of guessing. But five real, repeated
error patterns emerged, all worth checking for specifically on this page type:

1. **Wrong technique-column names.** The agent labeled columns 3 and 6 "SIMS" and "QE-MS." The
   verified table shows they're **SIRUS** (Sirius) and **GC-MS** — both already-defined terms in
   the glossary's Instrumentation table, just not the ones that got used for this grid. This is
   now fixed in glossary.md directly; if you're ever unsure of the column set for this variant,
   the confirmed list is `TLC, HPLC, SIRUS, AP-ES, Nano ES, GC-MS, NMR`, in that order.
2. **False-positive technique marks near a black sample-type connector bar.** Rows like Brown
   Hagfish, Pacific Hagfish, Myxine limosa, Myxine hubbsoides, Spearnose chimaera, and Common
   Torpedo all had one or two *extra* technique columns (usually SIRUS and/or AP-ES) marked as
   "black-filled" that the verified table shows as blank. In every one of these cases the
   sample-type cell was also misread as "(black-filled cell)" instead of its actual text
   ("bile acid" in nearly every row in this section). The pattern: a black connector/grouping
   graphic near the sample-type column is being read as if its color extends into the next two
   grid columns. Read the sample-type text itself first, and don't extend a black mark's "filled"
   reading past the cell you can actually see it in.
3. **A continuation row's BAX number misread as an unrelated number.** The second ("intest")
   sample of Blue Spotted Stingray (BAX 1663 in both its rows in the verified table) was
   transcribed with BAX number 1023 — a different number entirely, not a plausible digit-swap of
   1663. When a row is clearly a same-specimen continuation, default to the shared BAX number
   rather than a freshly (and here, wrongly) read one.
4. **Dropped technique marks on a row that already had several.** Cow-nosed Ray has five marked
   columns (TLC, HPLC, SIRUS, Nano ES, GC-MS) in the verified table; the transcription only
   captured three (TLC, SIRUS, Nano ES), missing HPLC and GC-MS entirely. There's no single cause
   identified here — just a reminder that a row with many marks deserves the same careful
   column-by-column check as a row with few, rather than stopping once several are found.
5. **Two invented-looking additions that turned out not to be in the source at all**: an all-caps
   prefix on two species names ("SWA Atlantic Hagfish," "WNA Myxine limosa" — neither prefix
   exists in the verified table) and an inferred Latin binomial replacing a plain common name
   ("Rabbit Fish" became "Chimaera monstrosa (common name Rabbitfish noted)"). Both are now
   documented as standing cautions in glossary.md.

## What went right (worth preserving, not just the errors)

- Ambiguous species-epithet spellings were consistently flagged rather than guessed confidently,
  and in every case the verified spelling was close to (but not always exactly) one of the
  flagged candidates — e.g. "debleeni"/"dobleeni" flagged, verified spelling "debueni." Keep
  flagging cursive genus/species epithets you can't read with full confidence, even when you have
  a best guess.
- A flagged "possible faint QE-MS[/GC-MS] mark, too small to confirm" on Spotted Eagle Ray turned
  out to be correctly *not* marked in the verified table — the flag correctly avoided asserting a
  mark that wasn't really there.
- Tally-mark sample counts (e.g. "HH IIII" = 9, "IIII" = 4) were read correctly and matched the
  verified numeric values exactly.
