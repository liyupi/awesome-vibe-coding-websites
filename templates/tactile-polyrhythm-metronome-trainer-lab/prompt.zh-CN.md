> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 触感复节奏节拍器训练实验室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款为 [BRAND]（[CHASSIS_CODE]，默认 '[DEFAULT_RATIO]'、'[TIMBRE_NOTE]'）打造的正统工业制表风格 Web Audio API 多节奏节拍器与练习训练器。它将零漂移的 Web Audio 前瞻调度合成器与同心旋转的几何多边形环、触感旋钮式 BPM 拨盘、步进重音以及渐进式速度爬升相结合。

- 受众：鼓手、多乐器演奏者、音乐制作人、节奏学生，以及受硬件启发的交互设计师。
- 目标：在浏览器中交付一件真正可演奏、极其精准的乐器，让声音、几何相位运动与实体阳极氧化控件的感觉，与定制的录音室桌面设备别无二致。
- 基调：世纪中叶德国工业制表风格——拉丝铝、内凹的触感定位槽、清晰利落的机械质感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/ibm-plex-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/ibm-plex-sans（400、500、600）和 @fontsource/ibm-plex-mono（400、500、600）。
  - 实现一个真正的零漂移 Web Audio API 前瞻时钟（AudioContext.currentTime 通过 25ms 间隔提前 100ms 调度 + requestAnimationFrame 视觉相位插值），完全用代码合成 5 种不同的打击乐音色（Woodblock、Rimshot、Brass Bell、Marimba、Soft Click），零外部音频文件。

## 变量
- [BRAND] — 节拍器乐器名称（默认："ChronoPulse M4"）。虚构的钟表节奏单元名称
- [BRAND_SLUG] — 小写预设键（默认："chronopulse"）。用于 localStorage 预设存储
- [CHASSIS_CODE] — 雕刻底盘序列号行（默认："CP-400 PRECISION POLYRHYTHM LAB"）。上面板雕刻
- [DEFAULT_RATIO] — 默认比率显示标签（默认："3 : 2 Hemiola · 112 BPM"）。初始活动律动显示
- [TIMBRE_NOTE] — 音频引擎状态徽章（默认："Web Audio Lookahead · Zero-Drift"）。微妙的精密引擎标签
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接至 https://vibefather.ai/t/tactile-polyrhythm-metronome-trainer-lab（默认：是；删除此行以移除它）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图像——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图像路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块键控，以便之后无需触碰组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/tactile-polyrhythm-metronome-trainer-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
