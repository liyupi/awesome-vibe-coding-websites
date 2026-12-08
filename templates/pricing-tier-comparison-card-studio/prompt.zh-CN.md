> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 定价层级对比卡片工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个纯客户端离线 2x PNG 与矢量 SVG SaaS 定价层级对比卡片工作室（[BRAND]，默认标题 '[SAMPLE_HEADING]'，副标题 '[SAMPLE_SUBTITLE]'）。跨 5 种编辑主题和 3 种宽高比渲染清晰的 2–4 列定价表，并提供完全一致的实时 SVG 预览、`.svg` 导出和 2x HTML5 Canvas `.png` 导出。

- 受众：SaaS 创始人、产品营销人员、独立开发者，以及为演示文稿、README 和公告制作简洁定价视觉的开发者工具团队。
- 目标：在离线状态下 30 秒内，以 2x 视网膜分辨率生成连贯、可直接用于演示的定价对比视觉。
- 基调：瑞士平面设计打样工作室——触感十足的日光石质工作台、清晰的 1px 细线、表格化货币数字，以及即时的触感导出反馈。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个确定性的 SVG 生成器（`src/lib/pricingCardSvg.ts`），为 2、3 或 4 个定价层级计算精确的列宽，渲染货币符号、月付/年付划线价、推荐缎带徽章、功能勾选标记，以及可选的影棚/透明背景，使实时预览、`.svg` 下载和 2x HTML5 Canvas `.png` 导出逐像素一致。
  - 包含 6 个丰富的入门 SaaS 预设和一个 localStorage 保存的定价卡片货架。

## 变量
- [BRAND] — 定价视觉工作室名称（默认："TierCraft"）。虚构的视觉资产生成器品牌
- [BRAND_SLUG] — 小写文件名前缀（默认："tiercraft"）。用于导出的 .png 和 .svg 文件名
- [SAMPLE_HEADING] — 默认定价卡片标题（默认："Simple, transparent team pricing"）。定价层级上方可编辑的标题
- [SAMPLE_SUBTITLE] — 默认定价卡片副标题（默认："No seat traps. Switch cadence or cancel anytime."）。可编辑的简洁副标题
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/pricing-tier-comparison-card-studio（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/pricing-tier-comparison-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
