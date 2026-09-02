# Worked example: Asian Water Monitor case file (Bile Acid Summary / per-species variant)

This pairs a real per-species notebook (16 pages, `Varanus salvator`, notebook #1829) with a
lab-reviewed transcription, corrected against the author's own review notes
(`Common Errors.pdf`, not bundled here — the corrections below are already folded in).

- Corrected reference transcription: `assets/asian-water-monitor-groundtruth.csv`
- Schema: `Page, Block_Type, Precursor_mz, RT_min, Compound_Assignment, Fragment_mz_list, Flagged_Peaks, Notes`

## What this page type looks like

Page 1 is usually a separate HPLC quantitation table (Time/Area/peak-ID/concentration) — a
different shape than everything after it, so it can get its own output file rather than being
forced into the fragment-spectrum schema. The rest of the pages are typically:
- A **TIC** (total ion chromatogram) overview page, with retention-time peaks each labeled with a
  compound name in red ink (confident) or pencil (hypothesis).
- Individual **MS2** stick-spectrum blocks: a precursor m/z, a retention time, a compound name,
  and a list of fragment ion m/z values read off the plotted spectrum.
- Occasional **XIC** (extracted-ion chromatogram) blocks showing where a specific mass elutes
  across the run, without a full fragment list.

## Real errors this case file surfaced — apply these as standing checks, not trivia

- **"OVA" is never correct — it's always "DVA."** Every instance of a red-ink label that looked
  like it started with O was actually the compound DVA (see glossary.md). This is a systematic
  D/O letterform confusion for this author, not a one-off misread.
- **A ~126.02 fragment peak was dropped from multiple fragment lists.** It's a real, diagnostic
  taurine fragment ion that shows up in most taurine-conjugate spectra — see glossary.md's "Known
  handwriting pitfalls" for why it's easy to miss and when to specifically check for it.
- **A peak was once marked as circled/flagged when it actually wasn't in the source.** Confidence
  in a "special peak" flag should come from actually seeing the green circle, not from assuming a
  peak looks important enough that it probably was marked.
- **A method note's gradient time was misread ("10' gradient" instead of "12' gradient").** A
  small digit in a printed/handwritten method note is just as worth double-checking as a
  fragment value — don't assume prose-like text is lower-risk than a numeric table.
- **Pages can be misfiled.** Two pages in this same source PDF (15–16) turned out to belong to a
  completely different specimen (a different notebook number, a different species). If a page's
  species header, notebook number, or sample ID suddenly changes mid-document, don't assume it's
  the same case — flag it and keep it in a separate output rather than merging it in.
- **Annotation codes without a clear meaning appear often** (e.g. "1.5m," "650K," "2.1m," "220m"
  next to a compound name) — these aren't in the glossary and their meaning isn't confirmed
  (possibly collision energy or peak intensity). Transcribe them as written and flag them as
  unresolved rather than inventing an interpretation.
- **A block can appear on the page out of chronological RT order relative to its neighbors** —
  transcribe blocks in the order/position they appear on the page rather than resequencing by
  retention time, and note when the order looks unusual.
