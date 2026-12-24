<div align="center">

[简体中文](README.md) · **English**

# Univariate Probability Distributions and Their Relationship Network

**一元概率分布及其关系网络教程**

Sixth Edition · Full-Vector Bilingual Textbook & Reference Handbook (English 668 pp · Simplified Chinese 637 pp · 76 distribution nodes · 123 directed relationships · 76 valid property badges)

[**Interactive Web Atlas (English)**](https://nbt0.github.io/udr-textbook-cn-/en/) · [**中文版图谱**](https://nbt0.github.io/udr-textbook-cn-/) · [**Download Full PDF (v2.0.0)**](https://github.com/nbt0/udr-textbook-cn-/releases/tag/v2.0.0) · [**Download Offline Web Bundle (v2.0.0)**](https://github.com/nbt0/udr-textbook-cn-/releases/tag/v2.0.0) · [**Bilingual Glossary**](GLOSSARY.md)

</div>

---

<table>
<tr>
<td width="38%" align="center" valign="top">
<img src="assets/cover_s1.jpg" alt="Cover of Univariate Probability Distributions and Their Relationship Network, Sixth Edition" width="100%"/>
</td>
<td width="62%" valign="top">

### Overview

Built around Lawrence M. Leemis and Jacquelyn T. McQueston's *Univariate Distribution Relationships* (UDR) chart, this project reorganizes the system along the **Central Limit Theorem (CLT)** into 13 progressive chapters and 3 quick-reference appendices. It is designed both as a streamlined textbook focused on distribution relationships and as a day-to-day lookup handbook, strictly open-source, free, and non-commercial.

- **Complete coverage & Sixth Edition errata alignment**: 76 distribution nodes (75 univariate distributions plus 1 bivariate conjugate prior `6.8*` Gamma–normal*), 123 directed relationships (transformations, special cases, limiting cases, and Bayesian mixtures), and 76 valid property badges—audited against the public UDR errata page `about.html` (deleting 1 wrong-parameter edge and 3 incorrect S badges, adding 2 Potential S badges, and explicitly tagging unproven entries).
- **Slim five-part restructure & pure-vector PDF**: 668 pages in English and 637 pages in Simplified Chinese, with no raster figures. Chapters 2–13 each open with a full-color vector relationship map whose numbered badges jump directly to the matching proofs.
- **Relationship-first main text & Appendix C badge proofs**: Every distribution begins on a fresh page with its definition and PDF/PMF vector plot, brief historical notes, a derivation-free basic properties lookup table, and 1–2 line property-badge conclusions (with complete proofs of all 76 property badges consolidated in Appendix C via two-way links), followed on a dedicated page by the local relationship diagram, standardized five-column incoming/outgoing edge tables, and complete derivations of all 123 directed relationships.
- **Three reference appendices**: Appendix A (formulas and moments for all 76 UDR nodes), Appendix B (two-way index of all 123 directed edges plus shortest paths between any two distributions), and Appendix C (summary of the 10 property-badge classes, complete proofs of all 76 badges, bivariate prior structure, and errata disposition).
- **Bilingual glossary & index**: 118 core terms registered via `\newterm`, mapped 1:1 to [GLOSSARY.md](GLOSSARY.md), with a clickable page index at the end of the book.
- **Warm Parchment & Ink bilingual interactive atlas**: Browse live on GitHub Pages in [English](https://nbt0.github.io/udr-textbook-cn-/en/) or [Simplified Chinese](https://nbt0.github.io/udr-textbook-cn-/) with light/dark themes, zero-overflow mobile responsiveness, an in-page `EN / 中文` switcher preserving the active node or edge, inline expandable Appendix C proofs for all 76 property badges, and standalone offline HTML bundles.

*Release `v2.0.0` delivers the Sixth Edition bilingual slim PDFs (`UDR_Textbook_v6_EN_Final_S1.pdf`, 668 pp; `UDR_Textbook_v6_CN_Final_S1.pdf`, 637 pp), full XeLaTeX sources, and the redesigned Warm Parchment & Ink bilingual web atlas (online and offline ZIP bundles).*

</td>
</tr>
</table>

---

## Full Distribution Relationship Chart (Vector)

The diagram below corresponds to **Figure 1.2** in Chapter 1, redrawn as pure vector graphics from the Leemis–McQueston chart and color-coded into 12 zones matching Chapters 2–13. Click the image to inspect the `1433 × 2003` PNG (the PDF version scales cleanly to any zoom level):

<div align="center">
<a href="assets/fig_master_chart.png">
<img src="assets/fig_master_chart.png" alt="Full univariate distribution relationship chart (vector, 76 distribution nodes and 123 directed relationships)" width="100%"/>
</a>
</div>

---

## Interactive Web Atlas (Sixth Edition · Warm Parchment & Ink)

Live site: [**English**](https://nbt0.github.io/udr-textbook-cn-/en/) (<https://nbt0.github.io/udr-textbook-cn-/en/>) · [**简体中文**](https://nbt0.github.io/udr-textbook-cn-/) · [**Download Release v2.0.0**](https://github.com/nbt0/udr-textbook-cn-/releases/tag/v2.0.0)

The Sixth Edition web atlas adopts a **Warm Parchment & Ink** editorial design with light/dark themes, an animated pulse / static toggle (respecting `prefers-reduced-motion`), and zero-overflow responsive layouts on mobile screens. Two standalone offline archives are provided in `v2.0.0`: `UDR_Interactive_Atlas_v6_EN_Offline.zip` (~498 KB, English) and `UDR_Interactive_Atlas_v6_Offline.zip` (~501 KB, Simplified Chinese). Each archive contains only two self-contained plaintext HTML files (`index.html` and `relation.html`, with all CSS and JS inlined). Unzip and double-click `index.html` to run offline; to enable the in-page `EN / 中文` switcher offline, unzip the English archive into an `en/` subfolder inside the Chinese directory. When online, KaTeX loads automatically for sharp formula rendering.

### 1. Global Interactive Relationship Map (English · Warm Parchment & Ink)

Highlight regions by part and distinguish relationship types by line style (solid = transformation, dotted = special case, dashed = limiting, dash-dot = Bayesian mixture). Click any node to view a live PDF/PMF plot, core formulas, and direct incoming/outgoing edges in the side panel, run **shortest-path** lookup between any two distributions, and track reading progress across all 76 nodes.

<img src="assets/v6_web_en_01_atlas.png" alt="Sixth Edition English Warm Parchment and Ink interactive relationship atlas" width="100%"/>

### 2. Global Interactive Relationship Map (Simplified Chinese)

The Chinese and English editions share the same Warm Parchment & Ink layout and synchronized dataset across all 76 distribution nodes, 123 directed relationship derivations, and 76 Appendix C property-badge proofs, with instant in-page language switching.

<img src="assets/v6_web_zh_01_atlas.png" alt="Sixth Edition Simplified Chinese Warm Parchment and Ink interactive relationship atlas" width="100%"/>

### 3. Distribution Lab & Local Network

Opening any distribution displays its **1-hop direct / 2-hop extended network** at the top (click an edge or badge to open the textbook derivation; click a neighbor node to jump straight to that distribution), paired below with interactive PDF/CDF parameter sliders, interval probability calculation, and shape presets.

<img src="assets/v6_web_zh_02_lab_normal.png" alt="Sixth Edition Normal distribution interactive lab and 1-hop local relationship network" width="100%"/>

### 4. Derivation-Free Summary Table & Inline Appendix C Badge Proofs

On the dedicated distribution and derivation view (`relation.html`), every distribution follows the Sixth Edition five-part layout: click any property badge's **View proof (Appendix C)** toggle to expand its complete mathematical proof inline without leaving the page, alongside full derivations for all 123 directed edges.

<img src="assets/v6_web_zh_03_relation_badge.png" alt="Sixth Edition inline expandable Appendix C property badge proof view" width="100%"/>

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
| Appendix A | Formulas and Moments for the 76 UDR Nodes | 13 |
| Appendix B | Two-Way Index of 123 Directed Edges and Shortest-Path Tables | 3 |
| Appendix C | Summary of 10 Property-Badge Classes, 76 Complete Proofs & Errata | 7 |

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

### Requirements (Chinese Sixth Edition)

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

### Verification Record (`v2.0.0`, Chinese Sixth Edition)

- Output file & structure: `UDR_Textbook_v6_CN_Final_S1.pdf`, `637` pages (`5,693,576` B), `17/17 PASS` unit validation, `118/118` `\newterm` glossary alignment
- Strict audit (`audit_latex.py --strict`): `0` errors, `0` warnings
- Build log (`main.log`): `0` warnings, `0` `Overfull \hbox`, `0` `Overfull \vbox`, `0` missing characters
- Embedded fonts: Simplified `FandolSong` / `FandolKai` / `FandolFang`, `CMUSerif`, and standard TeX `CM` / `AMS` math fonts (no Japanese CJK glyph fallback)
- Web export: `123 / 123` directed edge derivations, `76 / 76` distribution nodes, and `76 / 76` Appendix C property-badge proofs synchronized with zero leaked raw TeX macros

### Requirements & Build Commands (English Sixth Edition)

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

### Verification Record (`v2.0.0`, English Sixth Edition)

- Output file & structure: `UDR_Textbook_v6_EN_Final_S1.pdf`, `668` pages (`4,953,148` B), `17/17 PASS` unit validation, `118/118` `\newterm` glossary alignment
- Strict audit (`audit_latex.py --strict`): `0` errors, `0` warnings
- Build log (`main.log`): `0` errors, `0` warnings, `0` missing characters, `0` `Overfull \hbox`, `0` `Overfull \vbox`
- Embedded fonts & navigation: `CMUSerif` and standard TeX math fonts (`0` Fandol), full GoTo links and PDF bookmarks

---

## Release Highlights (`v2.0.0`)

- **Sixth Edition slim five-part restructure**: removes repetitive single-distribution derivations from main chapters in favor of derivation-free summary tables, concise property-badge statements, standardized five-column direct edge tables, and complete derivations for all 123 directed relationships.
- **Appendix C badge proof consolidation**: consolidates complete proofs for all 76 valid property badges into Appendix C with bidirectional PDF anchors and inline expandable proof panels in the web atlas.
- **UDR errata alignment**: applies the public UDR errata (`about.html`) across both textbooks and the web atlas—removing 1 wrong-parameter edge and 3 incorrect S badges, incorporating 2 Potential S badges, re-deriving beta-binomial → negative hypergeometric, and tagging unproven entries and the bivariate `6.8*` Gamma–normal* node.
- **Warm Parchment & Ink bilingual web atlas**: redesigned typography, light/dark paper-ink themes, zero-overflow mobile layout, and updated standalone offline ZIP bundles.

---

## Errata & Contributing

Bug reports and pull requests are very welcome. Whether you spot a typo, a proof slip, an ambiguous parameter convention, a typesetting quirk, or a frontend issue, please open an **Issue** (including the PDF or printed page number, chapter/section number, and a screenshot if helpful) or submit a **Pull Request** directly against `manuscript/chapters/` or `manuscript-en/chapters/`.

---

## Credits, Public Acknowledgments & License

- **Human authors**: Penghaoren (蓬蒿人) && Fangmu (方木)
- **AI assistants**: Gemini 4 Neon && GPT-6.2 Astra → GPT-6.3 Astra
- **Public acknowledgments & source framework**: We warmly thank Prof. Lawrence M. Leemis, Jacquelyn T. McQueston, and their colleagues and Computational Operations Research (COR) students at William & Mary for creating and maintaining the *Univariate Distribution Relationships* (UDR) framework, interactive chart, and public errata documentation. Source: Lawrence M. Leemis & Jacquelyn T. McQueston, *"Univariate Distribution Relationships"*, *The American Statistician*, 2008, 62(1), 45–53 (DOI: `10.1198/000313008X270448`); interactive chart and public errata notes: <https://www.math.wm.edu/~leemis/chart/UDR/UDR.html> and <https://www.math.wm.edu/~leemis/chart/UDR/about.html>. This repository does not redistribute any HTML pages, raster images, or PDF proof files from the original website. All rights to the original paper and chart remain with the authors and publisher. If the authors or publisher have any concern, please open an Issue or contact us and we will promptly revise or remove the material.
- **Typesetting template**: [MathTranslations](https://mathtranslations.org/guide/) open-source template (MIT License; `.cls` and `logo.pdf` are kept unmodified from upstream).
- **Dual license**: see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
  - Textbook prose, independent derivations, redrawn vector figures, and `GLOSSARY.md`: **CC BY-NC-SA 4.0** (free, open-source, non-commercial study and sharing).
  - Companion interactive frontend (`docs/`) and template files: **MIT License**.
