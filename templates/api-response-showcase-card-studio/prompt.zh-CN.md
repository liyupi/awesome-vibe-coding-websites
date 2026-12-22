> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# API 响应展示卡片工作室

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容；其余一切保持不变。

## 简介
一款纯客户端离线 2x PNG 与矢量 SVG HTTP 请求及 JSON 响应展示卡片工作室（[BRAND]，示例接口「[SAMPLE_ENDPOINT]」，遥测状态「[SAMPLE_LATENCY]」）。采用确定性 JSON 词法高亮器与 SVG 渲染器，在 5 款主题与 3 种宽高比下生成像素级一致的实时校样、`.svg` 导出与 2x HTML5 Canvas `.png` 下载。

- 受众：在落地页、更新日志与社交动态中展示接口能力的 API 优先 SaaS 创始人、开发者布道师、SDK 作者与后端团队。
- 目标：完全离线状态下，20 秒内产出超高可读性、出版级的 2x 视网膜 HTTP/JSON API 展示卡片。
- 基调：瑞士排版美学融合精密开发者校样台——中性日光校样桌面、利落的语义化 JSON 语法高亮色彩、清晰的 HTTP 方法/状态徽章，以及零视觉冗余。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/plus-jakarta-sans`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 构建确定性 JSON 语法词法分析器与卡片 SVG 渲染器（`src/lib/apiCardSvg.ts`），支持键名、字符串、数字、布尔值、null、行号、HTTP 方法胶囊、状态码胶囊、可选分栏 cURL 请求 + 响应面板以及背景预设，确保实时预览、`.svg` 导出与 2x HTML5 Canvas `.png` 导出 100% 精准一致。
  - 内置实时 JSON 语法校验 + 一键「格式化 JSON」按钮、6 套丰富的初始 API 预设，以及基于 localStorage 的「已保存 API 卡片」。

## 变量
- [BRAND] — API 视觉卡片工作室名称（默认值：「报文印台」）。虚构的开发者视觉资产工作室品牌
- [BRAND_SLUG] — 小写文件名前缀（默认值：「payloadplate」）。用于导出的 .png 与 .svg 文件名
- [SAMPLE_ENDPOINT] — 默认 HTTP 接口地址栏（默认值：「POST https://api.solaris.dev/v1/tokens/mint」）。首帧展示的虚构 API 接口
- [SAMPLE_LATENCY] — 默认遥测状态徽章（默认值：「42 ms · 200 OK」）。清晰显示在响应顶栏
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/api-response-showcase-card-studio 的小号「Template by VibeFather」链接（默认：保留；删除此行即可移除）

「页面与区块」下的文案均按默认值编写。如果你的变量值不同，请按相同长度、基调与结构重写每一条标题、段落、标签与画面说明。布局、色彩、字体与动效保持原样。
请将所有文案、图片路径与链接集中存放在一个内容文件中（例如 `src/content.ts`），按区块键值索引，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/api-response-showcase-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
