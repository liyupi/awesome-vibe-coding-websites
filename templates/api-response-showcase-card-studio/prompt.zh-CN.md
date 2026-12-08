> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# API 响应展示卡片工作室（API Response Showcase Card Studio）

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个纯客户端离线 2x PNG 与矢量 SVG HTTP 请求与 JSON 响应展示卡片工作室（[BRAND]，示例端点 '[SAMPLE_ENDPOINT]'，遥测 '[SAMPLE_LATENCY]'）。使用确定性的 JSON 分词器与 SVG 渲染器，在 5 种主题和 3 种宽高比下生成像素级一致的实时打样、`.svg` 导出，以及 2x HTML5 Canvas `.png` 下载。

- 受众：API 优先的 SaaS 创始人、开发者布道师、SDK 作者，以及在落地页、变更日志和社交帖子中展示端点的后端团队。
- 目标：完全离线地在 20 秒内生成超清晰、出版级 2x 视网膜 HTTP/JSON API 展示卡片。
- 基调：瑞士排版风格遇上精准开发者打样工作台——中性日光打样台、锐利的语义化 JSON 分词配色、清晰的 HTTP 方法/状态徽章，零视觉冗余。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建确定性的 JSON 语法分词器和卡片 SVG 渲染器（`src/lib/apiCardSvg.ts`），处理键、字符串、数字、布尔值、null、行号、HTTP 方法胶囊标签、状态胶囊标签、可选的拆分 cURL 请求 + 响应窗格，以及背景预设，使实时预览、`.svg` 导出和 2x HTML5 Canvas `.png` 导出完全一致。
  - 包含真实的 JSON 语法验证 + Format JSON 按钮、6 个丰富的入门 API 预设，以及 localStorage 保存的 API 卡片。

## 变量
- [BRAND] — API 视觉卡片工作室名称（默认："PayloadPlate"）。虚构的开发者视觉资产工作室品牌
- [BRAND_SLUG] — 小写文件名前缀（默认："payloadplate"）。用于导出的 .png 和 .svg 文件名
- [SAMPLE_ENDPOINT] — 默认 HTTP 端点栏（默认："POST https://api.solaris.dev/v1/tokens/mint"）。显示在第 1 帧上的虚构 API 端点
- [SAMPLE_LATENCY] — 默认遥测状态徽章（默认："42 ms · 200 OK"）。清晰地显示在响应头栏上
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/api-response-showcase-card-studio（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/api-response-showcase-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
