> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 机械摩尔斯电报实验室

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余所有内容保持不变。

## 简介
一台具真实触感的黄铜与电木机械摩尔斯电报仪器（[BRAND]，信标预设「[CALLSIGN]」，侧音频率「[DEFAULT_FREQ]」，拍发速率「[DEFAULT_WPM]」）。融合弹簧回弹的黄铜手键（Straight Key）与双桨自动键（Iambic Paddle）、实时 Web Audio 等幅电报（CW）音频合成、走纸式墨水纸带记录仪、实时摩尔斯译码器，以及交互式文本自动发报机。

- 目标受众：交互设计师、音频工程师、业余无线电学习者、教育工作者及复古硬件发烧友。
- 核心目标：打造令人难忘的触感网页乐器/仪器，带来宛如在温润胡桃木与板岩工作台上敲击实心机加工黄铜电键的真实体验。
- 视觉调性：钟表级精密硬件工坊——哑光电木炭黑机身、缎面拉丝黄铜高光、氧化紫铜接线柱与温润典藏米白纸带。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/playfair-display (OFL-1.1)、@fontsource/ibm-plex-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中始终设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 的脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中导入 `@fontsource/playfair-display`（500、600、700）、`@fontsource/ibm-plex-sans`（400、500、600）与 `@fontsource/ibm-plex-mono`（400、500、600）。
  - 纯粹使用 Web Audio API 实现全部 CW 侧音与轻柔黄铜继电器触点机械瞬态声（零 `.mp3`/`.wav` 文件）：仅在首次用户交互时初始化 `AudioContext`，以 5ms 起音/释音斜坡塑造振荡器增益包络，并在顶部工作台栏常驻静音/取消静音开关与音量旋钮。
  - 构建流畅 60fps HTML5 Canvas 走纸式米白纸带记录仪，实时打印墨水点/划脉冲，并制作可交互 SVG 黄铜手键 + 双桨自动键组件，带物理枢轴倾角与触点火花指示灯。

## 变量
- [BRAND] — 电报工作台名称（默认：「铜键电报」）。镌刻在黄铜编号铭牌上
- [CALLSIGN] — 默认信标练习报文（默认：「CQ DE BK4V AR K」）。预填于文本发报机输入框
- [DEFAULT_FREQ] — 默认侧音音高标签（默认：「650 Hz」）。初始 CW 振荡器频率显示
- [DEFAULT_WPM] — 默认发报速率标签（默认：「16 WPM」）。初始每分钟词数（WPM）设定
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/mechanical-morse-telegraph-lab（默认：是；删除此行可移除）

以下「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与配图描述——保持相同的篇幅、调性与结构；布局、配色、字体与动效严格按说明保持不变。
请将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/mechanical-morse-telegraph-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
