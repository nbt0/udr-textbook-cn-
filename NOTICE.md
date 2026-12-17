# Attribution & Third-Party Notices

## 1. Univariate Distribution Relationships (UDR)

The distribution taxonomy, parameterization references, and directed relationship network in this textbook are derived from the academic work of Lawrence M. Leemis and Jacquelyn T. McQueston:

- **Paper**: Lawrence M. Leemis and Jacquelyn T. McQueston, *"Univariate Distribution Relationships"*, *The American Statistician*, Vol. 62, No. 1, pp. 45–53, 2008. DOI: `10.1198/000313008X270448`.
- **Interactive Chart Website**: <https://www.math.wm.edu/~leemis/chart/UDR/UDR.html>

This repository does **not** redistribute any original HTML pages, raster images, or PDF proof files mirrored from the UDR website. All Chinese explanations, restructured chapters, vector TikZ diagrams, interactive web views, and supplementary derivations are independently written/redrawn for non-commercial educational and academic study.

If the original authors or publisher have any concern regarding scope or attribution, please open an issue or contact the repository maintainer and we will promptly revise or remove the affected material.

## 2. MathTranslations LaTeX Template

The Chinese XeLaTeX document class `manuscript/mathtranslations-translation-template.cls` and `manuscript/graphics/logo.pdf` are based on the official MathTranslations template package (<https://mathtranslations.org/guide/>), kept unmodified from the upstream release (`2026-09-11`), authorized under the MIT License (Copyright (c) 2026 MathTranslations and contributors).

## 3. Fonts & Optional Client-Side Math Rendering

- **PDF Fonts**: Typeset using Fandol Simplified Chinese fonts (`FandolSong`, `FandolKai`, `FandolFang`, CTAN `fandol`), Computer Modern Unicode (`CMUSerif`), and standard TeX Computer Modern / AMS math fonts.
- **Interactive Web Frontend (`docs/`)**: Works fully offline with an embedded structured HTML math renderer. When online, pages optionally load **KaTeX** (`0.16.22`, MIT License, <https://katex.org/>) via jsDelivr for enhanced math typesetting.
- **Motion & Diagram Patterns**: Local relationship network animations and reduced-motion (`prefers-reduced-motion`) toggles draw inspiration from [archify](https://github.com/tt-a1i/archify).

## 4. Authorship & AI Collaboration

- **人类**: 蓬蒿人 && 方木
- **AI**: Gemini 4 Neon && GPT-6.2 Astra -> GPT-6.3 Astra
