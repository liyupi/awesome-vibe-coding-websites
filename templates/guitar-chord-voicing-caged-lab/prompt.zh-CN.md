> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 吉他和弦声位与 CAGED 实验室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个触感交互式吉他和弦声位与 CAGED 指板实验室（[BRAND]，默认 '[DEFAULT_KEY]'、'[TONE_MODE]'、'[TAGLINE_NOTE]'）。将日光制琴工作台美学与可演奏的 15 品交互式 SVG 玫瑰木琴颈、原生 Web Audio Karplus-Strong 吉他弦合成（下扫/上扫/琶音）、CAGED 颜色编码区域探索器、反向品丝点击和弦识别器，以及可演奏的 localStorage 和弦进行条相结合。

- 受众：吉他手、词曲作者、音乐教育者、爵士/neo-soul 学习者，以及浏览器音乐工具爱好者。
- 目标：在单个整洁无杂乱的录音室屏幕中，让吉他和声立即可听且可见——点击任何和弦或品丝，即可实时听到饱满的拨弦振动。
- 基调：温暖的日光原声制琴工作室——云杉羊皮纸表面、深色玫瑰木指板的真实感、黄铜品丝的精准，以及颜色编码的音程清晰度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 通过 Web Audio API 原生合成逼真的吉他拨弦声（Karplus-Strong 滤波噪声脉冲或丰富的谐波阻尼振荡器 + 琴体共振峰 BiquadFilter + 立体声温暖延迟），可选 Acoustic Steel、Warm Nylon 和 Clean Jazz Electric 音色——零外部音频文件。
  - 确保所有交互式指板点击、和弦切换和进行播放都能在首次手势时干净地恢复 AudioContext，并让被拨动的 SVG 琴弦产生视觉振动。

## 变量
- [BRAND] — 吉他声部编配工作室名称（默认："FretAtlas"）。虚构的触感音乐实验室品牌
- [BRAND_SLUG] — 小写域名标识（默认："fretatlas"）。用于导出的和弦谱页脚
- [DEFAULT_KEY] — 初始进行预设名称（默认："G Major · Acoustic Folk & Jazz Voicings"）。启动时加载
- [TONE_MODE] — 默认 Web Audio 吉他音色（默认："Steel-String Acoustic"）。初始弦音色选择器
- [TAGLINE_NOTE] — 工作室引擎副标题（默认："CAGED Geometry · Real-Time Plucked String Audio"）。页眉描述文字
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/guitar-chord-voicing-caged-lab（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/guitar-chord-voicing-caged-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
