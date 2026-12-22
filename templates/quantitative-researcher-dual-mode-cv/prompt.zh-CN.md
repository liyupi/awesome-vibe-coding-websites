> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 量化研究员双模式简历

严格按照以下说明构建该网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [CANDIDATE_NAME]（「[ROLE_TITLE]」、「[LOCATION_LINE]」、「[EMAIL_HANDLE]」、「[HEADLINE_METRIC]」）打造一份锐利克制的瑞士机构风双模式简历。可在「交互式研究档案模式」（可展开策略档案、脱敏夏普比率/换手率 SVG 图表、论文 BibTeX 一键复制、专业领域筛选）与「严格单栏 ATS / 打印 PDF 模式」之间无缝切换，并提供一键复制纯文本 ATS 简历功能。

- 目标受众：量化研究员、算法交易员、机器学习博士科学家，以及审阅技术档案的买方量化招聘官。
- 核心目标：传递无可置疑的数学严谨性与机构沉稳气质，同时确保 100% 通过 ATS 解析，并在打印为 1 页或 2 页 PDF 时版面无懈可击。
- 语气风格：苏黎世机构级排版美学——明晰的衬线/无衬线层级、档案纸质感克制表达、零花哨技能条噱头，凸显数学清晰度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/source-serif-4 (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/source-serif-4（500、600、700）、@fontsource/inter（400、500、600、700）与 @fontsource/jetbrains-mono（400、500、600）。
  - 编写真正的 `@media print` CSS 规则，隐藏所有交互式工具栏与抽屉，在调用 `window.print()` 时无缝输出利落的单栏 A4/Letter 学术机构简历；同时实现真正的一键「复制纯文本 ATS 简历」生成器以及每篇论文的一键 BibTeX 引用复制。
  - 严禁在任职经历、学位或论文中出现任何日历年份——请使用简洁的任期与卷期标识（如 `现任 · 4 年`、`前任 · 3 年`、`博士 · 5 年`、`专著第 IV 卷`）。

## 变量
- [CANDIDATE_NAME] — 研究员全名（默认：「林启明博士」）。虚构的量化研究员姓名
- [ROLE_TITLE] — 目标机构头衔（默认：「资深量化研究员 · 市场微观结构」）。候选人姓名下方的副标题
- [LOCATION_LINE] — 所在城市与工作许可（默认：「上海 & 苏黎世 · 支持跨境执业」）。页眉元数据行
- [EMAIL_HANDLE] — 直接联系邮箱（默认：「qiming.lin@stochastic-cv.org」）。页眉联系链接
- [HEADLINE_METRIC] — 脱敏核心业绩摘要（默认：「2.8 实盘净夏普 · 14µs C++20 链路 · 7 篇论文」）。高管亮点摘要行
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/quantitative-researcher-dual-mode-cv（默认：开启；删除本行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与视觉内容。布局、配色、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/quantitative-researcher-dual-mode-cv?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
