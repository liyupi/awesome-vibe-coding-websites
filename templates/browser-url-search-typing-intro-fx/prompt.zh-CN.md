> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 浏览器搜索栏打字片头动效

请严格按照下方规范构建本站点。将 [VARIABLES] 替换为你自己的内容，其余视觉、布局、动效与工程细节保持一致。

## 简介
一套纯粹舞台呈现的 60fps 磨砂日光浏览器搜索栏打字片头动效工作室：极简光学玻璃搜索胶囊优雅缩放至舞台中央，逐字敲入可编辑的搜索词并伴随逼真 Web Audio 机械键盘敲击音效，纯净几何指针顺滑滑向并点击「Search」按钮触发触感涟漪，随后搜索栏轻盈上浮定格为网址栏并展开清爽的产品首屏结果横幅——支持透明/纯色背景切换、本地无水印 60fps WebM 与 2x PNG 导出，以及参数同步的 Web / HyperFrames / Remotion 代码片段。

- 目标受众：需要高质感产品发布片头与社交演示开场的 SaaS 创始人、独立产品开发者、增长营销人员与设计工程师。
- 核心目标：以占据 85%+ 视口面积的高清 DPR 60fps 浏览器搜索打字片头为核心舞台，支持实时文案与主题色自定义、帧级精准拖动、真透明 WebM/PNG 本地导出，且零外部请求。
- 语气与气质：通透克制的磨砂日光宁静工作空间极简美学——澄澈光学玻璃表面、沉稳钴蓝强调色、精致排版层级与微机械触感打磨。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化与架构要求：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保相对路径解析正常且不输出 Source Map。
  - 在 `src/main.tsx` 本地引入 `@fontsource/plus-jakarta-sans`（字重 500、600、700）、`@fontsource/inter`（字重 400、500、600）与 `@fontsource/jetbrains-mono`（字重 500、600），并在首次 Canvas 绘制前等待 `document.fonts.ready`。
  - 将默认品牌名、搜索词、域名、首屏主副标题、强调色预设、画幅比例与背景模式集中维护在单一 `src/content.ts` 文件中。
  - 在 `src/engine/renderSearchIntroFx.ts` 中实现纯确定性 HTML5 Canvas 2D 渲染器，暴露 `renderAt(ctx, width, height, tSeconds, config)`，使 60fps 实时播放、时间轴拖动、2x PNG 快照与 60fps WebM `MediaRecorder` 导出共用完全一致的逐帧画面。
  - 在 `src/engine/sound.ts` 中通过 Web Audio API 合成柔和低轴机械按键敲击音、干脆的指针点击触感音与清透双音日光展开和弦，严格仅在用户交互后解锁。
  - 在 `src/engine/codeExport.ts` 中实现参数实时同步的 Web (Canvas/JS)、HyperFrames 与 Remotion (TSX) 代码片段生成器。

## 变量
- [BRAND] — 产品或工作室名称（默认：「澄境工作台」）。显示在展开的首屏结果卡片内程序化几何徽标旁的虚构产品名称。
- [SEARCH_QUERY] — 逐字键入的搜索词（默认：「静谧模块化效率工作空间」）。在磨砂玻璃搜索胶囊内逐字键入的查询文本。
- [DOMAIN] — 目标网址域名（默认：「claritydesk.app」）。在自动补全建议条与点击搜索后停靠的网址栏中展示的简洁域名。
- [HERO_HEADLINE] — 展开首屏主标题（默认：「秩序归位，专注自来。」）。在展开后的首屏结果横幅中呈现的精炼大标题。
- [HERO_SUBLINE] — 展开首屏副标题（默认：「模块化笔记、专注计时与实时协作画布——为宁静高效而生。」）。位于主标题下方的单句核心价值说明。
- [ACCENT_COLOR] — 主强调色 HEX（默认：`#2563EB`）。用于「Search」操作按钮、输入闪烁光标、点击涟漪与匹配徽章的主题色。
- [CREDIT] — 在展开抽屉底部保留小号「Template by VibeFather」链接，指向 https://vibefather.ai/t/browser-url-search-typing-intro-fx（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值编写。当你的变量值不同时，请按相同长度、语气和结构重写全部标题、段落、标签与说明文案，同时保持布局、色彩、排版与动效规范不变。
将全部文案、资源路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/browser-url-search-typing-intro-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
