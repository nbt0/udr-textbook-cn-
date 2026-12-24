<div align="center">

**简体中文** · [English](README.en.md)

# 一元概率分布及其关系网络教程

**Univariate Probability Distributions and Their Relationship Network**

第六版 · 全矢量中英双语教材与速查手册（中文 632 页 / 英文 663 页 · 76 个分布节点 · 123 条有向关系 · 76 项有效性质徽章）

[**在线交互图谱（中文）**](https://nbt0.github.io/udr-textbook-cn-/) · [**English Atlas**](https://nbt0.github.io/udr-textbook-cn-/en/) · [**下载完整 PDF（v2.0.0）**](https://github.com/nbt0/udr-textbook-cn-/releases/tag/v2.0.0) · [**下载离线网站压缩包（v2.0.0）**](https://github.com/nbt0/udr-textbook-cn-/releases/tag/v2.0.0) · [**中英术语表**](GLOSSARY.md)

</div>

---

<table>
<tr>
<td width="38%" align="center" valign="top">
<img src="assets/cover_s1.jpg" alt="一元概率分布及其关系网络教程 第六版封面" width="100%"/>
</td>
<td width="62%" valign="top">

### 项目简介

本书以 Lawrence M. Leemis 与 Jacquelyn T. McQueston 的一元概率分布关系图（UDR）体系为蓝本，以<strong>中心极限定理（CLT）</strong>为主线重构为由浅入深的 13 章正文与 3 份速查附录，兼作系统学习教材与日常查阅工具手册。

- **完整覆盖与第六版勘误校订**：76 个分布节点（75 种一元概率分布 + 1 个二元共轭先验节点 `6.8*` 伽马–正态分布*）、123 条有向关系（变换、特例、极限、贝叶斯混合）与 76 项有效性质徽章；对照原站公开勘误页 `about.html` 删去 1 条参数错误边与 3 项误标 S 徽章，补入 2 项 Potential S 徽章，并对未证条目作明确标注。
- **五段式瘦身重构与纯矢量 PDF**：提供中文版（632 页）与英文版（663 页）两份全矢量 PDF 及完整 XeLaTeX 源码，均不含栅格插图；第 2–13 章均以全彩矢量关系图谱开篇，图中编号可直接点击跳转至对应证明。
- **聚焦关系网络，徽章证明归口附录 C**：每个分布独立起页，精简为定义与密度/概率质量函数矢量图、背景故事、免推导基本性质速查表、1–2 行性质徽章结论（全部 76 项性质徽章完整证明统一归口附录 C 并支持双向跳转），随后专页呈现局部关系枢纽图、标准化五列直接入边/出边表及 123 条有向关系完整推导。
- **三类速查附录**：附录 A（76 个节点核心公式与数字特征总览）、附录 B（123 条有向边双向索引与任意两分布最短路径）、附录 C（十类性质徽章汇总、全部 76 项完整证明、二元先验结构与勘误归口）。
- **中英术语对照与索引**：正文 `\newterm` 登记 118 条核心术语，与 [GLOSSARY.md](GLOSSARY.md) 一一对应，文末附可点击页码索引。
- **纸墨风双语交互图谱**：全新 <strong>Warm Parchment &amp; Ink（纸墨风）</strong>排版，支持 [中文版](https://nbt0.github.io/udr-textbook-cn-/) 与 [英文版](https://nbt0.github.io/udr-textbook-cn-/en/) GitHub Pages 在线浏览（页内一键切换语言并保留当前分布或关系、浅/深主题切换、移动端零溢出），支持在分布页面原地点击展开附录 C 性质徽章完整证明，并提供中英文离线双 HTML 压缩包。

</td>
</tr>
</table>

---

## 全书分布关系总图（纯矢量）

下图对应教材第 1 章 **图 1.2**，据 Leemis–McQueston 原图使用纯矢量重绘并按第 2–13 章 12 个分区着色（点击图片可查看 `1433 × 2003` 高清大图；PDF 版支持无限放大）：

<div align="center">
<a href="assets/fig_master_chart.png">
<img src="assets/fig_master_chart.png" alt="全书一元分布关系总图（纯矢量，76 个分布节点与 123 条有向关系）" width="100%"/>
</a>
</div>

---

## 在线交互关系图谱（第六版 · 纸墨风）

访问地址：[**中文版**](https://nbt0.github.io/udr-textbook-cn-/) · [**English**](https://nbt0.github.io/udr-textbook-cn-/en/) · [**Release v2.0.0 下载**](https://github.com/nbt0/udr-textbook-cn-/releases/tag/v2.0.0)

第六版交互站全新升级为 <strong>纸墨风（Warm Parchment &amp; Ink）</strong> 视觉体系，提供浅色纸墨/深色主题切换、动态脉冲/静止模式切换（遵循系统 `prefers-reduced-motion` 设置）及移动端自适应零溢出布局。离线版提供 `UDR_Interactive_Atlas_v6_Offline.zip`（约 501 KB，中文）与 `UDR_Interactive_Atlas_v6_EN_Offline.zip`（约 498 KB，英文）两个压缩包，各自仅包含 `index.html` 与 `relation.html` 两个自包含明文 HTML 文件（全部 CSS 与 JS 均已内联），解压后双击即可在无网环境下运行；若需离线使用页内语言切换，可将英文包解压至中文目录的 `en/` 子目录中。联网时自动加载 KaTeX 增强公式渲染。

### 1. 全局交互关系总图（中文纸墨风）

按篇章高亮、按关系类型区分线型（变换实线、特例点线、极限虚线、贝叶斯点划线），点击任意节点即可在右侧查看实时密度/概率质量曲线、核心公式与直接入/出边，并支持任意两分布间的**最短路径**检索与 76 项查阅进度记录。

<img src="assets/v6_web_zh_01_atlas.png" alt="第六版中文纸墨风全局交互关系总图界面" width="100%"/>

### 2. 分布交互实验室与局部关系网络

进入任意分布后，页面顶部直接呈现该分布的 **1 跳直接关系 / 2 跳延伸网络**（点击连线或编号跳转至对应教材推导页，点击邻近节点直接切换分布），下方配套 PDF/CDF 实时参数滑块、区间概率计算与典型形态预设对比。

<img src="assets/v6_web_zh_02_lab_normal.png" alt="第六版正态分布纸墨风交互实验室与 1 跳局部关系网络" width="100%"/>

### 3. 免推导速查表与性质徽章原地展开（附录 C 联动）

在独立关系与原文页中，每个分布按第六版五段式结构呈现免推导基本性质速查表与性质徽章结论；点击任意性质徽章的“查看证明（附录 C）”即可原地折叠/展开对应的完整数学证明，并同步支持 123 条有向关系推导查阅。

<img src="assets/v6_web_zh_03_relation_badge.png" alt="第六版性质徽章原地点击展开附录 C 完整证明界面" width="100%"/>

### 4. 英文版纸墨风全局交互图谱

英文版与中文版共享同一纸墨风排版与数据结构，覆盖全部 76 个节点、123 条有向关系推导与 76 项附录 C 性质徽章证明，页内可一键在中文与英文视图间切换。

<img src="assets/v6_web_en_01_atlas.png" alt="第六版英文纸墨风全局交互关系总图界面" width="100%"/>

---

## 目录结构与章首图谱

全书按由浅入深的统一顺序编排：先在第 1 章建立关系总图与变换/特征函数方法，再经第一篇汇流至中心极限定理，随后在第二篇打破有限方差等前提进入极值、重尾与柯西分布，最后在第三篇展开有限抽样、贝叶斯混合、离散重尾、非中心抽样与逆高斯分布。

<table>
<tr>
<td width="56%" valign="top">

| 章节 | 标题 | 小节数 |
| :--- | :--- | :---: |
| 第 1 章 | 预备方法与全书分布关系导览 | 7 |
| **第一篇** | **核心分布支柱与中心极限定理汇流** | |
| 第 2 章 | 基础离散计数族 | 8 |
| 第 3 章 | 标准均匀枢纽与有界支撑分布族 | 13 |
| 第 4 章 | 指数分布枢纽、无记忆性与相型/拉普拉斯族 | 7 |
| 第 5 章 | 伽马族与广义伽马转换网络 | 6 |
| 第 6 章 | 正态核心与经典抽样分布体系 | 9 |
| **第二篇** | **走出正态：打破中心极限定理前提** | |
| 第 7 章 | 可靠性、威布尔与极值生存分析族 | 10 |
| 第 8 章 | 重尾、帕累托与对数逻辑斯蒂族 | 6 |
| 第 9 章 | 柯西、双曲正割与圆周分布族 | 6 |
| **第三篇** | **复合抽样与高等统计专题** | |
| 第 10 章 | 有限抽样、贝叶斯离散混合与幂级数族 | 9 |
| 第 11 章 | 重尾离散、离散威布尔与首位数字律 | 5 |
| 第 12 章 | 非中心抽样分布族 | 6 |
| 第 13 章 | 首达时与逆高斯族 | 3 |
| **附录** | | |
| 附录 A | 76 个 UDR 节点的核心公式与数字特征速查表 | 13 |
| 附录 B | 123 条有向关系边双向索引与任意两分布最短路径速查表 | 3 |
| 附录 C | 十类性质徽章汇总、76 项完整证明与勘误归口 | 7 |

</td>
<td width="44%" align="center" valign="top">
<a href="assets/fig_ch06_normal_map.png">
<img src="assets/fig_ch06_normal_map.png" alt="第 6 章正态核心与经典抽样分布体系开篇关系图" width="100%"/>
</a>
<br/>
<sub>第 6 章开篇矢量关系图：蓝框为本章分布，蓝色编号可直达对应小节推导，灰色编号标注外章入边。</sub>
</td>
</tr>
</table>

---

## 仓库结构

编译后的大体积 PDF 与离线压缩包统一通过 [GitHub Releases](https://github.com/nbt0/udr-textbook-cn-/releases) 分发，`main` 分支仅保留可版本控制的源码、GitHub Pages 静态页与文档资源：

```text
.
├── manuscript/                          # 中文版完整 XeLaTeX 源码（可直接克隆编译）
│   ├── main.tex                         # 主入口（导言区、元数据与章次编排）
│   ├── mathtranslations-translation-template.cls  # 官方排版模板（未修改）
│   ├── references.bib                   # BibLaTeX 参考文献库
│   ├── chapters/                        # frontmatter、第 1–13 章与附录 A–C
│   └── graphics/                        # 封面矢量 PDF、模板 logo 与配图资源
├── manuscript-en/                       # 英文版完整 XeLaTeX 源码（article 类，无需 ctex/xeCJK）
│   ├── main.tex                         # 主入口（导言区、元数据与章次编排）
│   ├── references.bib                   # BibLaTeX 参考文献库（102 条）
│   ├── chapters/                        # frontmatter、第 1–13 章与附录 A–C（17 个 .tex）
│   └── graphics/                        # 英文版 S1 封面 PDF 与第 1 章矢量图源码/PDF
├── docs/                                # GitHub Pages 站点根目录（自包含 HTML）
│   ├── index.html                       # 中文交互关系总图与分布实验室
│   ├── relation.html                    # 中文关系推导详情与单分布网络页
│   ├── en/                              # 英文版交互图谱（全量翻译）
│   │   ├── index.html
│   │   └── relation.html
│   └── .nojekyll
├── assets/                              # README 展示用封面、总图与网站截图
├── GLOSSARY.md                          # 118 条中英术语对照表
├── LICENSE                              # 双重许可说明（CC BY-NC-SA 4.0 / MIT）
├── NOTICE.md                            # 第三方来源与署名声明
├── README.md                            # 中文 README
└── README.en.md                         # 英文 README
```

---

## 本地编译与质量说明

### 环境要求

- TeX Live 或 TinyTeX（含 `xelatex`、`biber`、`ctex`、`xeCJK`、`biblatex`、`tikz`、`tikz-cd`、`tabularx`、`adjustbox`、`needspace`）
- 简体中文字体：`Fandol`（`FandolSong`、`FandolKai`、`FandolFang`，可从 [CTAN fandol](https://ctan.org/pkg/fandol) 获取）与 `CMUSerif`（Computer Modern Unicode）

### 编译命令

```bash
cd manuscript
mkdir -p generated/chapters
: > generated/only.tex

LC_ALL=C xelatex -interaction=nonstopmode -output-directory=generated main.tex
biber --output-directory=generated generated/main
LC_ALL=C xelatex -interaction=nonstopmode -output-directory=generated main.tex
LC_ALL=C xelatex -interaction=nonstopmode -output-directory=generated main.tex
```

产物输出至 `manuscript/generated/main.pdf`。全书含大量纯矢量 TikZ 图谱，完整三遍编译在常规笔记本 CPU 上约需 20–30 分钟。局部修改某一章时，可在 `generated/only.tex` 中写入例如 `\includeonly{chapters/ch08_normal_sampling}` 进行单章快速编译（注意 `main.tex` 中部分源码文件名保留了早期编号，实际章次以 `main.tex` 的 `\include` 顺序为准）。

### 构建核验记录（中文第六版，v2.0.0）

- 成品文件与页数：`UDR_Textbook_v6_CN_Final_S1.pdf`，`632` 页（`5,665,366` 字节），结构校验 `17/17 PASS`，术语覆盖 `118/118` 条 `\newterm`
- 严格审计（`audit_latex.py --strict`）：`0` 错误、`0` 警告
- 编译日志（`main.log`）：`0` 告警、`0` `Overfull \hbox`、`0` `Overfull \vbox`、`0` 缺失字符
- 嵌入字体：简体 `FandolSong` / `FandolKai` / `FandolFang`、`CMUSerif` 与标准 TeX `CM` / `AMS` 数学字体（无日文字形混入）
- 网页导出：`123 / 123` 条有向关系边推导、`76 / 76` 个分布节点正文与 `76 / 76` 项附录 C 性质徽章证明全量同步，零原始 TeX 宏泄漏

### 英文版编译与核验记录（第六版，v2.0.0）

英文版源码位于 `manuscript-en/`，基于标准 `article` 类，仅需 `xelatex`、`biber` 与 `CMUSerif`（无需 `ctex` 或 `xeCJK`），将上述命令中的工作目录切换为 `manuscript-en` 后按相同三遍 `xelatex` / `biber` 流程即可生成 `manuscript-en/generated/main.pdf`。

- 成品文件与页数：`UDR_Textbook_v6_EN_Final_S1.pdf`，`663` 页（`4,926,848` 字节），结构校验 `17/17 PASS`，术语覆盖 `118/118` 条 `\newterm`
- 严格审计（`audit_latex.py --strict`）：`0` 错误、`0` 警告
- 编译日志（`main.log`）：`0` 错误、`0` 警告、`0` 缺失字符、`0` `Overfull \hbox`、`0` `Overfull \vbox`
- 嵌入字体与导航：纯 `CMUSerif` 与标准数学字体（`0` 个 Fandol 字体），完整 GoTo 跳转链接与目录书签

---

## 勘误与贡献

欢迎数学与统计学同好通过 **Issue** 反馈笔误、公式瑕疵、参数记号歧义或前端显示问题，也欢迎直接修改 `manuscript/chapters/` 或 `manuscript-en/chapters/` 下的 `.tex` 源码提交 **Pull Request**。提交 Issue 时如能注明 PDF 页码（或印刷页码）、章节编号及截图，将非常便于复核与修订。

---

## 署名、公开致谢与许可

- **人类**：蓬蒿人 && 方木
- **AI**：Gemini 4 Neon && GPT-6.2 Astra → GPT-6.3 Astra
- **公开致谢与知识体系来源**：诚挚感谢威廉与玛丽学院 Prof. Lawrence M. Leemis、Jacquelyn T. McQueston 及其研究团队与计算运筹学（COR）项目同仁创建并长期维护一元概率分布关系图（UDR）体系、论文与公开勘误说明页。体系源自 Lawrence M. Leemis & Jacquelyn T. McQueston, *"Univariate Distribution Relationships"*, *The American Statistician*, 2008, 62(1), 45–53（DOI: `10.1198/000313008X270448`），在线图谱与公开勘误页：<https://www.math.wm.edu/~leemis/chart/UDR/UDR.html> 与 <https://www.math.wm.edu/~leemis/chart/UDR/about.html>。本仓库不分发原站 HTML 镜像或原始 PDF 文件，原图与论文权益归原作者及出版方所有。如原作者或出版方有任何意见，请随时通过 Issue 联系，我们将及时修改或下架。
- **排版模板**：采用 [MathTranslations](https://mathtranslations.org/guide/) 开源模板（MIT License，`.cls` 与 `logo.pdf` 保持上游原样）。
- **双重许可**：详见 [LICENSE](LICENSE) 与 [NOTICE.md](NOTICE.md)。
  - 中英文教材正文、独立推导、重绘矢量图与 `GLOSSARY.md`：**CC BY-NC-SA 4.0**（非商业学术学习与交流）。
  - 配套交互前端（`docs/`）与模板文件：**MIT License**。
