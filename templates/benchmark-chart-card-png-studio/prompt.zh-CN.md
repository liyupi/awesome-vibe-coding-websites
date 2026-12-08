> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Benchmark Chart Card PNG Studio

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个纯客户端、离线运行的 2x PNG 与矢量 SVG 编辑级基准图表卡片工作室（[BRAND]，默认主标题 '[SAMPLE_TITLE]'，副标题 '[SAMPLE_SUBTITLE]'）。在实时 SVG 预览、`.svg` 下载和 2x HTML5 Canvas `.png` 导出之间，以完全一致的方式渲染排名水平条形图、分组双指标对比图和帕累托前沿散点图。

- 受众：技术写作者、AI/系统研究人员、DevRel 团队，以及在演示文稿、博客文章和社交帖子中发布基准图形的创始人。
- 目标：完全离线地在 25 秒内制作出无可挑剔的印刷杂志级 2x 视网膜基准图表。
- 基调：传统数据新闻风格与瑞士平面设计精度相结合——鲑鱼色新闻纸与无涂布象牙白主题、醒目的高亮条形层级、锐利如刀的坐标轴刻度，以及零图表垃圾。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/source-serif-4 (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/source-serif-4（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个确定性的纯 SVG 图表生成器（`src/lib/benchmarkChartSvg.ts`），支持排名水平条形图（Ranked Horizontal Bars）、分组双指标条形图（Grouped Dual-Metric Bars）和成本-质量帕累托前沿散点图（Cost-vs-Quality Pareto Frontier Scatter）（动态计算真实的凸/阶梯帕累托前沿线！），使实时预览、`.svg` 导出和 2x HTML5 Canvas `.png` 导出 100% 完全一致。
  - 包含 6 个真实感虚构的合成工程基准数据集（严格使用虚构的系统名称，如 `Orion-Fast`、`Helix-7B`、`Quasar-Edge`——绝不要使用真实的 AI 模型/公司名称！）以及 localStorage 保存的图表（Saved Charts）。

## 变量
- [BRAND] — 编辑式图表工作室名称（默认：“ChartPress”）。虚构的数据可视化视觉资产工作室品牌
- [BRAND_SLUG] — 小写文件名前缀（默认：“chartpress”）。用于导出的 .png 和 .svg 文件名
- [SAMPLE_TITLE] — 默认图表标题（默认：“Query Engine p99 Latency Benchmark”）。图表卡片上可编辑的主标题
- [SAMPLE_SUBTITLE] — 默认图表副标题（默认：“10M-row analytical join · Milliseconds (Lower is better)”）。可编辑的副标题，不含年份
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/benchmark-chart-card-png-studio（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值编写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/benchmark-chart-card-png-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
