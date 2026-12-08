> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 产品路线图时间线卡片工作室（Product Roadmap Timeline Card Studio）

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个纯客户端、离线运行的 2x PNG 与矢量 SVG 产品路线图时间线卡片工作室（[BRAND]，默认标题 '[SAMPLE_TITLE]'，副标题 '[SAMPLE_SUBTITLE]'）。跨 5 种编辑主题和 3 种宽高比，打造干净的多泳道里程碑图形，并提供完全一致的实时 SVG 预览、`.svg` 导出，以及 2x HTML5 Canvas `.png` 导出。

- 受众：创始人、产品负责人、工程经理，以及正在制作季度董事会演示文稿、客户路线图和更新日志页头的 DevRel 团队。
- 目标：用干净、出版物级的 2x 视网膜路线图视觉素材，取代难看的电子表格甘特图截图，且完全离线在 30 秒内生成。
- 基调：瑞士平面设计工作室桌面——中性日光校样石、清晰的建筑式泳道分隔线、均衡的状态徽章，以及即时的导出反馈。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个确定性的 SVG 生成器（`src/lib/roadmapSvg.ts`），精确计算泳道行几何、阶段列分隔线（`Now / Next / Later` 或 `Phase I–IV` 或 `Q1–Q4`，不含日历年）、带进度填充的胶囊里程碑条、菱形发布标记，以及可选透明背景，使实时预览、`.svg` 下载和 2x HTML5 Canvas `.png` 导出 100% 完全一致。
  - 包含 6 个精选的入门预设和一个 localStorage 保存的路线图书架。

## 变量
- [BRAND] — 路线图视觉工作室名称（默认："MilestonePlate"）。虚构的视觉资产设计工作室品牌
- [BRAND_SLUG] — 小写文件名前缀（默认："milestoneplate"）。用于导出的 .png 和 .svg 文件名
- [SAMPLE_TITLE] — 默认路线图卡片标题（默认："Product Delivery Roadmap"）。图形上可编辑的主标题
- [SAMPLE_SUBTITLE] — 默认路线图副标题（默认："Now · Next · Later — Core Platform & SDK Milestones"）。可编辑的副标题，不含日历年份
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/product-roadmap-timeline-card-studio（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/product-roadmap-timeline-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
