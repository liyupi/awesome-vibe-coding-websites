> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 街机游戏工作室落地页

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND]（[STUDIO_PITCH]）打造一个单页像素风街机工作室落地页。首屏视觉核心是一台纯 CSS 绘制的复古街机机台，屏幕内运行一款真正可玩的 Canvas 跑酷小游戏 [HERO_GAME]：像素小人可跳跃越过或下蹲避开障碍物，奔跑速度随时间逐步提升，并具备实时计分器及待机演示（attract）、游玩（playing）、暂停（paused）和游戏结束（game-over）四种状态。机台旁设有一块前五名高分榜，支持 3 字母玩家署名录入，成绩保存至 localStorage 并支持重置。下方依次为游戏作品滚动跑马灯、呈街机卡带造型的游戏陈列网格、工作室介绍区块、纯前端邮件订阅表单与页脚。屏幕表面覆盖完整 CRT 显像管质感（扫描线、暗角、屏幕弧度与轻微闪烁）。全站不包含任何音频。

- 受众：正在发掘这家驻扎于 [HOME_BASE] 的小型独立工作室的玩家、游戏媒体与发行商。他们应当在五秒之内直观感受到工作室的气质——最好是通过立刻上手玩上一局。
- 目标：吸引访客在首屏试玩 [HERO_GAME]、刷新排行榜、浏览工作室作品集并订阅 [NEWSLETTER_NAME]。
- 语气：俏皮、温暖而笃定。大字展示行采用经典街机机台口吻（投币开玩、玩家 1 就绪、是否继续？），正文采用平易近人的短句。绝不油滑世故，绝不官僚商业化。

## 技术栈
- 框架：Vite 5 + 原生 TypeScript
- 样式：手写 Vanilla CSS
- 依赖库：vite (MIT)、typescript (Apache-2.0)、@fontsource/press-start-2p (OFL-1.1)、@fontsource/vt323 (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 使用 `npm create vite@latest` 的 vanilla-ts 模板初始化项目。不要引入任何 UI 框架、游戏引擎、动画库或图标包。
  - `vite.config.ts`：设置 `base: './'`、`build.outDir: 'dist'`、`build.sourcemap: false`、`build.assetsInlineLimit: 0`。不得将 `src/` 复制进 `dist/`。
  - 执行 `npm install @fontsource/press-start-2p @fontsource/vt323`，并在 `src/main.ts` 顶部导入 `'@fontsource/press-start-2p/400.css'` 与 `'@fontsource/vt323/400.css'`。两款字体均仅包含 400 字重。
  - 文件结构：`index.html`、`src/main.ts`（启动与区块绑定）、`src/content.ts`（全部变量与每一处文案，含游戏列表、统计数字、跑马灯条目与提示语）、`src/game/runner.ts`（游戏循环、物理与状态机）、`src/game/sprites.ts`（字符串数组像素点阵及调色板映射）、`src/game/input.ts`（键盘、指针与触控按钮输入）、`src/scores.ts`（localStorage 高分榜管理）、`src/pixelart.ts`（将字符串点阵与调色板转为带 `shape-rendering='crispEdges'` 的 `<rect>` SVG 字符串的工具函数）、`src/styles/base.css`、`src/styles/crt.css`、`src/styles/components.css`。
  - 在 `base.css` 的 `:root` 上将全部颜色定义为 CSS 自定义属性（`--bg`、`--screen`、`--panel`、`--edge`、`--magenta`、`--green`、`--amber`、`--ink`、`--muted`）。全部 `@keyframes` 集中写在 `crt.css`（CRT 效果）或 `components.css`（界面效果）中。在每个 CSS 文件末尾以单一区块统一编写 `prefers-reduced-motion` 覆盖规则。
  - Canvas 以固定逻辑分辨率 320×180 渲染，通过 CSS 缩放（`width:100%`、`aspect-ratio:16/9`、`image-rendering:pixelated`），并设置 `ctx.imageSmoothingEnabled=false`。
  - 在绘制首帧 Canvas 文字之前，先 `await document.fonts.load('8px "Press Start 2P"')`，确保 HUD 绝不闪烁出回退字体。
  - 将每一次 `localStorage` 读写包裹在 `try/catch` 中并在异常时回退到内存状态，确保无痕浏览模式下绝不抛错。
  - `public/favicon.svg`：绘制一枚 16×16 像素硬币（琥珀金 `#ffb627` 圆盘、`#05060f` 描边、品红 `#ff2e88` 竖向投币孔槽），由 crispEdges `<rect>` 拼成。在 `index.html` 中引用它，并将标题设为 `<title>[BRAND] — 投币开玩</title>`。
  - 在项目根目录编写 `ASSETS.md`，列出两款 Fontsource 字体包（来源 URL、作者、OFL-1.1 许可证），并声明全部精灵图、图标与插画均为代码原创绘制。

## 变量
- [BRAND] — 工作室名称（默认：「灯笼字节游戏」）。用于导航栏、首屏、页脚、页面标题及 localStorage 键前缀
- [HERO_GAME] — 首屏可玩游戏标题（默认：「提灯夜奔」）。展示于机台顶灯牌、待机画面与主操作按钮中
- [STUDIO_PITCH] — 工作室一句话简介（默认：「一家三人独立工作室，专注制作午休时间就能通关的袖珍像素游戏」）。跟在工作室名称后自然成句的简介短语
- [HOME_BASE] — 所在城市 / 驻地（默认：「爱沙尼亚塔林」）
- [NEWSLETTER_NAME] — 邮件通讯名称（默认：「存档点周报」）
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/arcade-game-studio-landing-page 的小号「Template by VibeFather」署名链接（默认：是；删除本行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与画面设定——保持相同的长度、语气与结构。布局、色彩、字体与动效保持如下规范。
将所有文案、资源路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后在不修改组件代码的情况下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/arcade-game-studio-landing-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
