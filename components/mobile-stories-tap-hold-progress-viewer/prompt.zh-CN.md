> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端故事点击按住进度查看器

请严格按照以下规范构建此页面。将所有 [VARIABLES] 替换为你自己的值，其余布局、配色、字体与动效规范保持不变。

## 简介
为 [BRAND] 构建一个独立、零装饰外框的「移动端故事点击按住进度查看器」交互 UI 组件，居中呈现在纯粹的深色摄影棚画布（`#090A0D`）之上。核心主体是一张面向 [CHANNEL_NAME] 的通透 9:16 竖屏故事卡片，顶部配备 4 段丝滑 60fps 分段进度条，支持左右边缘轻点切换章节、任意位置长按暂停进度并平滑淡出叠层 HUD 控件，内含 4 页纯代码绘制的渐变色调与几何 SVG 视觉画面（[STORY_ONE_TITLE]、[STORY_TWO_TITLE]、[STORY_THREE_TITLE] 及终章画面），底部配磨砂玻璃互动栏可触发物理浮升表情粒子迸发。同时配备固定在 `fixed bottom-4 right-4` 并标记 `data-vf-stage-chrome` 的精简浮动 Controls 与 Code 胶囊。

- 目标受众：需要构建竖屏故事流查看器、编辑感引导画册或零外部视频依赖富媒体卡片的交互设计师、创意前端工程师及移动端 Web 团队。
- 核心目标：在纯粹深色摄影棚舞台上，让博物馆级竖屏故事查看器在首屏即处于实时播放态，展现 60fps 分段进度条、直觉化点击切页与长按暂停物理手感、浮升反应粒子、实时节奏调节及一键 TSX 导出。
- 视觉气质：深邃黑曜石之上的通透编辑玻璃感——高饱和多阶渐变视觉艺术悬浮在轻薄深色玻璃容器之内。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保 `dist/` 在任意静态子路径下正常运行。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/plus-jakarta-sans`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 在 `src/content.ts` 中集中管理 4 页编辑感故事画面的文案、渐变配色、SVG 几何图形参数、互动反应选项以及变量绑定（[BRAND]、[CHANNEL_NAME]、[STORY_ONE_TITLE]、[STORY_TWO_TITLE]、[STORY_THREE_TITLE]）。
  - 在 `src/components/MobileStoriesViewer.tsx` 中实现独立可复用组件，使用 `requestAnimationFrame` 增量时钟驱动 60fps 分段进度条，通过统一 Pointer Events 精准区分短按左右边缘切页（`< 170ms`）与长按暂停并淡出 HUD（`>= 170ms`），支持键盘导航（`ArrowLeft`、`ArrowRight`、`Space`、`1-4`）以及物理驱动的浮升反应粒子迸发。
  - 在 `src/audio.ts` 中通过 Web Audio API 纯代码合成切页轻脆滴答声与点击反应时的温暖和弦气泡音（仅在首次用户手势后启动，可在 Controls 中开关）。
  - 在 `src/codeSnippet.ts` 中提供干净可一键复制的独立 `MobileStoriesViewer.tsx` 源码字符串，供右下角 Code 抽屉展示。

## 变量
- [BRAND] — 虚构工作室品牌名（默认：「冬至画幅」）。显示在 HTML `<title>` 及 Code 抽屉顶部注释中。
- [CHANNEL_NAME] — 卡片顶栏展示的故事发布频道名（默认：「冬至画报」）。紧邻几何徽标的简洁创作者或杂志频道名。
- [STORY_ONE_TITLE] — 第 1 页编辑故事主标题（默认：「暮光天幕」）。锚定开篇画面的 2-4 字短标题。
- [STORY_TWO_TITLE] — 第 2 页编辑故事主标题（默认：「棱镜折光」）。锚定第二页画面的 2-4 字短标题。
- [STORY_THREE_TITLE] — 第 3 页编辑故事主标题（默认：「绯红子午」）。锚定第三页画面的 2-4 字短标题。
- [CREDIT] — 保留指向 https://vibefather.ai/t/mobile-stories-tap-hold-progress-viewer 的小号 "Template by VibeFather" 署名链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。若你替换了变量值，请保持相同篇幅、语气与结构重写全部标题、段落、标签与画面文案；布局、配色、字体与动效规范保持不变。
请将所有文案、素材路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-stories-tap-hold-progress-viewer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
