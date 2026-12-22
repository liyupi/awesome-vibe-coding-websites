> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动效 UI 组件库

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
打造一座极简暗黑专业级 30 款原创动效 UI 组件画廊，标题为 [BRAND]，副标题为 [TAGLINE]，在近黑（#0A0A0B）与中性灰工作室画布上提供访客可实时切换的主题强调色，默认值为 [DEFAULT_ACCENT]（#7C5CFF）。从零手写全部 30 个真实可交互的动效演示：磁吸按钮（Magnetic Button）、聚光卡片（Spotlight Card）、字符乱码解密（Text Scramble）、逐字拆解浮现（Split-Letter Reveal）、动效图标光束（Animated Icon Beams）、无限徽标跑马灯（Infinite Logo Marquee）、圆锥渐变流光边框（Conic Gradient Border）、放大镜程序坞（Magnifying Dock）、数字滚轮计数器（Number Ticker）、3D 倾斜卡片（3D Tilt Card）、光标拖尾画板（Cursor Trail Pad）、涟漪与礼花按钮（Ripple & Confetti Button）、滚动堆叠卡片（Scroll-Stacking Cards）、弹性滑动标签页（Animated Sliding Tabs）、极光网格背景（Aurora Mesh Background）、发光交互网格（Glowing Interactive Grid）、形变胶囊提示条（Morphing Pill Toast）、打字机终端（Typewriter Terminal）、图像对比滑块（Image Comparison Slider）、微光骨架屏加载器（Shimmer Skeleton Loader）、长按确认按钮（Hold-to-Confirm Button）、悬浮徽章轨道（Floating Badge Orbit）、弹性切换开关（Elastic Toggle Switch）、翻页时钟倒计时（Flip-Clock Countdown）、脉冲雷达扫描（Pulse Radar Ping）、平滑手风琴展开（Accordion Smooth Reveal）、径向指令轮盘（Radial Command Wheel）、实时音频律动条（Live Audio Bars Meter）、动态定价切换器（Kinetic Pricing Toggle）以及全息箔片芯片（Holographic Foil Chip）。配备精选实时工作台（Workbench），支持速度（0.5×–2.5×）、强度（20%–100%）与强调色实时调节、深浅预览底面切换、可复制 React + Tailwind 代码片段标签页、一键「复制为 Prompt」按钮、搜索栏、6 大分类筛选器，以及支持键盘唤起的 `⌘K` 命令面板。

- 目标受众：正在寻找精致、可即插即用落地页微交互的前端开发者、设计工程师与独立产品创作者。
- 目标：让访客在首屏第一帧就能把玩真实触感动画，实时自定义速度、配色与动效强度，并一键复制生产级 React + Tailwind 代码或 AI Prompt。
- 语调：刀锋般利落的开发者工作室气质——克制的近黑界面外壳，让每一枚流光交互组件成为绝对主角。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 和 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）和 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `src/data/componentsCatalog.ts` 中为全部 30 个组件编写元数据、分类、整洁可复制的 React + Tailwind 代码片段与「复制为 Prompt」规范。
  - 在 `src/components/LiveDemos.tsx` 中实现全部 30 个真实可交互的组件预览，并动态响应 `accentColor`、`speed`、`intensity` 与 `surfaceTheme`（`'dark' | 'light'`）属性。
  - 在 `src/App.tsx` 中构建吸顶工具栏（含实时强调色色板 + 自定义取色器）、精选交互式工作台、30 张实时组件画廊网格以及 `⌘K` 键盘命令面板弹窗。

## 变量
- [BRAND] — 组件画廊名称（默认：「动效工坊」）。动效 UI 组件库品牌名
- [TAGLINE] — 首屏副标题（默认：「30 个原创 React & Tailwind 动效组件，开箱即用。」）。精炼的画廊副标题
- [DEFAULT_ACCENT] — 默认强调色十六进制值（默认：「#7C5CFF」）。访客可实时切换的初始强调色
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/animated-ui-components-gallery 的小型「Template by VibeFather」链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、语调和结构改写每一处标题、段落、标签和配图；布局、配色、字体与动效保持如下描述不变。
将所有文案、图片路径和链接集中存放在单个内容文件中（例如 `src/content.ts`），按区块键值索引，方便后续在不改动组件的情况下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/animated-ui-components-gallery?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
