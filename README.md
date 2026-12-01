# Anthropic's four lattice papers (November 2026): a beginner's guide

A short, beginner-friendly guide to the four lattice papers that Anthropic released on 30 November 2026: one quantum attack on structured (module) lattices, and three reductions that strengthen the foundations of lattice-based cryptography.

**[Read the guide (PDF, 16 pages)](anthropic_lattice_papers_beginners_guide.pdf)**

> **AI-generated content.** The guide and its figures were written by Claude (Claude Opus 5.5), an AI model made by Anthropic, at the request of Ammar Daskin. Anthropic also published the four papers discussed here, so this is not an independent review. The summaries may contain errors: check every claim against the papers and the CIRG statement before relying on it.

## What the guide covers

1. **The big picture**: lattices and Gram matrices in one minute, why cryptographers care, what a reduction is, the four papers at a glance with a reduction map, and whether today's encryption is affected (it is not).
2. **Paper 1**: a quasi-polynomial quantum algorithm for Module-LWE of fixed rank, explained through Simon's algorithm, one binary digit at a time. A notation table and a small worked example (a rotated square lattice) run through all six steps. A final part compares polynomial, quasi-polynomial and exponential growth and explains why the algorithm is "galactic" (far too expensive to run).
3. **Paper 2**: breaking SIS or LWE would let you find genuinely short lattice vectors.
4. **Paper 3**: a converse of the dual attack; for small noise, the dual attack is essentially the best attack on LWE.
5. **Paper 4**: encryption based on GapSVP with an approximation factor close to *n*, using only classical reductions.
6. **How the papers fit together**: the ideas they share.
7. **Background story**: the 2026 dihedral coset preprint, its refutation by Gupte, Ragavan and Zhandry, and why Paper 1 is not covered by that refutation.
8. **Open questions**, and an appendix with a glossary and formal definitions.

## Repository layout

```
anthropic_lattice_papers_beginners_guide.pdf   the guide
latex/
  beginners_guide.tex                          LaTeX source of the guide
  figures/
    fig-lattice-basics.tex / .pdf              lattice and noisy-point figure (TikZ)
    fig-simon-paper1.tex / .pdf                Simon's algorithm vs Paper 1 (TikZ)
    fig-pipeline.png                           Paper 1 pipeline
    fig-map.png                                reduction map
    fig-tree.png                               copy tree: Paper 1 vs DCP
```

## Building from source

The figure PDFs are included, so the guide builds directly with a standard TeX Live installation:

```bash
cd latex
latexmk -pdf beginners_guide.tex
```

To rebuild the TikZ figures after editing them:

```bash
cd latex/figures
pdflatex fig-lattice-basics.tex
pdflatex fig-simon-paper1.tex
```

The source also compiles on Overleaf: upload the `latex` folder and set `beginners_guide.tex` as the main document.

## Sources

- The four papers and their Lean 4 formalization: [anthropics/formal-math, `lattices` folder](https://github.com/anthropics/formal-math/tree/main/lattices)
- Cryptography Incident Review Group: [Initial Assessment of Anthropic's Findings on Lattice Cryptography](https://cirg.org/statements/1/) (30 November 2026)
- D. R. Simon, [A Polynomial-Time Quantum Algorithm for the Dihedral Coset Problem](https://eprint.iacr.org/2026/1591), ePrint 2026/1591
- A. Gupte, S. Ragavan, M. Zhandry, [The ePrint:2026/1591 Quantum Algorithm Does Not Solve DCP](https://eprint.iacr.org/2026/1693), ePrint 2026/1693
- NIST, [FIPS 203 (ML-KEM)](https://csrc.nist.gov/pubs/fips/203/final) and [FIPS 204 (ML-DSA)](https://csrc.nist.gov/pubs/fips/204/final)

## License

[MIT](LICENSE). Copyright (c) 2026 Ammar Daskin.
