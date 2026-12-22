> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 基准图表卡片 PNG 工作室

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容；其余一切保持不变。

## 简介
一款纯客户端离线 2x PNG 与矢量 SVG 编辑风基准图表卡片工作室（[BRAND]，默认主标题「[SAMPLE_TITLE]」，副标题「[SAMPLE_SUBTITLE]」）。支持排行水平柱状图、分组双指标对比图与帕累托前沿散点图，并在实时 SVG 预览、`.svg` 下载与 2x HTML5 Canvas `.png` 导出之间实现像素级一致渲染。

- 受众：在演示文稿、技术博客与社交长帖中发布基准测试图表的技术作者、AI/系统研究员、DevRel 团队与创始人。
- 目标：完全离线状态下，25 秒内打造出具有鲜明辨识度的纸媒杂志级 2x 视网膜基准图表。
- 基调：典藏数据新闻美学碰撞瑞士平面精密感——鲑鱼新闻纸与无涂布象牙纸主题、醒目的高亮胜出条层级、刀锋般利落的坐标轴刻度，以及零图表垃圾。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/source-serif-4 (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/source-serif-4`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 构建确定性纯 SVG 图表生成器（`src/lib/benchmarkChartSvg.ts`），支持排行水平柱状图、分组双指标柱状图与成本-质量帕累托前沿散点图（动态计算真实的凸包/阶梯状帕累托前沿折线！），确保实时校样、`.svg` 导出与 2x HTML5 Canvas `.png` 导出 100% 精准一致。
  - 内置 6 组逼真的虚构合成工程基准数据集（严格使用虚构系统名如 `Orion-Fast`、`Helix-7B`、`Quasar-Edge`——绝不使用真实 AI 模型或公司名称！）与基于 localStorage 的「已保存图表」。

## 变量
- [BRAND] — 编辑风图表工作室名称（默认值：「图压印社」）。虚构的数据可视化视觉资产工作室品牌
- [BRAND_SLUG] — 小写文件名前缀（默认值：「chartpress」）。用于导出的 .png 与 .svg 文件名
- [SAMPLE_TITLE] — 默认图表主标题（默认值：「查询引擎 p99 延迟基准测试」）。图表卡片上可编辑的主标题
- [SAMPLE_SUBTITLE] — 默认图表副标题（默认值：「千万行分析型关联查询 · 毫秒（越低越好）」）。不含具体年份的可编辑副标题
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/benchmark-chart-card-png-studio 的小号「Template by VibeFather」链接（默认：保留；删除此行即可移除）

「页面与区块」下的文案均按默认值编写。如果你的变量值不同，请按相同长度、基调与结构重写每一条标题、段落、标签与画面说明。布局、色彩、字体与动效保持原样。
请将所有文案、图片路径与链接集中存放在一个内容文件中（例如 `src/content.ts`），按区块键值索引，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/benchmark-chart-card-png-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
