# Specification: the submission-growth figure

> **Audience**: readers who want to regenerate Figure `fig:submissions` and the submission numbers
> in the paper's introduction.
> **Source of truth for**: how `figures/submissions.pdf` and the introduction's submission
> statistics are computed.

The paper's first figure and the submission numbers in its first paragraph come from
`data/ml-submissions.csv`. This specification describes the computation; a program written from
it should produce the same figure and the expected values below.

## 1. Input

* File `data/ml-submissions.csv` (UTF-8, comma-separated, header row, fields with commas or quotes
  double-quoted), one row per conference and year, with columns `conference`, `year`,
  `submitted`, `source_url`, `source_kind`, `quote_or_method`.
* Each count was taken by hand from a publication of the conference itself: its fact sheet, or for
  NeurIPS 2019 its program chairs' blog post. `source_url` is that publication, and
  `quote_or_method` is the sentence giving the number (with the archived copy used, when the
  original is not reachable directly). When a source states several numbers, the count of papers
  that entered review is used.
* Rows with an empty `submitted` are years for which no official number was found; the reason is
  in `quote_or_method`. They are ignored.
* ICML is not included: it published no official submission count before 2026.

## 2. Submission counts

*submissions(c, y)* = `submitted` of the row of conference *c* and year *y*, as an integer.

## 3. Numbers in the introduction

For each conference, the first and last years with a count and their ratio, rounded to one
decimal:

| Conference | First year | Submissions | Last year | Submissions | Ratio |
|---|---|---|---|---|---|
| NeurIPS | 2019 | 6,743 | 2025 | 21,575 | 3.2 |
| ICLR | 2021 | 3,014 | 2026 | 19,525 | 6.5 |

All counts, in year order: NeurIPS 6,743, 9,467, 9,122, 9,634, 12,343, 15,671, 21,575
(2019–2025); ICLR 3,014, 3,391, 4,938, 7,262, 11,603, 19,525 (2021–2026).

## 4. Figure

A single line chart, saved as a vector PDF `figures/submissions.pdf`, 3.4 × 2.1 inches, opaque
white page.

* **Series**: NeurIPS (colour `#0f766e`), ICLR (`#9333ea`), drawn in that order. Each series
  shows the conference's submissions for every year with a count, in year order, as a line of
  width 1.6 pt with circle markers of size 3 pt.
* **End labels**: at each series' last point, the text `<conference> <submissions>` with a comma
  thousands separator (e.g. `ICLR 19,525`), bold, 8 pt, in the series colour, left-aligned, vertically
  centred and offset 6 pt to the right of the point; the NeurIPS label is also moved 4.8 pt
  (0.6 × the font size) up and the ICLR label 4.8 pt down, so they do not overlap.
* **X axis**: range 2017.7 to 2028.3 (room for the labels), ticks at 2018, 2020, 2022, 2024, 2026,
  tick labels 7 pt.
* **Y axis**: label "Papers submitted", 8 pt; tick labels 7 pt, written as thousands with a `k`
  (`5k`, `10k`, ...) and `0` at zero; range and tick positions chosen automatically.
* **Style**: no top or right axis line; light horizontal grid lines (30% opacity) at the y ticks;
  transparent plot background; layout tightened so that labels are not clipped. All text uses
  matplotlib's default font (DejaVu Sans); other details (tick length, grid line colour) are
  matplotlib 3 defaults.

With the data above the series end at NeurIPS 21,575 (2025) and ICLR 19,525 (2026).
