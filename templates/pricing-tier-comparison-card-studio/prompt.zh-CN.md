> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 定价方案对比卡片工作室

请严格按照以下规范构建本网站。请将所有 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一款纯客户端离线的 2x PNG 与矢量 SVG SaaS 定价档位对比卡片工作室（[BRAND]，默认主标题「[SAMPLE_HEADING]」，副标题「[SAMPLE_SUBTITLE]」）。支持在 5 套出版级主题与 3 种画幅比例下渲染锐利的 2–4 列定价表，并提供完全一致的实时 SVG 预览、`.svg` 导出及 2x HTML5 Canvas `.png` 导出。

- 受众：需要为演示文稿、README 与产品发布公告制作清爽定价视觉图的 SaaS 创始人、产品营销人员、独立开发者及开发者工具团队。
- 目标：30 秒内完全离线生成统一精致、可直接用于汇报演示的 2x 视网膜级定价对比视觉卡片。
- 调性：瑞士平面设计校样工作室风格——温润有触感的日光石面案台、利落的 1px 细线、等宽对齐的价格数字以及即时的触感导出反馈。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，确保 dist/index.html 使用相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans (500, 600, 700)、@fontsource/inter (400, 500, 600) 以及 @fontsource/jetbrains-mono (400, 500, 600)。
  - 构建确定性 SVG 生成器（`src/lib/pricingCardSvg.ts`），精确计算 2 列、3 列或 4 列定价方案的列宽，渲染货币符号、月付/年付划线价、推荐方案彩带徽章、功能勾选列表以及可选工作室/透明背景，确保实时预览、`.svg` 下载与 2x HTML5 Canvas `.png` 导出逐像素一致。
  - 内置 6 套丰富的 SaaS 起步预设与基于 localStorage 的「已保存定价卡片」书架。

## 变量
- [BRAND] — 定价视觉工作室名称（默认：「阶梯定格」）。虚构的视觉资产生成器品牌
- [BRAND_SLUG] — 小写文件名前缀（默认：「jietidingge」）。用于导出的 .png 与 .svg 文件名
- [SAMPLE_HEADING] — 默认定价卡片标题（默认：「清晰透明的团队定价方案」）。定价列上方可编辑的主标题
- [SAMPLE_SUBTITLE] — 默认定价卡片副标题（默认：「无席位陷阱，随时切换计费周期或取消订阅。」）。简洁可编辑的演示副标题
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/pricing-tier-comparison-card-studio（默认：保留；删除此行即可移除）

「页面与区块」中的文案均按上述默认值编写。如果你的变量值不同，请按相同的篇幅、调性与结构重写所有标题、段落、标签与画面文案。布局、色彩、字体与动效须严格保持一致。
请将所有文案、图片路径和链接集中存放在同一个内容文件中（例如 `src/content.ts`），按区块键值组织，以便后续无需修改组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/pricing-tier-comparison-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
