# parrot.knowledge.pageindex._pymupdf

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.1/packages/ai-parrot/src/parrot/knowledge/pageindex/_pymupdf.py)

Tolerant PyMuPDF import shared by the PageIndex PDF modules.

PyMuPDF ships under two import names: ``pymupdf`` (current) and ``fitz`` (the legacy alias still
used by older releases). ``pymupdf`` is ``None`` when neither is installed, so callers keep their
existing ``if pymupdf is None`` guards.

## Alias `pymupdf`

Re-exported from `fitz`.
