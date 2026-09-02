# Worked example: page "q113" (Master Index, plate BAXplate23)

This is a real handwritten page from this author, paired with its verified-correct transcription.
Use it to calibrate tone and edge-case handling — not just letterforms.

- Handwritten source: `assets/q113-handwritten-sample.jpg`
- Correct transcription: `assets/q113-ground-truth.tsv`

## What the page looks like

A typed template (filename / Sample_ID columns) is pre-printed on the page. The author writes the
species name by hand next to each printed Sample_ID, then marks each row in one of two ways:

1. **A checkmark (✓) after the species name** — the entry is finished/annotated. This becomes
   `Annotation Completion = Yes`, and the row has no Notes.
2. **No checkmark, plus extra handwritten shorthand below/beside the name** (e.g.
   `255 CDC 50, 255 CA 25, 25R COC10`) — the entry is still open. This becomes
   `Annotation Completion = No`, and the shorthand goes verbatim (expanded per the glossary only in
   your own understanding, not by rewriting the shorthand itself) into the Notes column.

## Rules this author's transcription style follows — apply these to every page, not just this one

- **A strikethrough on the printed Sample_ID prefix (e.g. `P2-A1`) is a "already checked off my
  list" mark by the author, not a content deletion.** It does not mean the row should be dropped
  or that the ID is wrong — carry the row through normally. Contrast this with content that is
  struck through *within* a note or structure (e.g. a scratched-out fragment value or an aborted
  chemical-structure sketch) — that content genuinely means "ignore this," per the author's own
  instruction ("Don't include information that has been scratched out").
- **When a digit or short numeric run is genuinely ambiguous, say so — don't silently pick one
  reading.** Row `P2_C1_BAX1836` has a margin note where the digits could be read two ways; the
  correct transcription keeps both candidate readings and flags them as uncertain rather than
  committing to a guess: `margin note: 24R 255 GA 3,12,10 / 3,7,12,1 (digits uncertain)`. This
  matters more than looking decisive — a wrong confident guess corrupts downstream data, while a
  flagged ambiguity lets a human resolve it in seconds.
- **Species/sample-type suffixes are part of the name, not separate fields**, e.g. "Eastern Emu L"
  and "Eastern Emu K" are two distinct samples from the same species (different letter suffix
  distinguishes individuals/replicates) — keep the suffix attached to the name exactly as written.
- **Numeric shorthand notes are a sequence of `<compound-or-locant> <value>` pairs**, comma
  separated, e.g. `CDC 78, 16a 21, CA 0.4`. Preserve this exact shape in the Notes column — don't
  reformat into prose, and don't drop a value because you're not 100% sure what it means; if
  unsure what a token means (not just how it's spelled), that's a case to ask about, not guess.
- **A "(Blank)" species entry is a real, intentional row** (a blank/control well) — transcribe it
  as `(Blank)`, not as missing data.
