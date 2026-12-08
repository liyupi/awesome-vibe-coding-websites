> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 对比信息图表工作室（Comparison Infographic Chart Studio）

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
面向 [BRAND] 的出版级对比信息图与社交图表卡片工作室，一个面向创作者和创始人的虚构可视化数据卡片工作台。在 1440x900 下于首屏立即打开，进入锐利的左右分屏工作室：(1) 粘性 56px 顶部操作栏，含几何条形图徽标 + [BRAND] 字标、4 个布局切换胶囊按钮（Benchmark Bars / Before-After Split / Feature Matrix / Metric Grid）、宽高比切换（16:9 X & Slide / 4:5 LinkedIn / 1:1 Square）、'Export 2x PNG' 按钮（通过纯非污染离屏 HTML5 Canvas 2D 真实地以 2x 分辨率渲染实时信息图卡片）、'Export SVG' 按钮（下载干净的独立矢量 .svg），以及持久化在 localStorage 中的 'Saved Charts (N)' 抽屉按钮；(2) 左侧实时数据与样式编辑栏（桌面端 400px，390px 移动端为 Edit/Preview 标签页），提供 4 套编辑卡片调色板（Swiss Paper / Obsidian Dev / Ledger Parchment / Botanical Slate）、可编辑的 Kicker（[DEFAULT_KICKER]）、卡片标题（[DEFAULT_TITLE]）、副标题、来源脚注、Highlight Winner 开关、单位后缀（`ms`、`%`、`x`、`$`），以及实时的新增/编辑/重排/删除数据行，预填有真实的虚构基准数值（绝不为空）；(3) 右侧实时出版画板舞台，渲染精确比例的 16:9、4:5 或 1:1 信息图卡片，具备清晰的编辑排版、表格数字标注、变化量胶囊和出版级画框，并在每次按键时即时更新；(4) 滑入式已保存图表抽屉，预置 3 个不同的起始信息图（API Latency Benchmark、Before/After Conversion Lift、Plan Feature Matrix），持久化在 localStorage 中。

- 受众：独立开发者、SaaS 营销人员、技术博主、研究分析师，以及在社交媒体和路演幻灯片中发布锐利数据视觉的新闻通讯作者。
- 目标：交付一个快速、零冗余的信息图生成器，其输出看起来像是出自世界级数据新闻编辑台，并能完全离线地干净导出为清晰的 2x PNG 或矢量 SVG。
- 基调：锐利、分析性、出版就绪、高信噪比——Economist/Swiss 数据编辑台遇上即时创作者实用工具。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 实现 src/lib/renderInfographicSvg.ts，为全部 4 种布局和 3 种宽高比生成干净、自包含的 SVG 字符串，由 'Export SVG' 和 'Export 2x PNG' 共用（通过离屏 Canvas 以 2x DPI 绘制，使用打包字体，零污染）。
  - 在 src/content.ts 中集中管理初始基准数据集、4 套编辑调色板和布局配置；将已保存的信息图持久化到 localStorage。

## 变量
- [BRAND] — 信息图工作室名称（默认："Chartpress"）。虚构的信息图和基准图表工作室名称
- [DEFAULT_KICKER] — 默认图表引导语（默认："LATENCY BENCHMARK · P99 COLD START"）。简短的大写数据类别标签
- [DEFAULT_TITLE] — 默认信息图标题（默认："Edge Worker Runtime Cuts Cold Starts by 71%"）。有力的数据新闻标题
- [DEFAULT_SOURCE] — 默认脚注来源（默认："Source: Internal load test across 10,000 concurrent requests · Lower is faster"）。真实的数据方法论脚注，不含日历年份
- [STUDIO_EMAIL] — 支持联系邮箱（默认："hello@chartpress.example"）。虚构的工作室邮箱
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/comparison-infographic-chart-studio（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/comparison-infographic-chart-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
