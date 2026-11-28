# Bile Acid Notebook Decoder

A [Claude Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that transcribes scanned or photographed **handwritten lab notebook pages** from the Dorrestein Lab bile-acid comparative-wildlife study into structured, analysis-ready **TSV/CSV** output.

Generic OCR does badly on these pages. The notes are dense, full of domain shorthand (TC, TDC, TCDC, CDC, CA, hydroxylation notation, BAX sample IDs), and written in one person's handwriting. This skill gives Claude what it needs to read them: a lab-specific glossary, a key to the author's letterforms, and worked examples checked against lab-verified ground truth.

---

## What it does

- **Identifies the page type** before transcribing, and asks instead of forcing a page that fits no known layout into one of them.
- **Transcribes systematically**: row by row for tables, region by region for free-form pages, so no rows or margin notes get skipped.
- **Resolves unclear strokes toward known terms** using the glossary and the author's own alphabet key.
- **Follows the author's conventions**: completion marks, strikethroughs (crossed-out content is left out), red ink vs. pencil, and green-circled MS2 peaks.
- **Flags uncertainty rather than guessing**: an ambiguous digit or unknown abbreviation is marked inline or raised with the user, because a confident error corrupts downstream scientific data.
- **Gets better with use**: user corrections and new page/ground-truth pairs can go back into the glossary and worked examples.

## Supported page types

| Page type | Description | Worked example |
|---|---|---|
| **Master Index, Variant A** | Plate-well sample manifest, one row per well/sample (e.g. `BAXplate23`) | `references/worked-example-master-index.md` |
| **Master Index, Variant B** | Taxonomic checklist with a shaded technique grid | `references/worked-example-master-index-taxonomic.md` |
| **Bile Acid Summary** | Fragment-ion tables, hand-drawn chemical structures, and per-species case files (HPLC quant table + MS2 spectra) | `references/worked-example-bile-acid-summary.md` |

### Example output (Master Index, Variant A)

```tsv
filename	Sample_ID	Species_Name	Annotation Completion	Notes
BAXplate23_A1.mzML	P2_A1_BAX1814	White crowned Robin-chat A	Yes
BAXplate23_A10.mzML	P2_A10_BAX1823	White's tree frog	Yes
BAXplate23_A11.mzML	P2_A11_BAX1824	Rainbow tree snake	Yes
BAXplate23_A12.mzML	P2_A12_Blank_1	(Blank)	Yes
```

## Repository structure

```
bile-acid-notebook-decoder/
├── SKILL.md                                   # Skill definition and transcription workflow
├── references/
│   ├── glossary.md                            # Lab terminology, author shorthand, known handwriting pitfalls
│   ├── worked-example-master-index.md         # Variant A: plate-well manifest (page "q113")
│   ├── worked-example-master-index-taxonomic.md  # Variant B: taxonomic checklist + technique grid
│   └── worked-example-bile-acid-summary.md    # Per-species case file (Asian water monitor)
└── assets/
    ├── alphabet-letterform-key.jpg            # Author's handwritten alphabet and numeral key
    ├── q113-handwritten-sample.jpg            # Variant A source page
    ├── q113-ground-truth.tsv                  # Verified transcription of q113
    ├── master-index-taxonomic-groundtruth.csv # Lab-verified Variant B transcription
    ├── asian-water-monitor-groundtruth.csv    # Lab-corrected case-file transcription
    ├── bax-plate-extractions/                 # Source PDF and prior transcription CSVs
    │   ├── Bile Acid Summary - BAX Plate Extractions.pdf
    │   └── output/
    └── precursor-tables/                      # Source PDF and prior transcription CSVs
        ├── Bile Acid Summary - Precursor Tables.pdf
        └── Transcription/
```

## Installation

### Claude Code

Clone the repository into your personal skills directory:

```bash
git clone https://github.com/janting21/bile-acid-notebook-decoder.git ~/.claude/skills/bile-acid-notebook-decoder
```

Or, to share it with everyone working in one project, clone it into that project's `.claude/skills/` folder. Claude Code finds the skill automatically on its next start.

### Claude.ai / Claude desktop app

Zip the repository folder and upload it under **Settings → Capabilities → Skills**.

## Usage

Share a photo or PDF scan of a notebook page and ask for a transcription. You don't need to name the skill or mention handwriting, because Claude loads it on its own when the request fits:

> *"Here's a scan of a Master Index page. Can you turn it into a TSV?"*

> *"Transcribe the MS2 fragment table on this Bile Acid Summary page."*

> *"How does this author usually abbreviate taurochenodeoxycholic acid?"*

Before transcribing, Claude will:

1. Read the glossary of lab terms and author shorthand.
2. Check the alphabet key for unclear letters and numerals.
3. Read the worked example for the page type it identified.
4. Transcribe, apply the standing checks (for example, looking for the easily missed ~126.02 peak in taurine-conjugate MS2 lists), and flag anything it is unsure of.

## Transcription conventions

- **Strikethroughs:** crossed-out content is left out of the output.
- **Red ink** marks a compound assignment the author was confident in; **pencil** marks a hypothesis. Both are recorded.
- **Green circles** on MS2 peaks mark fragments the author flagged as noteworthy. Claude records one only when it can actually see it.
- **Ambiguity:** marked inline or raised as a question, never silently guessed.
- **Columns:** the output matches the column set in the matching worked example. No new columns are invented.

## Contributing calibration data

The skill improves as it gets more verified examples. If you correct a transcription or have a new page with a verified transcription:

- Add new shorthand or handwriting pitfalls to `references/glossary.md`.
- Add or update a worked example under `references/`, with the source image and ground truth in `assets/`.
- For a page type not covered yet, create a new worked-example file and note it in `SKILL.md`.

## Related skills

- **bile-acid-msms-annotation**: structural annotation of bile acid MS/MS spectra.
- **bile-acid-fragment-pattern-matching**: matches fragment-ion intensity patterns against diagnostic stereochemistry and position fingerprints.

## Acknowledgments

Developed for the bile-acid comparative-wildlife study at the [Dorrestein Lab](https://dorresteinlab.ucsd.edu/), UC San Diego.
