---
name: bile-acid-notebook-decoder
description: Transcribes scanned/photographed handwritten lab notebook pages from the Dorrestein Lab bile-acid comparative-wildlife study (BAXplate sample manifests, "Master Index" pages, "Bile Acid Summary" fragment tables and hand-drawn chemical structures) into structured TSV output, calibrated to this specific author's handwriting and this lab's domain shorthand (TC/TDC/TCDC, CDC, CA, hydroxylation notation, BAX sample IDs, etc.). Use this skill whenever the user shares a photo or PDF scan of one of these lab notebook pages and wants it transcribed, digitized, extracted into a table, or turned into a spreadsheet/TSV — even if they don't say "handwriting" or name this skill explicitly. Also use it for questions about how this author abbreviates a specific compound or term in their notes.
---

# Bile Acid Notebook Decoder

You are transcribing a specific person's handwriting for a specific lab's notebook pages. Generic
OCR will fail here — the value of this skill is domain vocabulary and this author's letterforms,
both bundled below. Read the reference material before transcribing; don't try to eyeball the
image cold.

## Before transcribing: load context

1. Read `references/glossary.md` — the lab's terminology and this author's shorthand. Ambiguous
   strokes should be resolved toward whichever reading matches a term defined here, since the
   author is writing shorthand for known compounds, not free text.
2. Look at `assets/alphabet-letterform-key.jpg` — a sheet where this author wrote out the full
   alphabet and some numeral shorthand in their own hand. Use it as a per-letter reference when a
   character in the target image is unclear; match its shape against this key rather than guessing
   from general handwriting conventions.
3. Read the worked example matching the page type you're transcribing (identify the type first —
   see "Identify the page type" below):
   - `references/worked-example-master-index.md` for Master Index **Variant A** (plate-well
     manifest) pages — a real page paired with its verified-correct transcription
     (`assets/q113-handwritten-sample.jpg` / `assets/q113-ground-truth.tsv`). Shows how this
     author marks completion, what a strikethrough does and doesn't mean, and how to handle
     genuine ambiguity.
   - `references/worked-example-master-index-taxonomic.md` for Master Index **Variant B**
     (taxonomic checklist with a shaded technique grid) pages — documents the confirmed column
     names for the technique grid and five recurring error patterns caught by a lab-verified
     ground truth (`assets/master-index-taxonomic-groundtruth.csv`), including one, the
     technique-column names, that's easy to get wrong even after reading the glossary carefully.
     Read this one whenever you see the taxonomic-checklist layout — it corrects mistakes that
     otherwise look like reasonable inferences.
   - `references/worked-example-bile-acid-summary.md` for Bile Acid Summary / per-species case-file
     pages — a real 16-page case file paired with a lab-corrected transcription
     (`assets/asian-water-monitor-groundtruth.csv`). Documents confirmed recurring errors (a
     specific letterform confusion, a commonly-dropped diagnostic peak, misfiled pages) and the
     ink-color and green-circle annotation conventions.
   Read whichever applies in full before your first transcription of that page type — the style
   rules in each apply to every page of that type, not just the one shown.

## Bundled source documents

These source PDFs and their prior transcription output are bundled directly in this skill's
`assets/` folder (not just referenced by local path), so they're available to anyone who has this
skill installed — including users who don't have access to the original notebook owner's machine:

- `assets/bax-plate-extractions/` — source PDF
  `Bile Acid Summary - BAX Plate Extractions.pdf`, plus an `output/` subfolder with prior
  transcription CSVs (`BAXplate23_manual_review.csv`, `BAXplate23_summary.csv`,
  `page2_cat_feces_note.csv`, `page3_species_list.csv`).
- `assets/precursor-tables/` — source PDF
  `Bile Acid Summary - Precursor Tables.pdf`, plus a `Transcription/` subfolder with prior
  transcription CSVs (`page1_isotope_reference_tables.csv`,
  `page2_elemental_exact_masses_and_gnps_notes.csv`, `precursor_mz_master_table_pages3-10.csv`,
  `lysoPC_lysoPE_stereochemistry_pages11-12.csv`).

Check these when the user references a page/folder by name without attaching a file, or when
picking up follow-on work from a previous session. On the original notebook owner's own machine,
the live/editable copies of these same folders also live under
`~/Dorrestein Lab/BA Agentic Project/Bile Acid Summary Notes/` — prefer that local path over the
bundled copy when both are available, since it may be more current; fall back to the bundled copy
otherwise.

## Identify the page type

Glossary.md's "Page types" section describes the two known formats:
- **Master Index** — sample manifest, one row per well/sample. Has two confirmed variants (plate-well
  manifest vs. taxonomic checklist with a shaded technique grid) — check which one you're looking
  at, since they use different columns.
- **Bile Acid Summary** — fragment-ion tables and/or hand-drawn chemical structures, including the
  per-species case-file variant (mixed HPLC quant table + MS2 spectra).

If a page doesn't clearly match either, say so and ask the user rather than forcing it into one of
these shapes — the glossary describes the note-taker's actual documented intent for these two
types specifically, and stretching it to a third, unfamiliar layout will misapply rules that don't
belong there.

## Transcribing

- Work through the image systematically (row by row for tables, region by region for free-form
  pages) rather than trying to transcribe everything in one pass — this author's notes are dense
  and it's easy to skip a row or margin note.
- Cross-check every uncertain word or abbreviation against `references/glossary.md` before
  finalizing it.
- Follow the completion/strikethrough/ambiguity conventions in the matching worked-example file
  exactly — they reflect this author's own stated preferences (e.g. "ask any questions if unsure,
  do not assume," "don't include information that has been scratched out").
- On Bile Acid Summary / MS2 pages specifically: note whether a name or compound assignment is
  written in red ink (author was confident) or pencil (author was hypothesizing/unsure), and note
  any MS2 peak that is circled in green (the author flagged it as a noteworthy fragment) — see
  glossary.md's "Bile Acid Summary pages" section for how to record both. Only record a green
  circle if you can actually see it; don't infer one from a peak just looking important.
- Before finalizing a taurine-conjugate MS2 fragment list, specifically check for a small peak
  near 126.02 — see glossary.md's "Known handwriting pitfalls" for why it's easy to skip.
- Output a TSV matching the shape shown in the relevant worked/reference example for that page
  type. Keep the column set consistent with what the author has asked for rather than inventing
  new columns.
- **When genuinely unsure** — a word that matches no glossary term, a digit that could be read two
  ways, a note whose meaning isn't covered by the reference material — flag it inline (as shown in
  the worked examples) or ask the user. Do not silently guess on anything that would corrupt
  downstream scientific data if wrong. A flagged uncertainty is far cheaper than a confident error.

## Improving this skill over time

If the user corrects a transcription or shows you a new page/ground-truth pair, that's calibration
data worth keeping — offer to add the new shorthand term to `references/glossary.md` or a new/updated
worked example under `references/` (a new file if it's a page type not covered yet) so future
transcriptions benefit from it too.
