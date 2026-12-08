> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 代码差异对比卡片工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个纯客户端、离线的 2x PNG 与矢量 SVG 语法高亮前后代码差异卡片工作室（[BRAND]，示例文件 '[SAMPLE_FILE]'，说明文字 '[SAMPLE_CAPTION]'）。使用真实的确定性 LCS diff + 语法分词器，驱动完全一致的实时 SVG 打样、`.svg` 下载，以及跨 5 种编辑器主题和 3 种宽高比的 2x HTML5 Canvas `.png` 导出。

- 受众：软件工程师、开发者关系倡导者、开源维护者，以及在文章、变更日志和会议演讲中分享重构的技术写作者。
- 目标：将原始的 Before/After 代码片段转化为清晰锐利、易读的 2x 视网膜差异卡片，在 15 秒内完全离线完成。
- 基调：瑞士排版风格遇上精密 IDE 打样工作台——平静的日光石色画布、锐利清晰等宽字体差异语法、微妙的翡翠/珊瑚色高亮条带，以及轻松顺畅的导出。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个确定性的零依赖 LCS 行差异引擎和轻量级关键字/字符串/注释/数字语法分词器（`src/lib/diffRenderer.ts`），为 Split 和 Unified 两种视图生成干净的 SVG `<tspan>` token 片段，使实时校对、`.svg` 导出和 2x HTML5 Canvas `.png` 下载 100% 忠实一致。
  - 包含 6 个真实的工程重构预设和一个 localStorage 保存的 Diff 卡片架。

## 变量
- [BRAND] — 代码差异卡片工作室名称（默认："DiffPlate"）。虚构的开发者视觉素材工作室品牌
- [BRAND_SLUG] — 小写文件名前缀（默认："diffplate"）。用于导出的 .png 和 .svg 文件名
- [SAMPLE_FILE] — 默认代码窗口文件名（默认："src/api/queryOrders.ts"）。显示在窗口头部边框（chrome）中
- [SAMPLE_CAPTION] — 默认重构注释徽章（默认："Replace N+1 loop with single indexed JOIN (-82% query time)"）。清晰地显示在卡片头部/底部
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/code-diff-comparison-card-studio（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/code-diff-comparison-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
