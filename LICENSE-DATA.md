# Data license note

> **Audience**: anyone redistributing or reusing this release.
> **Source of truth for**: licensing and attribution of the derived benchmark data.

The benchmark is derived from 40 arXiv papers released under CC BY 4.0 (the license of each
paper is listed in `benchmark/papers.json` and in its answer key). This release contains **no
copy of the papers**: only identifiers, hashes, and short excerpts in the answer keys, targets and
patches (the edited paragraph with diff context and the cross-referenced passages), and a few
quoted in the slides (attributed in `slides/README.md`).

* Attribution: each derived file names its source paper (arXiv id with version, title, URL).
  The original authors hold the copyright of the quoted passages; quoting under CC BY requires this
  attribution, which you must keep when redistributing.
* Modification notice: the `modified` paragraphs and the patches change the papers' content on
  purpose (a planted error). They are not the authors' text and must not be presented as such.
* The authors of the source papers do not endorse this benchmark.

This repository is released under the MIT License (`LICENSE`). The short passages quoted from the
arXiv papers remain under their CC BY 4.0 licenses; keep the attribution above when redistributing
them.
