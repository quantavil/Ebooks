# Project: target-study-vault

## Overview
Target publication banking exam practice vault — 593 PDFs. Heavy on practice sets for Reasoning (puzzles, syllogisms), Quant (DI, percentage, practice sets), English (RC, error detection, fillers, para jumbles), and GK (banking awareness, static GK). Progress tracked in `banking_progress.json`. Uses same `banking-prep` skill tool.

## Structure
├── english/             # 111 PDFs — practice-oriented
│   ├── 50 Questions Set *         # Mixed 50-question sets
│   ├── CT Set *                   # Cloze test sets (1–10)
│   ├── Error Det Set *            # Error detection (1–11)
│   ├── Fillers Set *              # Fill in the blanks (1–7)
│   ├── PJ Set *                   # Para jumbles (1–13)
│   ├── PRACTICE SET *             # Mixed practice sets (multiple versions)
│   ├── RC Set *                   # Reading comprehension (1–10)
│   └── Word Order *               # Sentence rearrangement
├── gk/                  # 20 PDFs — static GK & banking awareness
│   ├── Banking: History, RBI, NPA, NPCI, Monetary Policy, Payment/SFBs
│   ├── Geography: Airports, Dams, Lakes, Ports, Power Plants, Temples
│   └── General: Reports/Indices, UN HQs, Important Days
├── quant/               # 154 PDFs — DI-heavy
│   ├── 50 Questions Set *         # Mixed 50-question sets
│   ├── DI 01–30                   # Prelims DI sets
│   ├── DI Set 01–11               # DI sets (alternate series)
│   ├── MAINS DI 1-170             # Mains-level DI (batches of 5)
│   ├── Percentage 01–10           # Percentage practice
│   ├── PRACTICE SET 1–30          # Mixed quant practice
│   ├── Quadratic Set, Set 1–7     # Quadratic equations & misc
│   └── Daily quant (9 Jan, 10 Jan, 11 Jan)
├── reasoning/           # 308 PDFs — puzzle-heavy
│   ├── MAINS LEVEL PUZZLE 1-165   # Mains-level puzzles (batches of 5)
│   ├── MAINS PUZZLE SET 1–60      # Mains puzzle sets
│   ├── PUZZLE SET 1–103           # Prelims puzzle sets
│   ├── Puzzle Set 1–10            # Alternate naming (lowercase)
│   ├── Set 01–14 / SET 1–14       # Mixed sets (multiple naming variants)
│   ├── Syllogism Set 1–2          # Syllogism practice
│   └── REASONING SET 1            # Mixed reasoning
└── banking_progress.json          # Auto-generated progress tracker

## Conventions
- Track progress via CLI tool, not manual edits
- Study order: Prelims-level sets first (PUZZLE SET, DI 01–30), then Mains-level
- Response style: terse during study sessions to save tokens; avoid LaTeX math delimiters ($) since the chat UI cannot render them
- PDF reading: read entire PDF at once if size < 1MB to avoid multi-turn overhead; if > 1MB, read in 10-20 page chunks (using pdftotext -f <start> -l <end>)
- Deduplication: the CLI tool automatically deduplicates text on-the-fly, keeping at most 2 occurrences of any line to save ~57% tokens.
- Many duplicate-named files with `(2)`, `(3)` suffixes — likely different versions, treat as separate PDFs

## Dependencies & Setup
- `pdftotext` + `pdfinfo` from `poppler-utils`
- CLI tool: `python3 /home/quantavil/Documents/Project/skills/banking-prep/scripts/banking_prep_tool.py`
- Run from this directory or pass `--dir /home/quantavil/Documents/Ebook/Target`

## Critical Information
- 308 reasoning PDFs — most are puzzle-heavy (seating, scheduling, floor-based). This is the largest category
- Naming is inconsistent — `PUZZLE SET - 10.pdf` vs `Puzzle Set 10.pdf` vs `Set - 10.pdf` vs `SET 10.pdf` can coexist. Use exact paths when referencing
- Some filenames have `(2)`, `(3)` duplicates — these are NOT identical files, they contain different content
- GK PDFs are reference material (static facts), not practice sets — read them, don't "solve" them

## Insights
- Reasoning section is structured: PUZZLE SET (prelims) → MAINS PUZZLE SET (mains) → MAINS LEVEL PUZZLE (advanced)
- Quant DI has 3 series: DI 01–30 (prelims), DI Set 01–11 (alternate), MAINS DI 1–170 (mains-level batches)
- English has topic-wise splits: CT=Cloze Test, PJ=Para Jumble, RC=Reading Comprehension, Error Det=Error Detection
- 1MB PDF contains only ~15k-30k tokens of text due to binary overhead; safe to extract whole
- Deduplicating lines repeating >= 3 times (keeping only first 2 occurrences) saves ~57% of tokens while preserving sufficient context.
- Use the CLI's native `find` command to locate specific question sections inside PDFs instead of writing scratch files.

## Blunders
- None recorded yet.
