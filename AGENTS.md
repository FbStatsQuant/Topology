# Topology Project Rules

## Textbook & Git Safety (Public Repo)

- This repository (`FbStatsQuant/Topology`) is **public**.
- The local textbook is James R. Munkres, *Topology*, 2nd Edition (`Topology_ Pearson New International Edition 2nd ed -- Munkres, James R_ -- Pearson custom library, 2nd edition.pdf` in the repo root). Always read definitions, theorems, and exercises directly from this PDF rather than from memory.
- **Never** stage, commit, or push:
  - the textbook PDF (`*Munkres*.pdf`),
  - anything inside any `summaries/` folder (`**/summaries/` — summaries stay local-only so we don't publish book content),
  - `tmp/` or LaTeX build artifacts (`*.aux`, `*.log`, `*.out`, `*.toc`, `*.fls`, `*.fdb_latexmk`, `*.synctex.gz`).
- In `problems/`, **never** copy textbook problem statements verbatim; reference exercises by section and number with a brief original paraphrase.

## Folder & File Naming Convention

Chapter folders at the repo root follow `<N>. <Chapter Title>` (matching Munkres, starting from Chapter 2). Each chapter folder contains two subfolders:

- `<Chapter>/problems/` *(tracked in git)*:
  - Name section exercise files `sec<NN>.tex` and `sec<NN>.pdf` (e.g., `2. Topological Spaces and Continuous Functions/problems/sec13.tex`).
- `<Chapter>/summaries/` *(local-only, gitignored)*:
  - Name section summaries `sec<NN>.tex` / `sec<NN>.pdf`, and full-chapter summaries `chapter_<N>.tex` / `chapter_<N>.pdf`.

## Shared LaTeX Preamble (`preamble.tex`)

Every `.tex` file in `<Chapter>/problems/` or `<Chapter>/summaries/` must use the shared root preamble so all sections stay visually uniform across threads:

```latex
\documentclass[11pt]{article}
\input{../../preamble}
```

Use the environments and macros already provided in `preamble.tex` (`theorem*`, `lemma*`, `proposition*`, `corollary*`, `definition*`, `example*`, `nonexample*`, `remark`, `problem`, `idea`, `\R`, `\Q`, `\Z`, `\N`, `\C`, `\T`, `\B`, `\Int`, `\Bd`, `\id`). Stick to packages installed in the local TinyTeX environment (avoid `mathtools`, `parskip`, and `tcolorbox` `breakable` which needs `pdfcol`).

## LaTeX Compilation & Verification

1. Compile from the file's directory with two passes so cross-references, bookmarks, and TOC entries settle:
   ```powershell
   pdflatex -interaction=nonstopmode -halt-on-error <file>.tex
   pdflatex -interaction=nonstopmode -halt-on-error <file>.tex
   ```
   *(Or `latexmk -pdf -interaction=nonstopmode <file>.tex`.)*
2. After the final pass, inspect `<file>.log` for `Overfull \hbox`, `Undefined`, or `LaTeX Warning` / `Rerun` messages, and fix any layout overflows or broken references before finishing.
3. Delete auxiliary build files (`.aux`, `.log`, `.out`, `.toc`, `.fls`, `.fdb_latexmk`) once verified so only `.tex` and `.pdf` remain.
