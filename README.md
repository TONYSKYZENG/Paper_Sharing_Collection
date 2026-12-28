# Notable Papers Reading Group / 值得分享的系列论文研读

A curated repository of Beamer slide decks for **a series of notable AI & Systems papers worth sharing**.  
本仓库用于整理并分享**一系列值得精读与讨论的前沿论文**（持续更新中）。

---

## Current Paper / 本期论文

- **Title / 标题**: *Multi-large language model systems exhibit robust semantic collapse*
- **Authors / 作者**: Weiyi Kong, Shiyang Lai, Jinghua Piao, James Evans
- **Venue / 出处**: *Nature Machine Intelligence* (2026), `doi:10.1038/s42256-026-01345-2`
- **Slides / 幻灯片**: [`main.pdf`](main.pdf) (19 pages, 16:9 Beamer)
- **Reference PDF / 原文**: [`ai_refs/NMI2026_semantic_collapse.pdf`](ai_refs/NMI2026_semantic_collapse.pdf)

### Deck Outline / 幻灯片目录
1. **Cover & Outline** — Paper metadata & presentation roadmap / 论文信息与目录
2. **Background** — Semantic chain reaction vs. semantic collapse (with the *Starship* example), Ada Lovelace (1843) & Alan Turing (1950), and closed-loop multi-LLM setup / 背景引入、图灵之问与闭环多智能体设定
3. **Prior Work & Gaps (SOTA)** — Multi-agent ideation, training-time model collapse, single-shot homogenization, and the 3 Research Questions / 已有工作梳理与本文三大研究问题
4. **Methodology** — 10-model closed-loop simulation, surface vs. semantic metrics, 13 interventions, and mechanistic probes / 实验设定、指标定义、13 类干预与机制探针
5. **Results** — Answering RQ1–RQ3 with original NMI figures (`Fig. 1`–`Fig. 4`) and benchmark tables / 结合论文原图与指标表逐一回答三个研究问题
6. **Discussion** — Authors' conclusions, why this paper matters (benchmarks vs. AI governance in late 2026), and takeaways for **AI + DB semantic operators** / 作者结论、2026 年底 AI 治理视角与对 AI+DB 语义算子的启示

---

## Repository Structure / 工程结构

```text
.
├── main.tex                  # Main Beamer entry (16:9, pdflatex / latexmk)
├── main.pdf                  # Compiled presentation PDF
├── sections/
│   ├── 01_cover.tex          # Cover slide
│   ├── 02_background.tex     # Background & intuition slides
│   ├── 03_sota.tex           # Prior work & Research Questions
│   ├── 04_methodology.tex    # Simulation, metrics, interventions & probes
│   ├── 05_results.tex        # Results for RQ1–RQ3 (figures + tables)
│   └── 06_discussion.tex     # Conclusions, governance & AI+DB takeaways
├── images/                   # Extracted paper figures & visual assets
├── ai_refs/                  # Source paper PDFs
├── .vscode/settings.json     # VS Code LaTeX Workshop config
└── progress.md               # Formatting & style conventions
```

---

## How to Build / 编译方式

Requires a standard TeX Live distribution (`pdflatex` + `latexmk`).  
需安装 TeX Live（支持 `pdflatex` 与 `latexmk`）。

```bash
latexmk -pdf -synctex=1 -interaction=nonstopmode -file-line-error main.tex
```

Or open the folder in **VS Code** with the **LaTeX Workshop** extension and run the default build recipe (`latexmk (pdflatex -f)`).  
或在 **VS Code** 中安装 **LaTeX Workshop** 插件，直接点击默认构建即可。
