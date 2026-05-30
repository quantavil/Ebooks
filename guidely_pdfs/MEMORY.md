# Project: guidely-banking-prep

## Overview
Study vault — 1,355 Guidely banking exam PDFs for IBPS/SBI/RRB PO/Clerk. Organized by subject + tier (Prelims/Mains/Sectional). Progress tracked in `banking_progress.json`. Companion skill: `banking-prep` at `/home/quantavil/Documents/Project/skills/banking-prep/`.

## Structure
├── GUIDELY GRAMMAR.pdf          # Master grammar reference
├── computer-awareness/          # 60 PDFs — GA/computer fundamentals
├── english-prelims/             # 121 PDFs
├── english-mains/               # 173 PDFs
├── quant-prelims/               # 200 PDFs
├── quant-mains/                 # 200 PDFs
├── reasoning-prelims/           # 200 PDFs
├── reasoning-mains/             # 200 PDFs
├── sectional-prelims/           # 130 PDFs — by exam (ibps-clerk/po, sbi-clerk/po, rrb-clerk/po)
├── sectional-mains/             # 70 PDFs — by exam (ibps-clerk/po, sbi-po, ibps-rrb-po)
└── banking_progress.json        # Auto-generated progress tracker

## Conventions
- Track progress via `banking_progress.json` (use CLI tool, not manual edits)
- Study order: Prelims → Mains → Sectionals
- Solving: present questions page-by-page, explain solutions, mark complete when done
- Response style: terse (drop articles/filler) during study sessions to save tokens; avoid LaTeX math delimiters ($) since the chat UI cannot render them
- PDF reading: read entire PDF at once if size < 1MB to avoid multi-turn overhead; if > 1MB, read in 10-20 page chunks (using pdftotext -f <start> -l <end>)
- Deduplication: the CLI tool automatically deduplicates text on-the-fly, keeping at most 2 occurrences of any line to save ~57% tokens.

## Dependencies & Setup
- `pdftotext` + `pdfinfo` from `poppler-utils` — PDF text extraction and page counting
- Python 3 stdlib only — no pip packages needed
- CLI tool: `python3 /home/quantavil/Documents/Project/skills/banking-prep/scripts/banking_prep_tool.py`

## Critical Information
- 1,355 PDFs — never list all at once, use category-based filtering
- PDF pages are 1-indexed
- Some PDFs have watermark text artifacts (email fragments like `@gm ail. co m`) — strip when presenting questions
- `pdftotext` runs ~30ms per page — very fast, no need for python PDF libs

## Insights
- `pdftotext` CLI far faster than pypdf/pdfplumber for text-only extraction
- Watermarks appear as broken text fragments scattered in extracted output — ignore/strip them
- `pdfinfo` gives page count without reading content — use for progress tracking
- 1MB PDF contains only ~15k-30k tokens of text due to binary overhead; safe to extract whole
- Deduplicating lines repeating >= 3 times (keeping only first 2 occurrences) saves ~57% of tokens while preserving sufficient context.
- Use the CLI's native `find` command to locate specific question sections inside PDFs instead of writing scratch files.

## Blunders
- None recorded.
