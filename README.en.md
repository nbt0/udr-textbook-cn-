<div align="center">

[简体中文](README.md) · **English**

# Univariate Probability Distributions and Their Relationship Network

**一元概率分布及其关系网络教程**

Fourth Edition · Full-Vector Bilingual Textbook & Reference Handbook (English 689 pp · Simplified Chinese 617 pp · 76 distributions · 124 directed relationships · 77 property badges)

[**Interactive Web Atlas (English)**](https://nbt0.github.io/udr-textbook-cn-/en/) · [**中文版图谱**](https://nbt0.github.io/udr-textbook-cn-/) · [**Download Full PDF (Releases)**](https://github.com/nbt0/udr-textbook-cn-/releases/latest) · [**Download Offline Web Bundle**](https://github.com/nbt0/udr-textbook-cn-/releases/latest) · [**Bilingual Glossary**](GLOSSARY.md)

</div>

---

<table>
<tr>
<td width="38%" align="center" valign="top">
<img src="assets/cover_s1.jpg" alt="Cover of Univariate Probability Distributions and Their Relationship Network, Fourth Edition" width="100%"/>
</td>
<td width="62%" valign="top">

### Overview

Built around Lawrence M. Leemis and Jacquelyn T. McQueston's *Univariate Distribution Relationships* (UDR) chart, this project reorganizes the system along the **Central Limit Theorem (CLT)** into 13 progressive chapters and 3 quick-reference appendices. It is designed both as a readable textbook and as a day-to-day lookup handbook, strictly open-source, free, and non-commercial.

- **Complete coverage**: 76 univariate probability distributions, 124 directed relationships (transformations, special cases, limiting cases, and Bayesian mixtures), and 77 property badges.
- **Pure-vector PDF**: 689 pages in English and 617 pages in Simplified Chinese, with no raster figures. Chapters 2–13 each open with a full-color vector relationship map whose numbered badges jump directly to the matching proofs.
- **Standalone sections & two-way derivations**: Every distribution starts on a new page with a PDF/PMF plot, historical background, step-by-step derivations, a local relationship diagram, and clickable incoming/outgoing edge tables.
- **Three reference appendices**: Appendix A (summary table of core formulas and moments for all 76 distributions), Appendix B (two-way index of all 124 edges plus shortest paths between any two distributions), and Appendix C (summary of the 10 property-badge classes and supplementary proofs).
- **Bilingual glossary & index**: 118 core terms registered via `\newterm`, mapped 1:1 to [GLOSSARY.md](GLOSSARY.md), with a clickable page index at the end of the book.
- **Companion interactive atlas**: Browse live on GitHub Pages in [English](https://nbt0.github.io/udr-textbook-cn-/en/) or [Simplified Chinese](https://nbt0.github.io/udr-textbook-cn-/) (with an in-page `EN / 中文` switcher that preserves the current distribution or edge), with all 124 edge derivations, all 76 distribution notes, and live parameter sliders.

*Language note: `v1.1.1` adds the bilingual three-part `Preface` (human authors Fangmu & Penghaoren plus AI co-authors Gemini 4 Neon && GPT-6.3 Astra) to both the 689-page English PDF (`manuscript-en/`) and the 617-page Simplified Chinese PDF (`manuscript/`), alongside the bilingual offline web atlas ZIP bundles.*

</td>
</tr>
</table>

---

## Full Distribution Relationship Chart (Vector)

The diagram below corresponds to **Figure 1.2** in Chapter 1, redrawn as pure vector graphics from the Leemis–McQueston chart and color-coded into 12 zones matching Chapters 2–13. Click the image to inspect the `1433 × 2003` PNG (the PDF version scales cleanly to any zoom level):

<div align="center">
<a href="assets/fig_master_chart.png">
<img src="assets/fig_master_chart.png" alt="Full univariate distribution relationship chart (vector, 76 distributions and 124 directed relationships)" width="100%"/>
</a>
</div>

---

## Interactive Web Atlas

Live site: **[English](https://nbt0.github.io/udr-textbook-cn-/en/)** (<https://nbt0.github.io/udr-textbook-cn-/en/>) · **[简体中文](https://nbt0.github.io/udr-textbook-cn-/)**

The web atlas focuses on **connections and lookup** rather than acting as a passive dictionary. It supports light/dark themes and an animated pulse / static toggle (respecting the system `prefers-reduced-motion` setting). Two standalone offline archives are provided in `v1.1.0`: `UDR_Interactive_Atlas_v4_EN_Offline.zip` (~566 KB, English) and `UDR_Interactive_Atlas_v4_Offline.zip` (~556 KB, Simplified Chinese). Each archive contains only two self-contained plaintext HTML files (`index.html` and `relation.html`, with all CSS and JS inlined). Unzip and double-click `index.html` to run offline; to enable the in-page `EN / 中文` switcher offline, unzip the English archive into an `en/` subfolder inside the Chinese directory. When online, KaTeX loads automatically for sharp formula rendering.

### 1. Global Interactive Relationship Map

Highlight regions by part and distinguish relationship types by line style (solid = transformation, dotted = special case, dashed = limiting, dash-dot = Bayesian mixture). Click any node to view a live PDF/PMF plot, core formulas, and direct incoming/outgoing edges in the side panel, run **shortest-path** lookup between any two distributions, and track reading progress across all 76 distributions.

<img src="assets/web_atlas.png" alt="Global interactive relationship map interface" width="100%"/>

### 2. Distribution Lab & Local Network

Opening any distribution displays its **1-hop direct / 2-hop extended network** at the top (click an edge or pill to open the textbook derivation; click a neighbor node to jump straight to that distribution), paired below with interactive PDF/CDF parameter sliders and reference-curve comparison.

<img src="assets/web_lab_normal.png" alt="Normal distribution interactive lab and 1-hop local relationship network" width="100%"/>

### 3. Derivation Detail Page (Book Proofs + Dual Live Curves)

Clicking any relationship edge or derivation button opens a dedicated page showing the textbook proposition and step-by-step derivation on the left (124/124 edges and 76/76 distributions), alongside synchronized live curves, means, and variances for the source and target distributions on the right.

<img src="assets/web_relation_bn.png" alt="Derivation detail page for the binomial-to-normal limiting relationship" width="100%"/>

### 4. Fan-Out Layout for High-Degree Hubs

For heavily connected hubs such as the Standard uniform distribution (3 incoming, 13 outgoing edges), the local graph switches to a single-column fan-out with staggered parallel-edge badges so every line and label remains readable.

<img src="assets/web_relation_dist.png" alt="Standard uniform local relationship network with 13 outgoing edges" width="100%"/>

---

## Table of Contents & Chapter-Opening Maps

The book follows a single progressive ordering: Chapter 1 sets up the master chart and core tools (CDF/Jacobian methods, order statistics, MGFs/characteristic functions); **Part I** builds toward the Central Limit Theorem; **Part II** moves beyond the CLT by relaxing assumptions such as finite variance into extreme-value, heavy-tailed, and Cauchy families; and **Part III** covers finite sampling, Bayesian mixtures, discrete heavy tails, noncentral sampling distributions, and the inverse Gaussian family.

<table>
<tr>
<td width="56%" valign="top">

| Chapter | Title | Sections |
| :--- | :--- | :---: |
| Chapter 1 | Preliminaries and Guide to the Distribution Network | 7 |
| **Part I** | **Core Pillars and Convergence to the CLT** | |
| Chapter 2 | Fundamental Discrete Counting Distributions | 8 |
| Chapter 3 | The Standard Uniform Hub and Bounded-Support Families | 13 |
| Chapter 4 | The Exponential Hub, Memorylessness, and Phase-Type / Laplace Families | 7 |
| Chapter 5 | The Gamma Family and Generalized Gamma Network | 6 |
| Chapter 6 | The Normal Core and Classical Sampling Distributions | 9 |
| **Part II** | **Beyond Normality: Breaking CLT Assumptions** | |
| Chapter 7 | Reliability, Weibull, and Extreme-Value Families | 10 |
| Chapter 8 | Heavy-Tailed, Pareto, and Log-Logistic Families | 6 |
| Chapter 9 | Cauchy, Hyperbolic-Secant, and Circular Families | 6 |
| **Part III** | **Compound Sampling and Advanced Topics** | |
| Chapter 10 | Finite Sampling, Bayesian Discrete Mixtures, and Power-Series Families | 9 |
| Chapter 11 | Heavy-Tailed Discrete, Discrete Weibull, and Benford's Law | 5 |
| Chapter 12 | Noncentral Sampling Distributions | 6 |
| Chapter 13 | First-Passage Times and the Inverse Gaussian Family | 3 |
| **Appendices** | | |
| Appendix A | Summary Table of Core Formulas and Moments (76 Distributions) | 13 |
| Appendix B | Two-Way Index of 124 Directed Edges & Shortest-Path Tables | 3 |
| Appendix C | Summary of 10 Property-Badge Classes & Supplementary Proofs | 5 |

</td>
<td width="44%" align="center" valign="top">
<a href="assets/fig_ch06_normal_map.png">
<img src="assets/fig_ch06_normal_map.png" alt="Chapter 6 opening vector relationship map for the normal core and classical sampling distributions" width="100%"/>
</a>
<br/>
<sub>Chapter 6 opening vector map: blue boxes mark distributions covered in this chapter, blue badges link directly to their proofs, and gray badges mark incoming edges from other chapters.</sub>
</td>
</tr>
</table>

---

## Repository Structure

Large compiled binaries (the full PDF and offline web archive) are distributed through [GitHub Releases](https://github.com/nbt0/udr-textbook-cn-/releases). The `main` branch keeps only version-controlled source files, GitHub Pages output, and documentation:

```text
.
├── manuscript/                          # Full Chinese XeLaTeX source (ready to clone and build)
│   ├── main.tex                         # Entry point (preamble, metadata, chapter order)
│   ├── mathtranslations-translation-template.cls  # Upstream template (unmodified)
│   ├── references.bib                   # BibLaTeX bibliography (102 entries)
│   ├── chapters/                        # Front matter, Chapters 1–13, Appendices A–C
│   └── graphics/                        # Vector cover PDF, template logo, and figures
├── manuscript-en/                       # Full English XeLaTeX source (article class, no ctex/xeCJK)
│   ├── main.tex                         # Entry point (preamble, metadata, chapter order)
│   ├── references.bib                   # BibLaTeX bibliography (102 entries)
│   ├── chapters/                        # Front matter, Chapters 1–13, Appendices A–C (17 .tex files)
│   └── graphics/                        # English S1 cover PDF and Chapter 1 vector figure sources/PDFs
├── docs/                                # GitHub Pages root (self-contained HTML)
│   ├── index.html                       # Interactive master atlas & lab (Chinese)
│   ├── relation.html                    # Derivation detail & local network (Chinese)
│   ├── en/                              # Interactive atlas (English, full translation)
│   │   ├── index.html
│   │   └── relation.html
│   └── .nojekyll
├── assets/                              # Cover, master chart, and screenshots for README
├── GLOSSARY.md                          # 118-entry Chinese–English glossary
├── LICENSE                              # Dual license (CC BY-NC-SA 4.0 / MIT)
├── NOTICE.md                            # Third-party sources and attribution
├── README.md                            # Chinese README
└── README.en.md                         # English README
```

---

## Building Locally & Quality Checks

### Requirements (Chinese Fourth Edition)

- TeX Live or TinyTeX with `xelatex`, `biber`, `ctex`, `xeCJK`, `biblatex`, `tikz`, `tikz-cd`, `tabularx`, `adjustbox`, and `needspace`
- Simplified Chinese fonts: `Fandol` (`FandolSong`, `FandolKai`, `FandolFang`, available on [CTAN fandol](https://ctan.org/pkg/fandol)) and `CMUSerif` (Computer Modern Unicode)

### Build Commands

```bash
cd manuscript
mkdir -p generated/chapters
: > generated/only.tex

LC_ALL=C xelatex -interaction=nonstopmode -output-directory=generated main.tex
biber --output-directory=generated generated/main
LC_ALL=C xelatex -interaction=nonstopmode -output-directory=generated main.tex
LC_ALL=C xelatex -interaction=nonstopmode -output-directory=generated main.tex
```

The output is written to `manuscript/generated/main.pdf`. Because the book contains extensive pure-vector TikZ diagrams, a full three-pass build takes roughly 20–30 minutes on a typical laptop CPU. When editing a single chapter, write a directive such as `\includeonly{chapters/ch08_normal_sampling}` into `generated/only.tex` for a fast partial rebuild. *(Note: several chapter filenames in `manuscript/chapters/` retain their earlier numbering; the actual reading order is defined by the `\include` sequence in `main.tex`.)*

### Verification Record (`v1.1.1`, Chinese Fourth Edition)

- Output size & structure: `617` pages (`5,814,009` B, adding the 2-page `序言`), `17/17 PASS` unit validation, `118/118` `\newterm` glossary alignment
- Strict audit (`audit_latex.py --strict`): `0` errors, `0` warnings
- Build log (`main.log`): `0` warnings, `0` `Overfull \hbox`, `0` missing characters
- Embedded fonts: Simplified `FandolSong` / `FandolKai` / `FandolFang`, `CMUSerif`, and standard TeX `CM` / `AMS` math fonts (no Japanese CJK glyph fallback)
- Web export: `124 / 124` edge derivations and `76 / 76` distribution entries exported cleanly with zero leaked raw TeX macros

### Requirements & Build Commands (English Fourth Edition)

- TeX Live or TinyTeX with `xelatex`, `biber`, `fontspec`, `biblatex`, `tikz`, `tikz-cd`, `tabularx`, `adjustbox`, and `needspace` (standard `article` class; `ctex` and `xeCJK` are not required)
- Font: `CMUSerif` (Computer Modern Unicode)

```bash
cd manuscript-en
mkdir -p generated/chapters
: > generated/only.tex

LC_ALL=C xelatex -interaction=nonstopmode -output-directory=generated main.tex
biber --output-directory=generated generated/main
LC_ALL=C xelatex -interaction=nonstopmode -output-directory=generated main.tex
LC_ALL=C xelatex -interaction=nonstopmode -output-directory=generated main.tex
```

The output is written to `manuscript-en/generated/main.pdf`, and single-chapter partial builds work via `generated/only.tex` in the same way as the Chinese edition.

### Verification Record (`v1.1.1`, English Fourth Edition)

- Output size & structure: `689` pages (`5,195,270` B, adding the 2-page `Preface`), `17/17 PASS` unit validation, `118/118` `\newterm` glossary alignment
- Strict audit (`audit_latex.py --strict`): `0` errors, `0` warnings
- Build log (`main.log`): `0` errors, `0` warnings, `0` missing characters, `0` `Overfull \hbox`, `0` `Overfull \vbox`
- Embedded fonts & navigation: `CMUSerif` and standard TeX math fonts (`0` Fandol), full GoTo links and PDF bookmarks

---

## Roadmap

- **Chinese maintenance (`v1.0.x`)**: fix minor leftover details (such as the stray "third edition" reference on PDF p. 24 in Chapter 1, already corrected in the English edition) along with any reader-reported typos.
- **Bilingual / English web atlas (shipped in `v1.1.0`)**: full English and Simplified Chinese interactive atlas on GitHub Pages with a query-preserving `EN / 中文` switcher, covering all 124 edge derivations and 76 distribution notes, plus both standalone offline ZIP bundles.
- **English textbook (`manuscript-en/`, shipped in `v1.1.0`, updated in `v1.1.1`)**: complete 689-page full-vector English PDF and standalone XeLaTeX source covering front matter, Chapters 1–13, and Appendices A–C.
- **Community errata**: review and fold in corrections submitted via Issues and Pull Requests.

---

## Errata & Contributing

Bug reports and pull requests are very welcome. Whether you spot a typo, a proof slip, an ambiguous parameter convention, a typesetting quirk, or a frontend issue, please open an **Issue** (including the PDF or printed page number, chapter/section number, and a screenshot if helpful) or submit a **Pull Request** directly against `manuscript/chapters/` or `manuscript-en/chapters/`.

---

## Credits, Sources & License

- **Human authors**: Penghaoren (蓬蒿人) && Fangmu (方木)
- **AI assistants**: Gemini 4 Neon && GPT-6.2 Astra -> GPT-6.3 Astra
- **Source framework**: Lawrence M. Leemis & Jacquelyn T. McQueston, *"Univariate Distribution Relationships"*, *The American Statistician*, 2008, 62(1), 45–53 (DOI: `10.1198/000313008X270448`); interactive chart site: <https://www.math.wm.edu/~leemis/chart/UDR/UDR.html>. This repository does not redistribute any HTML pages, raster images, or PDF proof files from the original website. All rights to the original paper and chart remain with the authors and publisher. If the authors or publisher have any concern, please open an Issue or contact us and we will promptly revise or remove the material.
- **Typesetting template**: [MathTranslations](https://mathtranslations.org/guide/) open-source template (MIT License; `.cls` and `logo.pdf` are kept unmodified from upstream).
- **Dual license**: see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
  - Textbook prose, independent derivations, redrawn vector figures, and `GLOSSARY.md`: **CC BY-NC-SA 4.0** (free, open-source, non-commercial study and sharing).
  - Companion interactive frontend (`docs/`) and template files: **MIT License**.
