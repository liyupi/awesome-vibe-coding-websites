> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 复古桌面系统作品集

请严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的值，其余内容保持不变。

## 简介
为常驻 [CITY] 的 [DISCIPLINE] [OWNER_NAME] 打造的单页作品集网站，整体以一套名为「[BRAND] Shell」的虚构 90 年代末桌面操作系统呈现。简短的逐字开机日志之后，画面进入青灰底色桌面，配有像素图标、带实时时钟的底部任务栏以及开始菜单。所有内容均承载于带立体斜面的窗口之中（关于、作品、混剪、联系、废纸篓），支持拖拽、聚焦、最小化、最大化与关闭。「作品」文件浏览器中的每个项目都会打开独立窗口，并循环播放由 CSS、SVG 或 Canvas 绘制的动效预览。移动端桌面自动转为固定任务栏上方的手风琴折叠窗口列表。整体视觉完全原创：暖调斜面边框、奶油白窗口内页、低饱和青灰壁纸与唯一的橘红强调色，不使用任何真实操作系统的品牌标识、配色、图标或文案。

- 目标受众：正在寻找自由职业 [DISCIPLINE] 的工作室、广告代理与美术指导。他们愿意花一分钟时间，在阅读简介前先探索把玩整个网站。
- 核心目标：吸引访客至少打开一个项目窗口观看循环预览，随后能从「联系」窗口或开始菜单轻松联系到 [CONTACT_EMAIL]。
- 语气风格：俏皮、带点极客味且温暖亲切。用简短句式对帧率、缓动曲线与渲染耗时展现冷幽默。文案绝不模仿任何真实操作系统的提示信息。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (MIT)、@fontsource/pixelify-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)、@fontsource/silkscreen (OFL-1.1)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 使用 `npm create vite@latest`（`react-ts` 模板）初始化，随后安装 `motion`、三个 `@fontsource` 字体包，并将 `tailwindcss@3.4`、`postcss`、`autoprefixer` 安装为开发依赖；运行 `npx tailwindcss init -p`。
  - `vite.config.ts`：设置 `base: './'`、`build.outDir: 'dist'`、`build.sourcemap: false`。默认启用压缩并确保 `src/` 不进入 `dist/`。
  - `main.tsx` 引入 `@fontsource/pixelify-sans/400.css`、`500.css` 与 `700.css`，`@fontsource/ibm-plex-mono/400.css`、`500.css` 与 `600.css`，以及 `@fontsource/silkscreen/400.css`。
  - `tailwind.config.js` 的 `theme.extend.colors`：`desk: #4F7E7A`、`deskDot: #46716D`、`chrome: #CBC5B7`、`hi: #FFFCF3`、`lo: #6E695F`、`edge: #24211C`、`cream: #F3ECDD`、`creamDim: #E4DBC8`、`ink: #1F1D1A`、`slate: #24323A`、`stage: #1A2228`、`idle: #8F8A80`、`accent: #FF6A2B`、`accentDeep: #C94A16`、`plum: #6E5F78`、`olive: #6F7656`。
  - `tailwind.config.js` 的 `theme.extend.fontFamily`：`display: ['Pixelify Sans', 'monospace']`、`pixel: ['Silkscreen', 'monospace']`、`mono: ['IBM Plex Mono', 'monospace']`。
  - 在 `src/index.css` 的 `@layer components` 中定义 `.bevel-out`（`box-shadow: inset 1px 1px 0 #FFFCF3, inset -1px -1px 0 #24211C, inset 2px 2px 0 #E9E2D2, inset -2px -2px 0 #6E695F`）、`.bevel-in`（将上述四层阴影的明暗对调）以及 `.win-shadow`（`box-shadow: 4px 4px 0 rgba(20,24,22,.35)`）。
  - 将全部关键帧（`blink`、`caret`、预览循环、`scraps-out`）写入 `src/index.css`。在 `@media (prefers-reduced-motion: reduce)` 下为所有关键帧动画设置 `animation: none`。
  - 将所有文案、六个项目、开机日志行、废纸篓条目与弹窗文本集中在 `src/content.ts`。若变量值与默认值不同，请针对新的人物与专业方向改写全部文案，保持相近篇幅与结构。
  - 将窗口管理器放在 `src/os/useWindowManager.ts`：用 `useReducer` 维护窗口映射表 `{id, kind, open, minimized, maximized, x, y, w, h, z, prevRect}` 与 `zCounter`。动作包括 `OPEN`、`CLOSE`、`FOCUS`、`MINIMIZE`、`TOGGLE_MAX`、`MOVE`。`FOCUS` 将 `z` 设为 `++zCounter`，所有已打开且未最小化的窗口中 `z` 最大者即为当前焦点窗口。
  - 在 `src/os/Window.tsx` 中自行用标题栏的指针事件实现拖拽：`pointerdown` 调用 `setPointerCapture` 并记录偏移量，`pointermove` 在 `requestAnimationFrame` 内派发 `MOVE`，`pointerup` 释放捕获。限制拖拽边界，确保标题栏至少有 80px 留在桌面内且绝不高于 `y=0`。窗口最大化时及视口宽度低于 768px 时禁用拖拽。
  - 每个项目预览在 `src/previews/` 中作为独立组件，接收 `{playing: boolean}` 属性。Canvas 预览使用 `requestAnimationFrame`，适配 `devicePixelRatio`，并在 `playing` 为 `false` 或组件卸载时取消动画帧循环。
  - 在 `src/os/icons.tsx` 中将像素图标编写为 16×16 字符串网格（每字符映射一种色板色），渲染为带 `shape-rendering='crispEdges'` 的 SVG `<rect>`，以 48×48 尺寸展示。
  - `public/favicon.svg` 为一枚 16×16 像素循环徽标：橘红圆环内嵌奶油白播放三角。文档 `<title>` 为 `'[BRAND] Shell — [OWNER_NAME], [DISCIPLINE]'`。
  - 在项目根目录编写 `ASSETS.md`，说明全部图标、预览动画与壁纸均为代码绘制，并列出三个 Fontsource 字体包及其 OFL-1.1 许可证。

## 变量
- [BRAND] — 工作室 / 系统名称（默认值："循帧工坊"）。以「[BRAND] Shell」形式显示在开机日志、开始菜单竖幅与桌面水印中
- [OWNER_NAME] — 你的姓名（默认值："林知夏"）
- [DISCIPLINE] — 专业方向（默认值："动态设计师"）。决定关于页文案与项目类型
- [CITY] — 所在城市（默认值："杭州"）
- [CONTACT_EMAIL] — 联系邮箱（默认值："hello@loopwork.example"）
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/retro-desktop-os-portfolio（默认：保留；删除此行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应改写所有标题、段落、标签与图示内容——保持相近的篇幅、语气与结构。布局、配色、排版与动效均保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块组织，以便日后在不修改组件代码的前提下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/retro-desktop-os-portfolio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
