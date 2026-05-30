# Project: Ebook Preparation Library

## Overview
A collection of educational materials and study resources for exams, organized into folders including English, Quant, Target, and guidely_pdfs. Contains practice sets, worksheets, and syllabus guides.

## Structure
```
/home/quantavil/Documents/Ebook/
├── English/        # English language practice files
├── Quant/          # Quantitative aptitude materials
├── Target/         # Target schedules or practice sets
├── guidely_pdfs/   # Specialized PDFs from Guidely
│   ├── quant-prelims/     # Prelims level quantitative aptitude practice sets (200 files)
│   ├── quant-mains/       # Mains level quantitative aptitude practice sets
│   ├── english-prelims/   # Prelims level English practice sets
│   └── ... (other prelims/mains folders)
└── MEMORY.md       # Project memory file
```

## Conventions
- Use python libraries like `pypdf` or `pdfplumber` or CLI tools like `pdftotext` to read the PDFs.
- Answer user queries by extracting the relevant content from requested files.
- Never switch or jump to a different question set or file unless the user explicitly requests it or you ask the user first.

## Dependencies & Setup
- Requires python3 and libraries like `pypdf`, `pdfplumber`, or command-line tools like `poppler-utils` (`pdftotext`).

## Critical Information
- None currently.

## Insights
- None currently.

## Blunders
- Prematurely switched to Set 2 when the user requested 'next question' in Set 1. Root cause: Assumed 'next question' meant the next PDF file. Fix: Explicitly ask or stay on the current set/file unless instructed otherwise.
