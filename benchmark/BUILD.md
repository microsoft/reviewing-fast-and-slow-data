# Build recipe for the 120 benchmark PDFs

> **Audience**: users rebuilding the benchmark inputs.
> **Source of truth for**: how our PDFs were built from the arXiv sources.

> **Auto-generated** by the authors' release builder.

1. **Download.** For each paper in `papers.json`, download the arXiv source from `eprint_url` and
   check that its SHA-256 equals `eprint_sha256`.
2. **Unpack.** The download is usually a tar archive (often gzip-compressed): extract it into an
   empty directory, refusing absolute paths and links that point outside it. If it is not a tar
   archive, it is a single (possibly gzip-compressed) LaTeX file: decompress it if needed and save it
   as `main.tex` in that directory.
3. **Plant (modified variants only).** Copy the unpacked directory and apply
   `patches/<arxiv>/<variant>.diff` inside the copy, stripping one leading path component. Exactly
   one file changes. The unmodified variant uses the unpacked source as is.
4. **Build.** Build the PDF from the top-level file `toplevel` in `papers.json` with latexmk in
   PDF mode, non-interactive and stopping at the first error, with `SOURCE_DATE_EPOCH=1700000000`
   and `FORCE_SOURCE_DATE=1` set so the build date is fixed. Allow up to five minutes per build.
5. **Verify.** Extract the text with pypdf 6.14.2 and compare the SHA-256 of its UTF-8 bytes with
   `text_sha256` in `inputs.json` (this is the text the reviewers read). The PDF SHA-256 is listed
   too, but PDF bytes may differ with another TeX installation. The text is assembled as follows:
   * For each page, collect pypdf's text chunks in order, each with its baseline (the y coordinate
     of the text matrix origin mapped through the current transformation matrix) and its height
     (font size times the square root of the absolute determinant of the combined matrix).
   * Split chunks at newline characters into lines. A line's baseline and height are those of its
     tallest non-blank piece (none if it has no non-blank piece).
   * Drop blank lines and strip trailing whitespace. Join consecutive lines with one newline, or
     with two newlines when the previous line has a positive height and either the baseline drops
     by more than 1.5 times that height or the new baseline lies above the previous line's top
     (baseline plus height). A line without a baseline never starts a paragraph.
   * Join the pages with a form feed character.

TeX engine of our builds, from the build logs: `pdfTeX, Version 3.141592653-2.6-1.40.22 (TeX Live 2022/dev/Debian)`. latexmk: 4.76 (version installed on the
build machine at release time; the logs do not record it).

latexmk reruns BibTeX when a `.bib` file is present, so a shipped `.bbl` can be regenerated with
the local TeX Live styles (it happened for 3 of the 40 papers); the PDF hashes are of these builds.

The patches were verified while building this release: unpacking each arXiv source, applying the
released patch and comparing the result with the file we built from reproduced all
80 modified files byte for byte; the SHA-256 of every built PDF equals that
of the benchmark input.
