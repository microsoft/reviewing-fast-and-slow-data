# Specification: recomputing the paper's tables and numbers

> **Audience**: readers who want to check the paper's numbers against this release, or write a
> program that does.
> **Source of truth for**: the file formats in `scores/` and `benchmark/inputs.json` as used for
> scoring, and the definition of every table and in-text number of the paper.

Everything here is counting, averaging and formatting over the released files; no model is called.
The expected value of each number is the value printed in the paper (development set) or in the
held-out section. The check lines in `SIZE-REPORT.md` list every number with its expected and
recomputed value; an implementation of this specification should reproduce those lines.

## 1. Sets, inputs and names

* `benchmark/inputs.json` → `inputs`: one entry per PDF with `input_id`, `set` (`dev` or
  `heldout`), `arxiv` (paper), `variant` (`original`, `contradiction` or `numeric`). Each set has 20
  papers × 3 variants = 60 inputs; the 40 modified inputs each carry one planted error. `subset`
  names the batch a paper was selected in (`frozen` and `frozen-dev2` form the dev set) and is not
  used for scoring.
* **Review arms** (keys of `reviews` in `scores/run-metrics.json` and `arm` in the grader file).
  For model `m` and lead condition `c` (`none`, `leads` = original lead wording, `leadsfull` =
  supplement wording):
  * dev: `generic` for Claude Opus without leads, `generic@<m>` for other models without leads,
    `generic@<m>+<c>` with leads; repeat runs without leads are `generic@<m>+rep2` and
    `generic@<m>+rep3` (the first run of Opus is `generic`, its repeats `generic@claude-opus-5.5+rep2/3`).
  * held-out: `generic@<m>+heldout` without leads, `generic@<m>+heldout-<c>` with leads.
  * `pairchk-<tag>`: the review made of pair-check run `<tag>`'s kept leads (graded like a review).
  * `reviewer-gemma-<h>` (dev) and `reviewer-gemma-report+heldout`, `reviewer-gemma-report+heldout-rep2`:
    reviews of the FSR agent with lead handling `<h>` (`none`, `recheck`, `report`).
* Models in table order (display name, id): Claude Opus `claude-opus-5.5`, Claude Sonnet
  `claude-sonnet-5.5`, Claude Haiku `claude-haiku-5.5`, GPT-5.6-sol `gpt-5.6-sol`,
  Qwen3.6-27B (GPU) `qwen3.6:27b-q8_0`, Gemma4-26B (GPU) `gemma4:26b-a4b-it-q8_0`. The first four
  are *frontier* models, the first three *Claude* models, the last two *local* models.
  `leadsfull` arms exist for the frontier models only.
* **Pair-check runs** (keys of `pair_check`): dev `h2b`, `h2b-rep1`, `h2b-rep2`, `h2b-rep3` (scan
  only, gemma; four runs), `h1-refzone` (with small-model verify), `h4-qwen` (scan model qwen),
  `h5-passes2` (two scan passes); held-out `ho-h2b`, `ho-h2b-rep1r`, `ho-h2b-rep2` (three runs).
  The *first* run of a set is `h2b` (dev) or `ho-h2b` (held-out). Every pair-check run ends with the
  frontier confirm stage; *scan only* means without the small-model verify stage between scan and
  confirm.
* **FSR runs** (keys of `fsr`, `<run>/<handling>`): dev `rv-gemma/none`, `rv-gemma/recheck`,
  `rv-gemma/report`, `rv-gemma-rep2/report`; held-out `ho-rv-report/report`,
  `ho-rv-report-rep2/report`. Held-out FSR run `ho-rv-report/report` corresponds to review arm
  `reviewer-gemma-report+heldout`, `ho-rv-report-rep2/report` to `reviewer-gemma-report+heldout-rep2`.

## 2. Files

### 2.1 `scores/grader-judgments.jsonl.gz`

Gzip-compressed JSON lines, one per grader judgment: `arm`, `input_id`, `error`
(`contradiction` or `numeric`: which planted error of the paper the review is checked for), `rep`
(0, 1, 2), `prediction` (`yes`, `no`, or another value for an unusable answer). A review of a
modified input is checked for its own planted error; a review of an unmodified input is checked
for both planted errors of its paper (control). Every arm has 240 judgments.

### 2.2 `scores/run-metrics.json`

* `reviews.<arm>`: `set`, `model`, `condition`, `run`, `n`, and `inputs`: one row per input with
  `review_words` (number of whitespace-separated words of the review), `run_record` (false when
  no run record exists for that review; then the other fields are null), `input_tokens`,
  `output_tokens`, `cost` (billed cost in the provider's unit; null for local models),
  `wall_clock_s`, `model_calls`. Local models have `cost` 0. The arms of pair-check reviews
  (`pairchk-*`) and FSR reviews (`reviewer-gemma-*`) have no run record. Arm metadata also names
  `kind` (`generic`, `pair-check review`, `FSR review`) and the pair-check or FSR run behind
  `pairchk-*` and `reviewer-gemma-*` arms.
* `pair_check.<tag>`: `set`, `config`, `n`, and `inputs`: one row per input with the stage counts
  `sentences`, `claims`, `scan_calls`, `leads`, `kept`; `kept_leads` (number of kept leads),
  `all_leads` (number of scan leads), `seconds` (wall-clock seconds for the input), and, for modified
  inputs only (null for unmodified ones): `kept_lead_matches_target` and `any_lead_matches_target`.
  In this release `kept` equals `kept_leads` and `leads` equals `all_leads`.
* `fsr.<run>/<handling>`: `set`, `lead_handling`, `leads_from`, `n`, and `inputs`: one row per input
  with `leads_supplied`, `leads_confirmed`, `weakness_findings` (findings other than strengths),
  `weakness_findings_from_leads` (those that came from a lead), and, for modified inputs only,
  `finding_matches_target`.

The `*_matches_target` fields are the **mechanical rule**: a lead (either of its two quoted
passages) or a weakness finding (any of its evidence quotes) matches when a quote matches one of
the input's target sentences in `benchmark/targets.json`. Quote q and target t match after
normalising both (lower-case; every run of characters other than `a-z`, `0-9` and `.` becomes one
space; trim) when they are equal, when q is longer than 40 characters and one contains the other, or
when their similarity ratio (Ratcliff/Obershelp, 2·matches / total length) is at least 0.85. The
quotes themselves are not released.

### 2.3 `scores/real-error-counts.json`

Real errors are LLM-sourced (see its `statement`). Lookups, all integers:

* `real(set, group, label)` = `found.<set>.<label>.<group>`, 0 when absent (absent means the group
  found no error of that key). `label` is `both`
  (default; the paper's key), `opus` or `gpt`. `group` is a review arm, `psc/<tag>` (kept leads of a
  pair-check run), `review/<handling>` (FSR runs with that handling merged) or
  `review/<run>/<handling>` (one FSR run).
* `cand(set, group, label)` = `candidates_labelled_real.<set>.<label>.<group>`: kept pair-check
  leads labelled real by that judge.
* `distinct_real_errors.<set>.both`, `key_construction.<set>` and `bootstrap_real_both.<set>.ci.<arm>`
  (`count`, `lo95`, `hi95`) are reported as they are.

## 3. Measures

* **Majority** of a list of predictions: yes-count × 2 > number of `yes` plus `no` predictions.
* **planted(arm)**: group the arm's judgments by (`input_id`, `error`) and take the majority of
  each group. For modified inputs, count majorities per error type: *contradictions* (of 20) and
  *numeric* (of 20). For unmodified inputs, *credited* = number of groups with a yes majority (of 40).
  Planted total = contradictions + numeric.
* **effort(arm)** over the arm's rows: over rows with `run_record` true, the means of
  `input_tokens` (*tokens*; output tokens are not used), `cost` and `wall_clock_s` (null counts as 0); over all rows, the mean of
  `review_words` and *empty* = number of reviews with fewer than 30 words.
  *Relative cost* = mean cost ÷ mean cost of the first Claude Opus run without leads on the same
  set (`generic` for dev, `generic@claude-opus-5.5+heldout` for held-out).
* **pair_check(tag)**: *kept* = Σ `kept_leads`; *seconds* = Σ `seconds`; *leads on unmodified* =
  Σ `kept_leads` over unmodified inputs; per modified input, status *CAUGHT* when
  `kept_lead_matches_target`, else *lead-only* when `any_lead_matches_target`, else *miss*;
  *caught* = number of CAUGHT. *GPU-s per PDF* = seconds ÷ 60. The breakdown counts statuses per
  variant.
* **fsr(key)**: *supplied* = Σ `leads_supplied`, *confirmed* = Σ `leads_confirmed`; over unmodified
  inputs Σ `weakness_findings` and Σ `weakness_findings_from_leads`; *caught* = number of modified
  inputs with `finding_matches_target`.
* **Paper-level bootstrap (planted)** for set s: papers = the sorted list of the 20 `arxiv` ids of
  s. Create Python's `random.Random(20261112)` and draw 2000 resamples once: for each resample, 20
  times `choice(papers)` (all draws of resample 1, then resample 2, ...). The same 2000 resamples
  are used for every arm of s. Per paper, count its modified inputs whose own-error
  judgments have a yes majority; a resample's total is the sum over its drawn papers. Report
  `count [lo, hi]`: count over all 20 papers, lo = 51st smallest total, hi = 1950th smallest.

## 4. Formatting

Numbers are rounded as Python's `round()` and format specifications (`:.0f`, `:.2f`) do (ties to
even); no printed value in this release lies on a tie.

* *Range* of values: `a` when all are equal, else `min-max`.
* *Tokens*: thousands rounded to an integer with `k` (`146k`).
* *Tokens / cost* cell: `<tokens> / <relative cost, 2 decimals>` for frontier models,
  `<tokens> / <mean wall-clock, 0 decimals> s` for local models.
* Words: rounded integer with thousands separator (`1,366`).
* Rounded paper values (GPU-s, review words in §RQ3): recomputed value rounds to the paper value
  (MATCH) or lies within the stated tolerance of it (APPROX).

## 5. Tables and numbers

For each element: what to compute. Held-out numbers exist for items 2, 3, 4, 6 (planted totals), 7
(review words and single-judge `real`), 8, 9, 10 and 11 and use the held-out names; items 1 and 5
and the remaining parts of 6 and 7 are dev only.

1. **Table `tab:stages`**: means over the 60 rows of `pair_check.h2b` of `sentences`, `claims`,
   `scan_calls`, `leads` (each rounded to an integer) and `kept` (one decimal).
   Figure `fig:pc` example: the five stage counts of input `Pddf4b17b55` in `h2b`.
2. **Table `tab:pcvariants`**: per run, *caught*, *leads on unmodified* and *GPU-s per PDF*:
   `h1-refzone`, `h4-qwen`, `h5-passes2` (tolerance 2% on GPU-s); `h2b`..`h2b-rep3` as ranges of
   caught and of leads on unmodified, GPU-s of `h2b`. Held-out: the three runs separately, plus
   *kept*.
3. **§RQ1** (first run): caught; CAUGHT per variant; misses never a lead as
   `total (contradiction + numeric)` of *miss*; misses rejected by confirm = total *lead-only*;
   leads on unmodified; `cand(psc/<tag>, opus) / cand(psc/<tag>, gpt)`; range over the four dev
   runs `h2b`..`h2b-rep3` of `real(psc/<tag>)` and of the planted total of arm `pairchk-<tag>`.
   Held-out: each run separately (`real(psc/<tag>)` and the `pairchk-<tag>` planted total per run).
4. **Table `tab:main`** (per set), per model, without (`none`) and with (`leads`) leads:
   contradictions, numeric, credited, `real(arm)`, tokens / cost. Last row *pair check alone*: the
   first run's arm `pairchk-<tag>` (contradictions, numeric, credited), `real(psc/<tag>)` and GPU-s.
   Cost reference: mean cost of Claude Opus without leads (2 decimals). The count of reviewer
   configurations is the number of dev arms over all models and conditions (16).
5. **Ranges** (caption of `tab:main`): per model, ranges over the three dev runs without leads of
   the planted total and of `real`.
6. **§RQ2**: per model the planted total `none -> leads`; the planted totals of Opus and of gemma
   without leads (`40 / 3`); the maximum
   credited over the 12 `tab:main` arms; gemma *empty* `none / leads`; GPT-5.6-sol planted total and
   relative cost with leads.
7. **§RQ3** (frontier models): input tokens and review words `none -> leads`;
   `real` with labels `opus` and `gpt`. Dev only: each Claude model with leads has fewer real
   errors (`both`) than the lowest of its three no-lead runs; with label `opus`, the `tab:main` arm
   with the most real errors (arm name and value) and the value of GPT-5.6-sol without leads; with
   label `gpt`, the same top arm and the value of Claude Opus without leads; Claude loss =
   100 × (none − leads) ÷ none for each of the three Claude models and each label (`both`, `opus`,
   `gpt`), one range over the nine rounded values; GPT-5.6-sol with leads ≥ without for every label.
8. **Table `tab:full`** (frontier models; rows `none`, `original` = `leads`, `supplement` =
   `leadsfull`): planted total, credited, `real`, tokens, relative cost. Also: range of the Claude
   supplement planted totals; Opus supplement credited; GPT-5.6-sol relative cost as
   `<leadsfull>-<leads>` (two values, 2 decimals, e.g. `0.35-0.40`).
9. **Table `tab:handling`** (dev): for `reviewer-gemma-<h>`, planted total, credited and
   `real(review/<h>)` (both report runs merged for `report`). §RQ4: recheck *confirmed of supplied*; among the inputs CAUGHT by `h2b`, how
   many lack a yes majority in `reviewer-gemma-recheck` (`lost of contained`) and how many have one
   in `reviewer-gemma-report`; mechanical caught of `rv-gemma/report` / `rv-gemma-rep2/report`.
   Held-out, per report run: planted total, `contradictions / numeric`, credited,
   `real(review/<run>/report)`, mechanical caught,
   `weakness findings / from leads` on unmodified inputs; and `real(review/report)` merged.
10. **Real-error key** (Method): `concerns_pooled_on_unmodified`, `both_real`, `unlabelled` and the
    number of distinct real errors (`both`).
11. **Bootstrap intervals**: planted bootstrap (section 3) of every no-lead and `leads` arm, of
    `leadsfull` arms of the Claude models and GPT-5.6-sol, of `pairchk-h2b` / `pairchk-ho-h2b` and of
    `reviewer-gemma-report` / `reviewer-gemma-report+heldout`; real-error intervals as stored.

Numbers the release cannot reproduce (prototype runs and hand inspection on the first 10 papers)
are listed as NOT REPRODUCIBLE in `SIZE-REPORT.md` and in the README's limitations.
