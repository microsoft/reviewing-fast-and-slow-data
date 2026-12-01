# Paper sources

> **Audience**: readers who want to rebuild or reuse the paper *Reviewing Fast and Slow to Help Keep
> Up with AI Generation*.
> **Source of truth for**: the contents of this directory and how to build the PDF.

| Path | Content |
|---|---|
| `main.tex` | The paper (ACM `acmart` class, `sigconf` format); diagrams are drawn with TikZ in the source |
| `abstract.tex`, `related.tex`, `leadsfull-numbers.tex` | Parts of the paper read in by `main.tex` |
| `refs.bib` | Bibliography |
| `figures/submissions.pdf` | The submission-growth figure (Figure `fig:submissions`), already generated |
| `data/ml-submissions.csv` | Submissions per year to NeurIPS and ICLR, each with the official conference source (URL and quoted sentence) |
| `FIGURE-SPEC.md` | How that figure and the introduction's submission numbers are computed from `data/ml-submissions.csv` |
| `main.pdf` | The paper as built from these sources |

## Building the PDF

Build `main.tex` with pdfLaTeX and BibTeX (for example with latexmk in PDF mode) from this
directory, using a TeX Live installation that includes the `acmart` class, TikZ, `booktabs` and
the other packages loaded at the top of `main.tex`. The included `main.pdf` was built with
pdfTeX from TeX Live 2022.

`main.tex` loads `acmart` with the `anonymous` option, the version submitted for double-blind
review: author names are hidden and the *Data Availability* section says the repository is
withheld. Removing `anonymous` from the class options shows the repository URL in that section.

The figure is included as a ready-made PDF. To regenerate it, follow `FIGURE-SPEC.md`.

## Numbers in the paper

Every table and in-text result is recomputed from the files in `../benchmark` and `../scores` as
described in `../TABLES-SPEC.md`.
