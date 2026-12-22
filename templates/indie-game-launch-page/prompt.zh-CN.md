> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 独立游戏发布页

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
专为一款虚构独立游戏打造的单页发布网站：包含标题自然融入画面的满屏手绘主视觉首屏、三段带视差效果的核心玩法章节、坦诚标注的预告片占位区块、配有微光地点标签的手绘世界地图前瞻、仅以季节表述的发售窗口与纯代码绘制的通用商店按钮，以及纯前端运行的愿望单/邮件订阅收尾区。

- 目标受众：即将发布一款氛围向作品的独立游戏工作室与个人开发者，以及为其打造首曝发布页的创意团队。
- 核心目标：凭一幅主视觉画作奠定氛围，用三个章节印证核心体验，将玩家安放进一片辽阔世界，最终以愿望单收口——同时坦诚说明本演示既不发送邮件也不附带实机视频。
- 语调风格：静谧而富有文学气息，宛如别在提灯内侧的一张手写便签：简短而富于画面感，温暖中带一丝庄重；预告片与商店按钮说明则平实坦诚其占位属性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：tailwindcss (MIT)、motion (MIT)、lucide-react (ISC)、@fontsource/cinzel (OFL)、@fontsource/alegreya (OFL)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 环境搭建：
  - 使用 `npm create vite@latest indie-game-launch-page -- --template react-ts` 初始化项目；添加 `tailwindcss@3.4`、`postcss` 与 `autoprefixer` 为开发依赖；添加 `motion`、`lucide-react`、`@fontsource/cinzel` 与 `@fontsource/alegreya` 为运行依赖。
  - `vite.config.ts`：配置 `base: './'`、`build.sourcemap: false`，构建输出至 `dist/`。
  - `tailwind.config.js`：扩展色彩 `dusk` `#141019`、`duskraised` `#1E1822`、`ashline` `#3A2F33`、`ember` `#E86A33`、`emberdeep` `#B34A22`、`parchment` `#F2E6D4`、`ashrose` `#A89599`；配置 `fontFamily`：`display` 为 `'Cinzel'`，`sans` 为 `'Alegreya'`；圆角：`panel` 为 `6px`，`pill` 为 `999px`。
  - `postcss.config.js`：`tailwindcss` + `autoprefixer`。
  - `src/components/ParallaxScene.tsx`：将画作包裹在 `overflow-hidden` 画框（`6px` 圆角）中；`img` 放大至 `1.12`，向指针方向平移 `±2.5%`（经 `rAF` 线性插值平滑，且仅在 `matchMedia('(pointer:fine)')` 成立时启用），并随区块滚动进度平移 `±4%`（Motion `useScroll` + `useTransform`）；在 `prefers-reduced-motion` 下停止所有位移，画作以 `scale 1.02` 静止呈现。
  - `src/components/EmberMotes.tsx`：十二颗 `3px` 余烬火星在首屏缓慢飘升——位置与持续时间读取自固定常量数组（8–14s 循环、错落延迟），纯 CSS `@keyframes` 实现，`aria-hidden`，并在 `prefers-reduced-motion` 下禁用。
  - 商店按钮纯代码通用绘制：抬升暮夜底色（`duskraised`）胶囊、lucide 图标（`store`、`gamepad-2`、`tag`）以及字面标签「商店 A」、「商店 B」、「商店 C」，下方配灰玫瑰色小字说明「演示用通用按钮——未链接真实游戏商店」；所有按钮均锚点跳转至 `#wishlist`，绝不跳转外部 URL。
  - 预告片区块为诚实占位符：海报画作中央叠加一枚 `72px` 余烬橙圆钮与 lucide 播放图标，框内圆钮下方为小字「预告片 — 占位展示」，框外下方配灰玫瑰色说明「手绘静态占位画面；本演示不包含视频文件。」点击时仅将播放图标轻推 `2px` 而不做其他动作；全站不出现任何 `<video>` 元素。
  - `src/lib/motion.ts`：显现动效变体（`opacity` `0→1`，`y` `26→0`，`800ms cubic-bezier(0.16,1,0.3,1)`，`110ms` 错峰，`whileInView` 仅触发一次），并通过 `useReducedMotion` 退化为 `200ms` 纯淡入。
  - 将所有面向用户的文案（游戏名、工作室、世界名称、发售窗口、首屏文案、三大章节、地图标签、表单文案）集中存放在 `src/content.ts` 中；各区块直接读取，便于一处替换。
  - `index.html`：设置 `<title>[GAME] — [STUDIO] 手绘冒险新作</title>` 及纯代码绘制的 `favicon.svg`（暮夜暗紫底色上的一点余烬橙微光）；无需其他冗余 meta 配置。

## 变量
- [GAME] — 游戏标题（默认：「余烬之帷」）。虚构的游戏名称——作为刊头融入主视觉画作，同时用于页面标题与愿望单文案。
- [STUDIO] — 工作室名称（默认：「空沼游戏」）。虚构开发工作室名称，署名于标题下方、发售区块与页脚。
- [WORLD] — 世界名称（默认：「灰烬幽谷」）。地图前瞻与文案所描绘的虚构世界（「[WORLD]的炉火已然熄灭」）。
- [WINDOW] — 发售窗口（默认：「余烬之季」）。仅使用季节风格的表述——「将于[WINDOW]启程」——严禁使用具体日期、月份数字组合或年份。
- [CREDIT] — 在页脚保留一枚小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/indie-game-launch-page（默认：yes；删除此行即可移除）。

「页面与区块」下的文案按默认值编写。如果你的变量值不同，请按相同长度、语调与结构重写每一句标题、段落、标签与配图描述。布局、色彩、字体与动效严格按规范保持不变。
请将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中，并按区块键值组织，便于日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/indie-game-launch-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
