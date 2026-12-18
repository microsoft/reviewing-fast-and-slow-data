# Reviewing Fast and Slow — benchmark data and scores

> **Audience**: readers and reviewers of the ACM CAIS 2027 submission *Reviewing Fast and Slow to
> Help Keep Up with AI Generation*.
> **Source of truth for**: the released benchmark recipe and the scores behind every table and
> in-text number of the paper (development set and held-out evaluation).

> **Auto-generated** by the authors' release builder. Regenerate; do not edit by hand.

## The project

Submissions to machine-learning conferences have grown several-fold in a few years, and
language-model reviewers are increasingly used to help. A paper often states the same fact more
than once: for example, the abstract reports a 3.2× speedup and a results table shows 2.3×. Such
disagreements are errors a careful reviewer should catch, and language-model reviewers vary
widely in whether they notice them.

The paper *Reviewing Fast and Slow to Help Keep Up with AI Generation* (submitted to ACM CAIS
2027) presents FastSlow Review (FSR). Its cheap *pair check* finds statements in a paper that may
disagree and hands them to a reviewer agent as leads:

1. For each claim, it retrieves the few sentences most likely to state the same fact.
2. A small local model asks whether each pair can both be true.
3. A frontier model checks the surviving pairs in one call per paper.

To measure this, we planted one known error into each of two copies of 40 recent arXiv systems
papers: a contradiction between two statements, and a wrong number. Reviewers, with and without
leads, were scored on whether they found the planted error and on how many real errors already in
the unmodified papers they found. The papers form a development set of 20 and a held-out set of 20.

## This repository

This repository holds the benchmark and the scores behind every table and number in the paper. It
is data and documentation only: it contains no code, no model prompts and no reviews or other
model-written text, apart from the planted errors that define the benchmark. Where a result comes
from a computation, a written specification describes it.

## What is here

| Path | Content |
|---|---|
| `benchmark/papers.json` | The 40 arXiv papers: id, version, URL, title, license, SHA-256 of the arXiv source tarball, top-level file, TeX engine of our builds, SHA-256 of each built PDF and of its extracted text |
| `benchmark/inputs.json` | The 120 benchmark inputs (input id → paper, variant, set), with PDF and text SHA-256 |
| `benchmark/patches/<arxiv>/<variant>.diff` | Unified diff (3 lines of context) that turns the arXiv source into our planted variant (one paragraph of one file) |
| `benchmark/answer-keys/<arxiv>.json` | Planted error per variant: file, original and modified paragraph, the point it contradicts, cross-references |
| `benchmark/targets.json` | Sentences of each planted PDF's text that carry the planted change |
| `benchmark/BUILD.md` | How to rebuild the 120 PDFs and verify them against the hashes |
| `scores/grader-judgments.jsonl.gz` | Every grader judgment: arm, input, planted error, repetition, yes/no |
| `scores/run-metrics.json` | Numbers derived from each of the 56 review arms, pair-check runs and FSR runs, per input: tokens, cost, time, review length, stage counts, lead counts, and whether a lead or finding quotes the planted change |
| `scores/real-error-counts.json` | Real-error COUNTS per arm/run and labelling, key sizes, bootstrap intervals |
| `TABLES-SPEC.md` | How every table and in-text number is computed from the files above, with the expected values |
| `TRANSPARENCY.md` | Responsible AI transparency note: intended uses, evaluation, limitations |
| `SIZE-REPORT.md` | Sizes, the check lines of our implementation of `TABLES-SPEC.md`, anonymity scrub report |
| `paper/` | LaTeX sources and PDF of the paper, the submission counts behind its first figure, and `FIGURE-SPEC.md` for its one generated figure (see `paper/README.md`) |
| `slides/` | The talk on the paper as PDF and PowerPoint, a five-slide excerpt from a research overview, and attribution of the passages they quote (`slides/README.md`) |

Development set = 20 papers, held-out set = 20 papers, each as original + contradiction + numeric
variant (60 PDFs per set, 40 planted errors).

## Rebuilding the inputs

No benchmark paper, PDF or LaTeX source is redistributed. Download each paper's source from arXiv
(`eprint_url` in `benchmark/papers.json`, check `eprint_sha256`), apply the patch for a variant, and
build as described in `benchmark/BUILD.md`. Compare the SHA-256 of the extracted text with
`text_sha256` (what the reviewers saw); PDF bytes may differ with another TeX installation.

**The modified variants are not the authors' text.** Each contains one deliberately planted error
written by a model for this benchmark; do not cite or quote them as the authors' work.

## Configurations

The systems are described in the paper. The pair check implements the *LLM self-consistency check*
of a public judge/reviewer specification. Specification: [docs/judge-reviewer-spec/04-judge.md §4.10](https://github.com/microsoft/universal-artifact-sdk/blob/f8d8aa4b59d1b335a9ed0c214ec42211c3e93d59/docs/judge-reviewer-spec/04-judge.md) in https://github.com/microsoft/universal-artifact-sdk, commit `f8d8aa4b59d1b335a9ed0c214ec42211c3e93d59`.

| Item | Value |
|---|---|
| Pair-check scan model | gemma4:26b-a4b-it-q8_0 via Ollama, one A100; variant qwen3.6:27b-q8_0 (run h4-qwen) |
| Pair-check confirm model | gpt-5.6-sol, one batched call per paper |
| Pair-check retrieval | BM25 (k1 1.4, b 0.75), 8 most similar sentences per claim |
| Generic reviewers | claude-opus-5.5, claude-sonnet-5.5, claude-haiku-5.5, gpt-5.6-sol; qwen3.6:27b-q8_0 and gemma4:26b-a4b-it-q8_0 via Ollama |
| Leads given to reviewers | kept leads of pair-check run h2b (dev) and ho-h2b (held-out) |
| FSR agent | gemma4:26b-a4b-it-q8_0 in every model stage |
| Grader | gpt-5.6-sol, three judgments per review and planted error, majority of valid yes/no |
| Real-error judges | claude-opus-5.5 and gpt-5.6-sol; a concern is real when both say so |
| Planted-error generator / validator | gemini-4-argon / gpt-5.6-sol |

Run, arm and file names are explained in `TABLES-SPEC.md`.

## Limitations

* **Frontier model drift.** Claude and GPT models are served models; re-running the reviewers,
  the confirm stage or the grader later may give different results.
* **LLM grading.** Planted-error catches are decided by an LLM grader (gpt-5.6-sol, majority of
  three), with grader false positives measured on unmodified papers. Pair-check and FSR catches are
  also scored by a mechanical quote rule; its per-input result is released, the quotes are not.
* **LLM-sourced real-error counts.** Real errors in the unmodified papers are concerns that two LLM
  judges (Claude Opus and gpt-5.6-sol) both label real; they are **not human-verified**. Only counts
  are released (dev key 172 distinct errors, held-out key 180); the list of errors, per-paper errors
  and the judges' labels are withheld. The key holds only errors some configuration raised.
* Not reproducible from this release: the prototype pair-check numbers measured on the first 10
  papers (small-model confirm 9 vs 11 catches and 7 vs 2 leads; 27 vs 169 confirm calls with 168 of 169
  verdicts unchanged; 6 of the first 10 misses rejected by verify), the manual checks of the
  first 10 papers (70% of result numbers match no table value; 4 of 10 / 9 of 10), the
  frontier-confirm input tokens (about 30k per paper; not recorded) and Ollama model digests (not
  recorded).
