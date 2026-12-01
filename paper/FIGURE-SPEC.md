# Specification: the submission-growth figure and statistics

> **Audience**: readers who want to regenerate Figure `fig:submissions` and the growth numbers in
> the paper's introduction.
> **Source of truth for**: how `figures/submissions.pdf` and the introduction's submission
> statistics are computed.

The paper's first figure and the growth numbers in its first paragraph come from conference
submission counts collected by csconferences.org. This specification describes the computation;
a program written from it should produce the same figure and the expected values below.

## 1. Input

* File `csconferences.csv` from https://github.com/emeryberger/csconferences at commit
  `43a0cd68dbecc5bb05e778e51213ffb7ea34d54e` (raw file URL:
  `https://raw.githubusercontent.com/emeryberger/csconferences/43a0cd68dbecc5bb05e778e51213ffb7ea34d54e/csconferences.csv`).
  Its SHA-256 must be `f5abd0acbdaf2311f41161a4759a0ac2586224e92faa6f729d85be4ad2b92e42`.
* The file is not included here: csconferences is licensed under CC BY-NC-ND 4.0
  (by Emery Berger), which is incompatible with this repository's license.
* Columns used: `Area`, `Conference`, `Year`, `Submitted`. Rows with an empty `Submitted` are
  ignored.

## 2. Submission counts

For each conference and year, *submissions* = the sum of `Submitted` over its rows of that year
(some conferences have several review cycles per year). A conference's *area* is its `Area`
value, which is the same on all of its rows.

## 3. Growth statistics

* *Annual growth* of a conference from year y0 to y1 = (s1 ÷ s0)^(1 ÷ (y1 − y0)) − 1, where s0 and
  s1 are its submissions in y0 and y1. A conference takes part only if it has nonzero submissions
  in y0 and a count in y1. OOPSLA is excluded from every period, because its 2025 row covers only one of its
  review cycles.
* *Field growth* = the mean annual growth of the field's participating conferences.
* *Average field growth* = the mean of the field growths (each field weighs the same, however
  many conferences it has).

Expected values (percent, one decimal):

| Quantity | Value |
|---|---|
| Fields / conferences taking part, 2018 → 2025 | 22 / 55 |
| Fields / conferences taking part, 2018 → 2022 / 2022 → 2025 | 22 / 62, 22 / 55 |
| Average field growth 2018 → 2025 | 11.8 |
| Average field growth 2018 → 2022 | 8.3 |
| Average field growth 2022 → 2025 | 17.4 |

Field growth 2018 → 2025, highest first: ML 30.6, NLP 26.3, Vision 21.6, Security 20.1, SE 15.2,
Networks 14.4, AI 13.4, DB 13.1, HCI 12.0, Graphics 11.1, Mobile 10.8, Crypt 10.8, Arch 10.4,
ECom 9.5, OS 7.3, Robotics 6.9, Theory 6.3, Web+IR 5.5, Metrics 5.1, Bed 3.7, Logic 2.5, PL 2.1.

Submissions quoted in the introduction: NeurIPS 4,856 (2018) → 21,575 (2025), ×4.44;
ICML 2,473 (2018) → 23,918 (2026), ×9.67; ICLR 981 (2018) → 13,763 (2026), ×14.03.

The introduction rounds the average field growth to whole percent (8% and 17%) and reports
"55 conferences in 22 areas".

## 4. Figure

A single line chart, saved as a vector PDF `figures/submissions.pdf`, 3.4 × 2.1 inches, opaque
white page.

* **Series**: ICML (colour `#2563eb`), NeurIPS (`#0f766e`), ICLR (`#9333ea`), drawn in that order.
  Each series shows the conference's submissions for every year from 2018 on, in year order, as a
  line of width 1.6 pt with circle markers of size 3 pt.
* **End labels**: at each series' last point, the text `<conference> <submissions>` with a comma
  thousands separator (e.g. `ICML 23,918`), bold, 8 pt, in the series colour, left-aligned, vertically
  centred and offset 6 pt to the right of the point; the NeurIPS label is also moved 4.8 pt
  (0.6 × the font size) down so it does not overlap ICML.
* **X axis**: range 2017.7 to 2028.3 (room for the labels), ticks at 2018, 2020, 2022, 2024, 2026,
  tick labels 7 pt.
* **Y axis**: label "Papers submitted", 8 pt; tick labels 7 pt, written as thousands with a `k`
  (`5k`, `10k`, ...) and `0` at zero; range and tick positions chosen automatically.
* **Style**: no top or right axis line; light horizontal grid lines (30% opacity) at the y ticks;
  transparent plot background; layout tightened so that labels are not clipped. All text uses
  matplotlib's default font (DejaVu Sans); other details (tick length, grid line colour) are
  matplotlib 3 defaults.

With the data above the series end at ICML 23,918 (2026), NeurIPS 21,575 (2025) and ICLR 13,763
(2026).
