> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 摆波复节奏音频实验室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一件令人着迷的 60fps HTML5 Canvas 摆波物理与 Web Audio 生成式打击乐器（[BRAND]，默认 '[DEFAULT_SCALE]'、'[CYCLE_SPEC]'、'[PHYSICS_BADGE]'）。让访客按下 Play，直接拖动到标志性的 `25%` / `33%` / `50%` 双螺旋相位对齐点，切换 5 种音阶和 3 种声学音色（Wood Marimba、Thumb Kalimba、Glass Celesta），单独开关每个摆，并将喜爱的作品保存在 localStorage 中。

- 受众：音乐人、创意编程者、物理教育工作者、生成艺术爱好者，以及寻求一件令人难忘的冥想式浏览器乐器的访客。
- 目标：带来即时的视觉与听觉魅力——第一次按下 Play 就会释放出层层叠叠的和声波与晶莹的多节奏，并与真实的摆物理同步。
- 基调：钟表天文台般的静谧——深邃的黑曜石厅堂、温暖磨光的黄铜摆锤、发光的相位轨迹，以及零杂乱的界面装饰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（500、600）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 计算精确的谐波摆角 `theta_i(t) = A * cos(2 * Math.PI * (baseOsc + i) * (t / cycleSec))`，使过零点触发确定性的立体声声像 Web Audio 声音（Wood Marimba：基频 + 4 次谐波快速衰减琴槌敲击；Kalimba：温暖正弦波 + 微妙的金属 2.9x 音叉叮声；Glass Celesta：纯净水晶般闪烁 + 算法立体声延迟混响），并配有 DynamicsCompressorNode 主安全限幅器。
  - 在 60fps HTML5 Canvas 上同时支持侧立面弧形视图（Side-Elevation Arc View）和俯视相位螺旋视图（Top-Down Phase Spiral View），以及交互式周期相位滑块（`0%–100%`），带有快速跳转模式芯片（`0% Unison`、`25% Quad Wave`、`33% Triple Braid`、`50% Double Helix`）。

## 变量
- [BRAND] — 摆锤乐器名称（默认："HarmonicArc"）。虚构的钟表音频物理玩具
- [BRAND_SLUG] — 小写域名标识（默认："harmonicarc"）。用于 localStorage 预设前缀
- [DEFAULT_SCALE] — 初始音阶预设（默认："Major Pentatonic · 15 Brass Bobs"）。加载的调音描述
- [CYCLE_SPEC] — 默认谐波周期注释（默认："60s Unison Cycle · Wood Marimba"）。初始周期摘要
- [PHYSICS_BADGE] — 物理引擎规格标签（默认："Exact Linear-Harmonic Phase Math · Web Audio"）。顶栏技术标签
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/pendulum-wave-polyrhythm-audio-lab（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/pendulum-wave-polyrhythm-audio-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
