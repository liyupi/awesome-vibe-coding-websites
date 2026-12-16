> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 动态歌词语录短视频工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 打造一个极具表现力、博物馆级的动态歌词引言短片工作室，开场呈现 '[SCRIPT_TITLE]'（'[CHOREO_LABEL]'、'[FORMAT_BADGE]'）。风格如同高阶瑞士排版工坊（`#101115` 静谧工作室黑曜石底色，框衬着经过强烈艺术指导的编辑式画布，衬线/无衬线字号对比锐利）：(1) **6 个独特的逐词动态运动引擎，基于 60fps Canvas2D** — `3D Perspective Flip-In`（单词沿水平基线锐利旋转，带有微妙的深度缩放）、`Elastic Spring Stack`（诗句带着厚重的弹簧过冲落地，并轻轻将前一句向上推）、`Split-Mask Curtain`（每个单词从无形的水平剃刀遮罩中干脆利落地切出）、`Cinematic Blur-Focus`（富有诗意的氛围感由柔到锐的焦点揭示，伴随轻柔的跟踪扩展）、`Orbital Arc Drift`（短语沿微妙的弧形排版基线滑行）、以及 `Rhythmic Scale Punch`（强调词在音乐强拍上爆发出纪念碑式的 2.2 倍斜体展示对比！）；(2) **5 个原创内置脚本（100% 原创文案，零版权歌词，零日历日期！）** — `Minimalist Craft Manifesto`（'Strip away the noise / until only the *signal* remains / craft is *silence* made visible...'）、`Midnight Synthesizer Verse`、`Indie Builder Anthem`、`Rainy Window Poetry` 和 `High-Energy Electronic Hook` — 其中将任意单词包裹在 `*asterisks*` 中，即可将其变为风格化的斜体/强调色动态强调主词！；(3) **6 种编辑式视觉美学**（`Warm Archival Film Paper`、`Swiss Brutalist Ink`、`Liquid Chrome Dark`、`Acid Poster Lime`、`Velvet Indigo Grain`、`Terracotta Editorial`），每种都带有微妙的程序化胶片颗粒、氛围感几何框架线条，以及精心策划的衬线+ grotesk 字体搭配；(4) **实时程序化 Web Audio BPM 律动** — 3 种可选背景氛围（`Lo-Fi Rhodes Chords`、`Midnight Synthwave Pulse`、`Minimal Metronome Click`），与 BPM（`84–136 BPM`）及时间轴上的视觉节拍标记干净同步；(5) **定时脚本编辑器 + 即时 `9:16 / 1:1 / 16:9` 重排** — 编辑任意行、切换 `*emphasis*` 词、添加/删除短语、调整行节拍长度，并在 18s 短片中无缝拖动浏览；以及 (6) **真正的离线导出** — 真实的 `MediaRecorder` `.webm` 视频（画面 + 背景律动！）、2x 排版海报 `.png`，以及 JSON 脚本导出。

- 受众：独立音乐人、创作者、通讯作者、设计工作室和社交叙事者。
- 目标：让动态排版视频创作变得轻松自如且堪比艺术画廊——输入一句引言，用 `*stars*` 包裹关键词，选择一种编舞，然后导出一段真实的 WebM 短片。
- 基调：艺术指导式的排版电影感：戏剧性的衬线/无衬线对比、呼吸般的纸张颗粒、富有节奏的编辑式从容。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/instrument-serif（400、400 italic）、@fontsource/space-grotesk（500、600、700）和 @fontsource/jetbrains-mono（400、500），并 await document.fonts.ready。
  - 在 src/kinetic/（scriptTypes.ts *emphasis* 解析器与节拍计时引擎、aesthetics.ts 6 个完整编辑主题，含程序化胶片颗粒与装饰性取景标记、choreographies.ts 全部 6 个数学化单词入场 Canvas2D 渲染器、lyricEngine.ts 60fps 多宽高比画布舞台，带微妙的镜头呼吸感）、src/audio/（beatGroove.ts 3 个程序化 BPM 伴奏合成器，带 MediaStreamDestination）、src/presets/（scripts.ts 5 个原创脚本）、src/exporters/（webmExporter.ts）和 src/components/（TopBar.tsx、LyricStage.tsx、ScriptEditor.tsx、StyleInspector.tsx、BeatTimeline.tsx、ExportModal.tsx）中架构 14+ 个模块化 TypeScript 文件。
  - 打开时预先定位到一句令人屏息的宣言高潮短语（例如 t=5.4s 的 'craft is *silence* made visible'，带戏剧性的斜体强调词对比、微妙的胶片颗粒和节拍指示器），让首次 QA 截图看起来像博物馆级的动态海报！
  - 在 Playwright 中于 1440x900、1920x1080 和 390x844 移动端验证全部 6 个动态引擎、全部 6 种视觉美学、全部 5 个脚本、*emphasis* 实时编辑、9:16/1:1/16:9 重排、Audio Beat 播放和 Export 模态框。

## 变量
- [STUDIO_NAME] — 工作室品牌名称（默认："TypePulse"）。虚构的动态歌词工作室名称
- [SCRIPT_TITLE] — 默认脚本预设（默认："Minimalist Craft · Spoken Manifesto"）。初始加载的引文/歌词卷轴
- [CHOREO_LABEL] — 编舞徽章（默认："6 Kinetic Engines · BPM Sync"）。动效能力标签
- [FORMAT_BADGE] — 宽高比徽章（默认："9:16 · 1:1 · 16:9 WebM"）。视频格式标签
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/kinetic-lyric-quote-reel-studio（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/kinetic-lyric-quote-reel-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
