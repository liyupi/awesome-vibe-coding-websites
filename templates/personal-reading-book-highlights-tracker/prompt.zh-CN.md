> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 个人阅读与书摘高亮追踪器

请严格按照下方规范构建本网站。只需将 [VARIABLES] 替换为你自己的内容值，其余布局、色彩、字体与交互细节保持不变。

## 简介
构建 [BRAND]——一款真正无手机边框的响应式移动优先阅读伴侣与书摘高亮追踪 PWA，采用温润典藏文学装帧美学，集代码绘制封面的互动书架、实时阅读速度与完读耗时估算、可检索书摘高亮卡、间隔复习记忆牌组、离线 Canvas 金句海报 PNG 生成器以及 `localStorage` Markdown 导出于一体。

- 目标受众：面向深度阅读者、写作者、研究者与学生，为其提供一座离线优先的安静书房，用于记录阅读进度、整理书摘金句、每日重温灵感并一键导出分享海报或 Markdown 笔记。
- 核心目标：交付一款触感温润、沉静克制且首屏即充盈真实感数据的阅读应用——在 390px 手机端以原生感底部标签栏与上拉抽屉自然操作，在桌面端无缝舒展为左侧导航轨配多栏编辑式工作台，全程绝不绘制虚假手机壳边框，核心变更完整持久化至 `localStorage`。
- 语气与氛围：温暖的典藏书店与精致文学出版质感——亚麻棉纸肌理、深森林墨绿精装封面、隽永衬线书摘排版、沉静专注且毫无负担的每日阅读仪式感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/newsreader (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出纯静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置与实现要点：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态产物在任意子路径下正常运行且不暴露源码映射。
  - 在 `src/main.tsx` 中引入 `@fontsource/newsreader`（400、500、600、700 及 400 italic 用于文学引文）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/ibm-plex-mono`（400、500、600）。
  - 将 [BRAND]、[READER_NAME]、[ANNUAL_GOAL_BOOKS]、[DEFAULT_PACE_WPM]、[TAGLINE]，以及 6 本 100% 原创虚构图书与 12 条原创书摘集中维护在 `src/content.ts` 中。
  - 将所有 `localStorage` 持久化读写、连续阅读记录更新、间隔复习卡片状态以及离线同步/导出辅助函数统一封装在命名清晰的 `src/lib/storageAdapter.ts` 文件中。
  - 在 `src/components/BookCoverSvg.tsx` 中程序化绘制编辑感 SVG 图书封面，结合几何装帧纹样、压凹书脊折痕与每本书专属配色——零外部图片。
  - 在 `src/lib/posterExport.ts` 中实现离线 2x 高分辨率 Canvas 金句海报渲染（`.png`）与清爽 Markdown 书摘库生成（`.md`），仅使用本地自托管字体与矢量路径，确保画布导出绝不产生跨域污染。
  - 将四大核心视图（书架、书摘库、间隔复习、海报工坊与导出）同步绑定至 Hash 路由（`#/shelf`、`#/highlights`、`#/review`、`#/studio`，打开 `index.html` 默认进入书架），并在 `src/index.css` 中完整配置 `prefers-reduced-motion` 降级样式。

## 变量
- [BRAND] — 应用名称（默认值：「页边集」）。显示于左侧导航轨、移动端顶栏与可选金句海报落款的原创文学应用短名。
- [READER_NAME] — 读者档案名（默认值：「林清禾」）。显示于阅读空间问候语及导出 Markdown 书摘抬头中的虚构读者姓名。
- [ANNUAL_GOAL_BOOKS] — 周期阅读目标（默认值：「24」）。当前阅读周期的目标完读册数（界面统一展示为「周期目标」，绝不附加公历年份）。
- [DEFAULT_PACE_WPM] — 默认阅读速度 WPM（默认值：「240」）。实时阅读速度与剩余阅读时长估算器的初始每分钟阅读字数。
- [TAGLINE] — 应用副标语（默认值：「留住每一段值得重读的文字。」）。展示于桌面端左侧导航轨品牌标识下方的精炼文学副标语。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/personal-reading-book-highlights-tracker（默认保留；删除此行即可移除）

以下「页面与区块」中的文案均按默认值编写。若你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与配图说明；布局、配色、字体与动效规范保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/personal-reading-book-highlights-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
