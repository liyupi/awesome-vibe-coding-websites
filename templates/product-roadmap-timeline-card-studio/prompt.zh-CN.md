> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 产品路线图时间线卡片工作室

请严格按照以下规范构建本网站。请将所有 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一款纯客户端离线的 2x PNG 与矢量 SVG 产品路线图时间线卡片工作室（[BRAND]，默认主标题「[SAMPLE_TITLE]」，副标题「[SAMPLE_SUBTITLE]」）。支持在 5 套出版级主题与 3 种画幅比例下绘制清爽的多泳道里程碑图形，并提供完全一致的实时 SVG 预览、`.svg` 导出及 2x HTML5 Canvas `.png` 导出。

- 受众：正在准备季度董事会演示文稿、客户路线图及更新日志头图的创始人、产品负责人、研发经理与 DevRel 团队。
- 目标：彻底告别丑陋的电子表格甘特图截图，30 秒内完全离线生成出版级 2x 视网膜分辨率的产品路线图视觉图。
- 调性：瑞士平面设计工作室案台气质——中性日光校样石底、利落的建筑感泳道分隔线、克制均衡的状态徽章以及即时的导出反馈。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，确保 dist/index.html 使用相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans (500, 600, 700)、@fontsource/inter (400, 500, 600) 以及 @fontsource/jetbrains-mono (400, 500, 600)。
  - 构建确定性 SVG 生成器（`src/lib/roadmapSvg.ts`），精确计算泳道行几何布局、阶段列分割线（`当前 / 下一步 / 远期`、`阶段 I–IV` 或不含年份的 `Q1–Q4`）、带进度填充的胶囊里程碑条、菱形发布节点标记以及可选透明背景，确保实时预览、`.svg` 下载与 2x HTML5 Canvas `.png` 导出 100% 精准一致。
  - 内置 6 套精选起步预设与基于 localStorage 的「已保存路线图」书架。

## 变量
- [BRAND] — 路线图视觉工作室名称（默认：「里程碑图板」）。虚构的视觉资产设计工作室品牌
- [BRAND_SLUG] — 小写文件名前缀（默认：「lichengbei」）。用于导出的 .png 与 .svg 文件名
- [SAMPLE_TITLE] — 默认路线图卡片标题（默认：「产品交付路线图」）。图形上可编辑的主标题
- [SAMPLE_SUBTITLE] — 默认路线图副标题（默认：「当前 · 下一步 · 远期 — 核心平台与 SDK 里程碑」）。不含公历年份的可编辑演示副标题
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/product-roadmap-timeline-card-studio（默认：保留；删除此行即可移除）

「页面与区块」中的文案均按上述默认值编写。如果你的变量值不同，请按相同的篇幅、调性与结构重写所有标题、段落、标签与画面文案。布局、色彩、字体与动效须严格保持一致。
请将所有文案、图片路径和链接集中存放在同一个内容文件中（例如 `src/content.ts`），按区块键值组织，以便后续无需修改组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/product-roadmap-timeline-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
