# pannotator introductory vignette


This repository contains the introductory vignette and user instructions
for pannotator: an R package for annotating 360 panospheric imagery.

A web version is available
[here](https://nunzioknerr.github.io/pannotator_package_vignette/)

The interface figures were refreshed on 4 December 2026 from the local working
tree of pannotator 1.1.1 in `../pannotator_package_source`. Figures 1–5, 7, 8, and
10 use current application captures or saved example annotations; the ecological
examples in Figures 6, 9, 11, and 12 are retained.

Figure preparation scripts are in `scripts/`. `prepare-figure-kmz.ps1` makes a
copy of the sample KMZ with shorter filenames while preserving every image byte.
`launch-figure-session.R` runs the source package with an isolated copy of the
example project's lookups and help files. Browser captures are stored in
`.figure-workspace/captures/`; `build-figure-images.ps1` crops and assembles them,
and `render-export-figure.R` renders Figure 10 from saved records. The green
polygon in Figure 4 and the new annotations are illustrative examples.

Rebuild the published vignette with
`quarto render pannotator_vignette.qmd --to html` and
`quarto render pannotator_vignette.qmd --to pdf`.
