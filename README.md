# CV

Brett Longworth's CV, built with [Quarto](https://quarto.org) → Typst PDF and standalone HTML.

## Build

    quarto render

Outputs `cv.pdf` and `cv.html`. A post-render hook (`scripts/bold_bib_names.py`) bolds my name in the bibliography and recompiles the PDF (needs `typst` on PATH).

## Update publications

    uv run scripts/update_references.py [--dry-run]

Pulls DOI works from ORCID, fetches BibTeX from Crossref, and appends new entries to `references.bib`. Works without DOIs are listed for manual entry.

## Files

- `cv.qmd` — CV content
- `references.bib` — publications (all cited via `nocite: @*`)
- `_quarto.yml` — render config; `cv-style.typ` — Typst styling; `apa.csl` — citation style
