# 项目进度与上下文记录（Agent 协作文档）

> 本文档面向后续接手的 Agent，记录当前已完成的内容、源码组织规范、编译检查结果以及待扩展部分。


## 0. 源码规范与注意事项（给后续 Agent）

- **全局样式**：定义在 `main.tex`（`16:9`，`10pt`）。主要卡片环境为 `cardbox`、`plainnote`、`warnbox`（基于 `tcolorbox`），已配置 `left=8pt, right=8pt, top=5pt, bottom=5pt, boxsep=1pt`，请勿大幅压缩内边距以免文字贴边。
- **TikZ 排版约定**：尽量使用 `text width=...` + `inner xsep` / `inner ysep` + 相对定位（`below=... of ...`），避免硬编码过小的 `minimum height` 导致文字与边框粘连。
- **图片路径注意**：`images/` 目录下实际文件名为 `images/logo.jpeg`（2048x2048），而非 `loge.jpeg`。
- **Related Work 独立性**：现有工作相关幻灯片已独立拆分至 `sections/`，后续如需增删论文或调整分类可直接编辑该文件。
- **受众友好与行文规范**：所有幻灯片正文保持**全英文**，遇到新概念（如 Green's shell、DVR nuclei、HVC/RA 鸟鸣通路、BP-free / NoProp 等）需继续用系统/数据库或直觉类比解释清楚。**全篇禁止使用无意义的破折号（`—` / `---`），尽量使用自然的人类句法**（如逗号、冒号、分句或从句，仅数值区间如 `10--30\%` 保留连字符）。**统一拼写为不带连字符的 `pretraining` / `Pretraining` / `pretrain`**（与论文标题及正文保持一致）。
- **禁止堆砌 Buzzwords 与空洞套话**：严禁在幻灯片中堆砌高深但空洞的学术黑话或假大空的总结要点。讲概念与背景时，只摆**一手原话/核心事实 + 具体可感的例子**，用最直白的日常英文表达，不写多余的抽象概括。
