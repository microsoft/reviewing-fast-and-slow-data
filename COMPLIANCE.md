# Project and repository description for compliance review

> **Audience**: Microsoft open-source, privacy, security and responsible-AI reviewers of this
> repository.
> **Source of truth for**: what this repository is, what it contains and does not contain, where its
> content comes from, and under which terms it is released.

## 1. Summary

| Item | Value |
|---|---|
| Repository | `microsoft/reviewing-fast-and-slow-data` |
| Owner | Microsoft Research |
| Kind | Research data release; data and documentation only, no code |
| Purpose | Lets readers check and reuse the benchmark and the numbers of the research paper *Reviewing Fast and Slow to Help Keep Up with AI Generation* (submitted to ACM CAIS 2027) |
| License | CC BY 4.0 (`LICENSE`); third-party terms in `LICENSE-DATA.md` |
| Size | About 3 MB |
| Personal data | None |
| Executable code | None |

## 2. The research project

Large language models (LLMs) are increasingly used to help review research papers. The paper
asks whether an LLM reviewer catches *internal inconsistencies* in a paper, for example a number
in the results section that contradicts a table. It adds a cheap "pair check" that finds pairs of
sentences that may contradict each other and passes them to the reviewer as leads.

To measure this, we took 40 arXiv papers and planted one known error in each of two edited copies
of every paper: a contradiction and a wrong number. Reviewers were then scored on whether they
found the planted error. The papers are split into a 20-paper development set and a 20-paper
held-out set.

## 3. What the repository contains

| Path | Content |
|---|---|
| `README.md` | Overview of the release, model configurations, limitations |
| `benchmark/` | For each of the 40 arXiv papers: identifier, version, title, license, hashes; a small patch per planted error that edits one paragraph of the arXiv LaTeX source; answer keys describing each planted error; a written recipe for rebuilding the benchmark PDFs |
| `scores/` | Yes/no grading decisions, per-input numeric metrics (tokens, cost, time, counts), and counts of real errors found |
| `TABLES-SPEC.md` | A written specification of how every table and number in the paper is computed from these files |
| `paper/` | LaTeX sources and PDF of our paper, and `FIGURE-SPEC.md`, a written specification of its one generated figure |
| `SIZE-REPORT.md` | File sizes, verification of the paper's numbers, and the anonymity scrub report |
| `LICENSE`, `LICENSE-DATA.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `SUPPORT.md`, `COMPLIANCE.md` | Standard repository documents |

## 4. What the repository deliberately does not contain

* **Code.** No scripts or programs. Where a result depends on a computation, a written
  specification (`TABLES-SPEC.md`, `paper/FIGURE-SPEC.md`) describes it instead.
* **Model prompts and model outputs.** No prompts, reviews, leads, findings or grader explanations.
  The only model-written text is the planted errors themselves (see Section 6).
* **Third-party papers.** No copy of any arXiv paper, PDF or LaTeX source. Readers download them
  from arXiv and apply the patches.
* **Restricted third-party data.** The conference-submission data behind the paper's first figure
  (csconferences.org, CC BY-NC-ND 4.0) is not redistributed. `paper/FIGURE-SPEC.md` gives its
  download location and checksum.
* **Real-error labels.** Only counts of real errors in the unmodified papers are released. The list
  of errors, the errors of each paper and the judges' labels are withheld.
* **Personal data.** No names, e-mail addresses, user accounts or other personal information. The
  arXiv papers are identified by id and title only. Our paper's sources use the anonymous
  submission format.

## 5. Third-party content and licenses

| Source | License | How it is used here |
|---|---|---|
| 40 arXiv papers | CC BY 4.0 (all 40; checked per paper and listed in `benchmark/papers.json`) | Short excerpts only (the edited paragraph with three lines of context, and cross-referenced passages), each attributed to its paper with id, version, title and URL, and marked as modified |
| csconferences.org data (Emery Berger) | CC BY-NC-ND 4.0 | Not redistributed; cited, with download location and checksum |
| ACM `acmart` LaTeX class | LaTeX Project Public License | Needed to build the paper; not included |
| Papers cited in our paper (`paper/refs.bib`) | n/a | Bibliographic references only |

Our own contributions (patches as edits, answer keys, scores, specifications, documentation and
the paper sources) are released under CC BY 4.0.

## 6. AI-generated content and AI models

* **Planted errors.** The edited paragraphs in the patches and answer keys were written by a model
  (gemini-4-argon) and checked by a second model (gpt-5.6-sol). They are deliberately wrong. The
  README and `LICENSE-DATA.md` say clearly that they are not the original authors' text and must
  not be cited or presented as such.
* **Scores.** The yes/no grading decisions and the real-error counts come from LLM judges
  (gpt-5.6-sol; claude-opus-5.5 and gpt-5.6-sol for real errors). The README states that the
  real-error counts are not human-verified.
* **Models used in the experiments** (listed in the README): Claude Opus, Sonnet and Haiku 5.5,
  gpt-5.6-sol, gemini-4-argon, and the open-weight models gemma4 and qwen3.6 run locally with
  Ollama. No model weights are included.

## 7. Intended use and responsible-AI considerations

* **Intended use:** checking the paper's results, and reusing the benchmark to evaluate how well
  automated or human reviewers detect internal inconsistencies in papers.
* **Not intended for:** judging the quality of the 40 source papers or their authors. The planted
  errors are ours, and the real-error counts are unverified LLM judgments released only as
  aggregates.
* **Limitations** (README): hosted models change over time, so re-running them may give different
  results; grading is done by an LLM, and its false-positive rate is measured on unmodified papers.

## 8. Security

The repository holds only text, JSON, compressed JSON, LaTeX and PDF files. It has no executable
code, build pipeline, dependencies, secrets or service endpoints. Vulnerabilities are reported as
described in `SECURITY.md`.

## 9. Maintenance and provenance

* The release is generated from the authors' internal research repository, which remains the
  source of truth. Changes are made there and copied here through pull requests. Generated files
  are marked as such.
* Before each release, every file is checked automatically for names, user names, host names,
  internal paths and identifiers (results in `SIZE-REPORT.md`). Each patch is verified to apply
  to its arXiv source and reproduce the benchmark input exactly. Every number in the paper is
  recomputed from the released files.
* Questions and issues: GitHub Issues (see `SUPPORT.md`). Conduct: `CODE_OF_CONDUCT.md`.
