# Domain Glossary & Notebook Shorthand

Source: "Domain Glossary & Context.pdf" (Dorrestein Lab / Agentic BA project). This is the
vocabulary the notebook author draws on — use it to resolve ambiguous strokes. If a squiggle
could be read two ways, prefer the reading that matches a term defined here over one that doesn't.

## Notebook context

The notebooks are a combined lab log for a large comparative-wildlife bile acid study
(contributions from Lee Haegy's library and Geoffrey Haslewood's bile acid samples). Pages fall
into a few recurring types — identify which type a page is before transcribing, since each has
its own expected output shape (see "Page types" below).

## Instrumentation / technique terms

| Term | Full name | Notes |
|---|---|---|
| TLC | Thin-Layer Chromatography | |
| HPLC | High-Performance Liquid Chromatography | |
| Sirius | SIRIUS (software) | MS/MS formula & structure ID tool |
| API ES | Atmospheric Pressure Ionization Electrospray | |
| Nano ES | Nano-electrospray Ionization | |
| GC-MS | Gas Chromatography-Mass Spectrometry | |
| NMR | Nuclear Magnetic Resonance | |
| QTOF(+) | Quadrupole Time-of-Flight, positive ion mode | |
| Orbitrap MS | Orbitrap Mass Spectrometry | |
| QTOF LCMS | QTOF liquid chromatography-MS | |
| QTOF MS/MS | QTOF tandem MS | |
| HPLC System Silver | Lab-internal name for a specific HPLC system | Distinguishes from other named systems |
| Thermo Fisher Vanquish UHPLC | Vanquish-series UHPLC | |
| Acetonitrile (ACN) | Mobile-phase solvent | |
| Thermo Fisher Q-Exactive Orbitrap MS | High-res Orbitrap MS/MS instrument | |

## Lipid / background-contaminant terms

| Term | Full name | Notes |
|---|---|---|
| PC | Phosphatidylcholine | Common lipid background/interference in bile acid MS |
| PEG | Polyethylene Glycol | Common background contaminant/adduct source |
| Lipid PC | Phosphatidylcholine (lipid class) | Same as PC |
| Lyso-PC | Lysophosphatidylcholine | |
| Dioctyl phthalate (DOP) | Plasticizer contaminant | Recurring background ion near m/z ~391; NOT a bile acid analyte |

## Bile acid structural shorthand — the core vocabulary for disambiguation

| Term | Full name | Notebook shorthand seen | Meaning |
|---|---|---|---|
| Taurine monohydroxy | Taurine-conjugated, monohydroxy bile acid | | One OH group + taurine conjugate |
| Taurine Dihydroxy Fragments | Taurine-conjugated, dihydroxy bile acid MS/MS fragments | | Two OH groups |
| Steranes | Steranes | | Saturated tetracyclic hydrocarbons, structural marker |
| Trihydroxy | Trihydroxy bile acid | | Three OH groups (e.g. cholic acid) |
| Glycine Conjugates | Glycine-conjugated bile acids | | e.g. glycocholic acid |
| Ketone | Keto (oxo) bile acid | | C=O group, often from OH oxidation |
| Aceto Bile Acids | Acetylated bile acids | | One or more CH3CO- groups |
| Dihydroxy | Dihydroxy bile acid | | e.g. chenodeoxycholic, deoxycholic acid |
| Conjugated 3,7,12 Fragments | Fragments conjugated at C-3, C-7, C-12 | | Position on steroid nucleus |
| Ether Adduct | Ether adduct ion | | MS adduct via ether linkage/solvent |
| **Taurocholate** | Taurocholate / taurocholic acid | **TC, Tauro C, TauroC** | Taurine conjugate of cholic acid (major primary conjugated BA) |
| **Taurodeoxycholate** | Taurodeoxycholate / taurodeoxycholic acid | **TDC** | Taurine conjugate of deoxycholic acid |
| **Taurochenodeoxycholate** | Taurochenodeoxycholate / taurochenodeoxycholic acid | **TCDC, TODC** | Taurine conjugate of chenodeoxycholic acid |
| Hydroxy Monoketone | Hydroxy-monoketone bile acid | | One OH + one ketone |
| C27oic Dihydroxy | C27 dihydroxy bile acid (carboxylic acid) | | Biosynthetic precursor to C24 bile acids |
| C27oic(OH)3 | C27 trihydroxy bile acid | | Upstream precursor to C24 bile acids |
| C26ol(OH)4SO4 | C26 tetrahydroxy bile alcohol sulfate | | Bile alcohol sulfate end product |
| Δ C24oic(OH)2•Tau•NH3 | Unsaturated dihydroxy taurine-conjugated C24 BA, ammonium adduct | | [M+NH4]+ in MS |
| Mono/Di/Tri/Tetra/Penta-hydroxy | Hydroxylation degree nomenclature | | Number of OH groups (1–5) on steroid nucleus |
| **Varanic acid** | Varanic acid | **VA** | A monitor-lizard-specific (Varanidae) bile alcohol/acid — expect this term specifically in Varanus (monitor lizard) case files, not general samples |
| **(24R,25R)-DVA** | (3α,7α,12α,24-tetrahydroxy-5β-cholestan-27-oic acid) | **DVA** | A 27-carbon intermediate and stereoisomer related to varanic acid. **"OVA" is not a real term in this author's notes** — confirmed via annotator review that every instance is DVA misread as OVA (this author's D and O are easy to confuse; check the alphabet letterform key). If you see "OVA," it is DVA. |

**Other frequent shorthand seen in raw notes (from worked example, not yet in the formal
glossary table — treat as confirmed vocabulary):**
- `CDC` = chenodeoxycholate/chenodeoxycholic acid family
- `CA` = cholate/cholic acid family
- `16a`, `15a`, `23R`, `24R` = positional/stereochemical locants (hydroxyl or substituent position,
  α/R stereochemistry) attached to a numeric value (often a percentage or peak intensity)
- `C21 BAs`, `C24oic(OH)n-tau` etc. = carbon-count / hydroxylation / conjugation naming for a bile
  acid, per the "Mono/Di/Tri/Tetra/Penta-hydroxy" convention above
- A number followed immediately by a compound abbreviation (e.g. `27 CDC 54`) generally reads as
  `<count/ID> <compound> <value>` — a running tally of compound mentions with an associated
  percentage/intensity, comma-separated when several appear on one line

When a stroke is ambiguous, check whether either candidate reading matches a term in this table
(or the pattern above) — the one that does is almost always correct, since this author is writing
shorthand for a specific known compound, not a free-form word.

## Known handwriting pitfalls (confirmed by annotator review, not guessed)

These aren't hypothetical — each one was caught by comparing a real transcription against the
author's own correction. Treat them as standing checks, not one-off trivia:

- **Digit pairs this author's handwriting makes genuinely ambiguous: 2↔8, 8↔9, and 0↔2.**
  Confirmed misreads include `55.21`→`55.81`, `492.2871`→`498.2871`, `516.29`→`518.29`,
  `189.14`→`199.14`, and `297.20`→`297.22`. When a digit could plausibly be either member of one
  of these pairs, don't just pick the more "normal-looking" number — cross-check it against
  neighboring values in the same series (e.g. a fragment ladder should decrement by a consistent
  mass loss; a value that breaks the pattern by exactly the 2/8, 8/9, or 0/2 swap is a strong
  signal you've misread it) or flag it as ambiguous rather than silently choosing.
- **D vs. O are easy to confuse in this author's hand.** "DVA" (see glossary entry above) has
  repeatedly been misread as "OVA," which isn't a real term. If a word starting with what looks
  like O doesn't match anything in the glossary but the D-reading does, prefer the D-reading.
- **A fragment ion around 126.02 is easy to skip entirely when transcribing an MS2 stick-spectrum
  peak list** — it's been dropped from the fragment list multiple times in review (e.g.
  `121.10, 135.07` should have included it: `121.10, 126.02, 135.07`). This value is diagnostically
  meaningful, not incidental: 126.02 m/z corresponds to a taurine-specific fragment ion
  (C2H4NO3S+), so it recurs in nearly every taurine-conjugated bile acid MS2 spectrum, usually as a
  smaller peak sitting close to the tall ~121.10 peak — easy to visually merge with its neighbor.
  When transcribing any taurine-conjugate spectrum (compound name contains "Tau"), specifically
  check for a peak near 126.02 before finalizing the fragment list.
- **Don't mark a peak as circled/flagged unless you can actually see the circle.** A prior
  transcription claimed a peak (79.05) was circled in the source when it wasn't — an overzealous
  flag is its own kind of error, not a safe default. Only note a peak as flagged/special (see the
  green-circle convention below) when the mark is actually visible.
- **On Master Index taxonomic-checklist pages (Variant B), a black connector/grouping bar drawn
  near the `Sample_Type` column tends to get over-read two ways at once: (1) it replaces the
  actual sample-type text ("bile acid" is the default/most common value in this section) with a
  generic "black-filled cell" note, and (2) its color gets carried sideways into the SIRUS and/or
  AP-ES technique columns as a false "marked" reading, when a ground-truth check showed those
  columns were actually blank.** Confirmed repeatedly in the Agnatha/Myxinidae/Chimaera block
  (e.g. Brown Hagfish, Pacific Hagfish, Myxine limosa, Myxine hubbsoides, Spearnose chimaera,
  Common Torpedo). When you see a black mark that looks like it's touching the sample-type cell,
  treat it as a row-grouping/connector element first — try to actually read the sample-type text
  underneath or beside it — and don't assume it also marks the neighboring SIRUS/AP-ES cells
  filled unless you can see shading distinctly inside those specific cell boundaries.
- **A continuation row for the same specimen (a "2nd sample", different tissue, etc. from the same
  BAX entry) should keep the same BAX number as the first row of that group, not a new one you
  read off a faint or absent digit nearby.** A ground-truth check caught a continuation row's BAX
  number misread as a completely different number (1663 read as 1023) — when a row is clearly a
  continuation (same species name, or explicit "2nd/3rd/4th sample" language) and its own BAX
  number is unclear or blank, default to the group's shared number rather than guessing a new one.
- **`Num_Samples` cells are not always tally marks.** They're often a plain typed or handwritten
  numeral (e.g. `12`, `8`) instead of hashmarks — read what's actually there rather than assuming
  tally-mark form because other nearby rows use tallies.
- **Don't expand a common name into an inferred scientific/Latin binomial that isn't actually
  written on the page** (e.g. writing "Chimaera monstrosa" for a row that just says "Rabbit
  Fish") — even when the inference is scientifically reasonable, it's not what the author wrote,
  and it makes the transcription harder to trust against the source. Transcribe the name as
  written; a genuinely known common-name/species mapping belongs in a Notes field, not as a
  replacement for the written text.
- **A short, all-caps prefix glued onto a species name that doesn't appear in any known naming
  convention (e.g. "SWA Atlantic Hagfish," "WNA Myxine limosa") is more likely a misread stray
  mark than a real prefix.** A ground-truth check found neither prefix was real. If a prefix-like
  fragment doesn't match anything in the glossary and isn't a documented convention, treat it as
  a possible misread rather than folding it into the name — flag it instead.

## Page types and their expected output

### Master Index pages
"Master Index" covers two layouts confirmed in practice — check which one you're looking at before
picking a column shape; don't assume every Master Index page matches the first one just because
it's the documented worked example.

**Variant A — plate-well manifest** (the layout in `references/worked-example-master-index.md`):
a printed/typed template column on the left (filename, Sample_ID, Species_Name, Annotation
Completion, Notes headers) mapping LC-MS plate wells (e.g. `BAXplate23_A1.mzML`) to species. The
handwritten content is layered on top of or beside it — species common names, a checkmark or
"Yes"/"No" for completion, and freeform margin notes (often numeric compound shorthand per above).

Output columns: `filename, Sample_ID, Species_Name, Annotation_Completion, Notes` — one row per
sample.

**Variant B — taxonomic checklist** (confirmed present in the first pages of the full 179-page
Master Index document): organized by taxonomic group (Fossils, Invertebrates, Agnatha,
Chondrichthyes, bony fishes, etc.) rather than by plate well. Each row has a BAX number and
species name, plus a 7-column grid where a shaded cell marks which analytical technique was run
on that sample. **The seven columns, confirmed against a lab-verified ground-truth transcription
of pages 1–2, are: `TLC, HPLC, SIRUS, AP-ES, Nano ES, GC-MS, NMR`** — note that positions 3 and 6
are **SIRUS (the Sirius software, already in the Instrumentation table above) and GC-MS**, not
"SIMS" or "QE-MS" as earlier drafts of this skill guessed. Both of those guessed names are
plausible-sounding instrument terms, which is exactly why they're a trap — always use the
confirmed column list above, not an inferred one. Red shading is the documented convention;
black-filled cells also appear but their meaning is not defined anywhere in this glossary —
record which cells are filled/colored without guessing what an undocumented color means. Rows
can form multi-row "staircase" shading blocks spanning several samples — read the image
carefully (zoom in if needed) to get the per-row boundary right rather than eyeballing it.

Output columns: `Page, BAX_Number, Taxonomic_Group, Species_Name, Sample_Type, Processing_Method,
Num_Samples, Notes` — one row per sample, with `Processing_Method` listing which technique
column(s) were shaded (noting the color, e.g. "HPLC (black)" vs "HPLC (red)" if it's not red).
See `references/worked-example-master-index-taxonomic.md` for a full worked case with confirmed
errors from this variant specifically.

In both variants: if a reading is genuinely unsure, flag it or ask rather than guessing — do not
assume.

### Bile Acid Summary pages
Fragment-ion tables, hand-drawn chemical structures, and reaction-mechanism sketches (e.g.
McLafferty rearrangements) tracing how a bile acid conjugate fragments in the mass spectrometer.
Also contains printed reference tables of exact/isotopic masses used as a lookup key. Per-species
case files (e.g. a specific animal's dedicated notebook pages) are a variant of this page type,
usually a mix of an HPLC quantitation table plus a series of individual MS2 fragment spectra —
see `references/worked-example-bile-acid-summary.md` for a full worked case.

**Output:** a TSV recording the fragment data. The schema that has worked well in practice, one
row per spectrum/chromatogram block:
`Page, Block_Type, Precursor_mz, RT_min, Compound_Assignment, Fragment_mz_list, Flagged_Peaks, Notes`
(`Block_Type` is one of MS2 / XIC / TIC / Method / Margin_note; use `NA` for fields that don't
apply to a given block type, e.g. `RT_min` for a Method note). For hand-drawn chemical structures
specifically, convert them to SMILES notation, preserving the ring lettering (A, B, C, D) and
charge annotations from the sketch. Do not include anything that has been scratched/crossed out in
the source.

**Two annotation conventions specific to these pages that carry real meaning — always capture them:**
- **Ink color / medium on a species or compound name is a confidence signal from the author,
  not just a stylistic choice: red ink means they were confident in that identification; pencil
  means it's a hypothesis or something they weren't sure of yet.** Note which one was used
  (e.g. in the Notes column, or a dedicated confidence field) rather than dropping this
  distinction — it tells a reader how much to trust the call.
- **A peak circled in green on an MS2 spectrum means the annotator personally flagged that
  fragment as noteworthy/special** (not the same as an ambiguous-reading flag you'd add yourself).
  Record these in the `Flagged_Peaks` column. Only record a peak as circled if you can actually
  see the mark — see "Known handwriting pitfalls" above for why overclaiming a circle is its own
  failure mode.
