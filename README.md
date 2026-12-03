# Prill-Exceptional Étale Covers from Raynaud Bundles

This repository contains a short preprint on Prill's problem for smooth projective complex curves. For every curve of genus $g\ge 2$, it constructs a connected finite étale Galois cover for which every fibre divisor $f^{-1}(p)$ has $h^0(X,\mathcal O_X(f^{-1}(p)))\ge2$. The theorem does not assert an optimal degree or a basepoint-free pencil.

## Manuscripts

- [English PDF](output/pdf/Prill_Raynaud.pdf)
- [中文版](output/pdf/Prill_Raynaud_Chinese.pdf)

## Publication record

- [First archived version: `v1.0.0-preprint`](https://github.com/FDmd233/prill-raynaud-covers/tree/v1.0.0-preprint), dated 10 July 2026.
- [Current release: `v1.0.1-preprint`](https://github.com/FDmd233/prill-raynaud-covers/releases/tag/v1.0.1-preprint), published on 10 July 2026.

The [archived LaTeX sources](https://github.com/FDmd233/prill-raynaud-covers/tree/v1.0.1-preprint/source), [build script](https://github.com/FDmd233/prill-raynaud-covers/blob/v1.0.1-preprint/build.ps1), and [historical checksums](https://github.com/FDmd233/prill-raynaud-covers/blob/v1.0.1-preprint/CHECKSUMS.sha256) are retained at `v1.0.1-preprint`. On the current branch, [`CHECKSUMS.sha256`](CHECKSUMS.sha256) records the two published PDF files under their current names. The automated check verifies those exact bytes; it does not rebuild the tagged sources or check the proof.

Citation metadata is available in [`CITATION.cff`](CITATION.cff).

### Rebuild the archived manuscripts

From a checkout of [v1.0.1-preprint](https://github.com/FDmd233/prill-raynaud-covers/tree/v1.0.1-preprint), run these commands at the repository root with TeX Live and `latexmk`. The [English configuration](https://github.com/FDmd233/prill-raynaud-covers/blob/v1.0.1-preprint/latexmkrc) selects pdfLaTeX with NewTX; the [Chinese configuration](https://github.com/FDmd233/prill-raynaud-covers/blob/v1.0.1-preprint/latexmk-zh.rc) selects XeLaTeX with CTeX, TeX Gyre Termes, and TeX Gyre Termes Math.

~~~sh
export LC_ALL=C SOURCE_DATE_EPOCH=1783641600 FORCE_SOURCE_DATE=1
latexmk -norc -r ./latexmkrc ./source/paper.tex
latexmk -norc -r ./latexmk-zh.rc ./source/paper-zh.tex
~~~

The commands write `build/paper.pdf` and `build/paper-zh.pdf` without replacing either archived PDF. In a Linux rebuild, both had four A4 pages and resolved references. The English extraction matched the archived text page for page, but its rendering was not pixel-identical. The Chinese archive embeds SimSun, SimHei and KaiTi; a rebuild with Fandol substitutes is useful for checking compilation, not for reproducing the historical layout.

## Independent proof verification

- [Four-page English manuscript: point-by-point proof audit](verification/PRILL_RAYNAUD_PROOF_AUDIT.md). The audit verifies the logical chain from the cited Raynaud/Mukai vector-bundle results to the claimed connected Galois cover; it records the external assumptions and the absence of TeX sources on the current branch explicitly. This is a mathematical audit, not journal peer review.

## AI assistance

OpenAI GPT-5.6 Sol was used during parts of the drafting and checking process.
