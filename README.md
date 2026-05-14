# STAI 2026 Evidence-Gated RAG Manuscript Package

This repository contains the standalone manuscript source and release files for the STAI 2026 submission:

> A Workflow-Level Diagnostic Study of Evidence-Gated Advisory RAG for Endurance Training Advice

The repository is intentionally scoped to the STAI manuscript package. It does not contain separate benchmark artifacts, application code, private development notes, or local experiment workspaces.

## Contents

- `main.tex`: full LNCS manuscript entry point.
- `main_8p.tex`: compact 8-page submission entry point.
- `sections/`: manuscript sections.
- `appendix/`: supplementary appendix tables, kept outside the main review PDF unless the venue permits supplementary material.
- `figures/`: manuscript figure assets.
- `references.bib`: manuscript bibliography.
- `llncs.cls` and `splncs04.bst`: Springer LNCS template files.
- `template/`: unpacked LNCS author-kit reference files.
- `release/`: anonymous PDFs and anonymous source package exported from the working project.

## Build

Preferred command when a full TeX Live or MiKTeX environment is available:

```powershell
latexmk -pdf -interaction=nonstopmode -file-line-error -outdir=build main.tex
```

Compact 8-page build:

```powershell
latexmk -pdf -interaction=nonstopmode -file-line-error -outdir=build_8p main_8p.tex
```

Classic fallback:

```powershell
pdflatex -interaction=nonstopmode -file-line-error main.tex
bibtex main
pdflatex -interaction=nonstopmode -file-line-error main.tex
pdflatex -interaction=nonstopmode -file-line-error main.tex
```

## Release Files

The `release/` directory contains:

- `stai2026_submission_main_8p_anonymous.pdf`
- `stai2026_submission_main_full_anonymous.pdf`
- `stai2026_anonymous_source_package_v0.2.zip`

The anonymous source package is the safest upload candidate for a double-blind review workflow. Public repository links should not be included in the review PDF or anonymous upload unless the venue explicitly allows them.

## Review Hygiene

- Authors are anonymized in the review manuscript source.
- Acknowledgements are omitted from the review PDF.
- Local Windows paths and private workspace references are excluded from the manuscript source.
- Build outputs are ignored by default.
- Non-STAI artifacts are intentionally out of scope.
