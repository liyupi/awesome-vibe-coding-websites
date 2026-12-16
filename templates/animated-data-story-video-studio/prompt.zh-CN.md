> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 动画数据故事视频工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 构建一个清晰、出版级品质的动画数据故事视频工作室，预载 '[STORY_TITLE]'（'[CHART_MODES]'、'[FORMAT_LABEL]'）。设计风格如同宁静的瑞士编辑部新闻室 + 动态制作间（`#F7F5F0` 温暖的档案纸张工作室外壳，或在视频舞台内可选深色画布主题，搭配超清晰的表格数字和零视觉杂乱）：(1) **4 个真正的 60fps Canvas2D 动画图表引擎** — `Racing Horizontal Bars`（如黄油般顺滑的弹簧 Y 轴排名超越、动态缩放的轴网格线、当领先者超越 #1 时微妙的辉光脉冲、动画表格计数器 + 大型水印 Stage 徽章）、`Self-Drawing Multi-Series Line Story`（平滑的尖端绘制，带有发光的引导点、自动避让的末端标签和里程碑垂直注释图钉）、`Animated Bubble Trajectory`（插值 X/Y/半径气泡，带有半透明的运动拖尾）和 `Stacked Share Area Flow`（流畅的动画面积丝带，展示变化的市场份额）；(2) **5 个引人入胜的预载数据故事（零真实品牌，零日历日期！）** — `Compute Efficiency Index`（虚构实验室：Helios、Kestrel、Vektor、Solis、Meridian、Boreal，跨越 `Phase 1 → Phase 12`）、`Global EV Adoption Curve`（`Q1 → Q12`，跨地区）、`Enterprise SaaS ARR Expansion`（`Cycle 1 → Cycle 12`，跨产品线）、`Edge Cloud Throughput Benchmark` 和 `Clean Grid Generation Mix` — 每个都带有开场标题板、2 个定时故事中段标注注释（例如 'Helios overtakes lead at Phase 7'）和清晰的结尾来源/CTA 板；(3) **实时内联数据与故事编辑器** — 编辑标题、副标题、单位后缀（`TFLOPS`、`$M ARR`、`GW`、`%`）、系列名称/颜色和数字表格单元格，实时预览重新计算 + CSV 粘贴/导入；(4) **4 个出版视觉主题**（`Swiss Ivory Print`、`Financial Terminal Dark`、`Editorial Salmon Paper`、`Keynote Midnight`），以及即时 `16:9 YouTube / 9:16 Reels / 1:1 LinkedIn` 画幅重排；(5) **微妙的广播音频提示（Web Audio）** — 阶段推进时清脆柔和的木鱼/马林巴滴答声，以及每当一个系列取得 #1 领先时微妙共鸣的钟声（带静音开关）；以及 (6) **真正的离线导出** — 真正的 `MediaRecorder` `.webm` 视频（视觉 + 音频滴答声！）、2x 高 DPI 出版 `.png` 快照，以及可编辑的 `.csv` / `.json` 项目导出。

- 受众：数据记者、SaaS 营销人员、LinkedIn/YouTube 创作者、初创公司创始人和金融分析师。
- 目标：交付一个极其锐利、立即可用的动画数据故事视频工作室，以轻松的编辑和广播级 WebM 输出在第一眼就转化访客。
- 基调：权威的瑞士数据新闻：清晰的表格数字、轻松的超越物理效果、精致的新闻室克制。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/newsreader (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/newsreader（500、600、700）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/charts/ 中架构 14+ 个模块化 TypeScript 文件（dataTypes.ts、interpolation.ts 平滑三次曲线与弹簧 Y 轴排名超越求解器、barRaceRenderer.ts、lineStoryRenderer.ts、bubbleOrbitRenderer.ts、stackedAreaRenderer.ts、storyDirector.ts 在高 DPI Canvas2D 上跨 16:9/9:16/1:1 的 intro/body/callout/outro 序列编排器）、src/audio/（tickAudio.ts Web Audio 阶段滴答声与 #1 超越提示音，使用 MediaStreamDestination）、src/presets/（stories.ts 包含 5 个丰富的 12 阶段数据集，使用零真实品牌名称或日历年份）、src/store/（storyStore.ts 支持实时表格编辑与 CSV 导入/导出）、src/exporters/（webmExporter.ts）以及 src/components/（TopBar.tsx、ChartStage.tsx、DataTableDrawer.tsx、StyleInspector.tsx、StoryTimeline.tsx、ExportModal.tsx）。
  - 打开时预先定位到激动人心的比赛中段高潮帧（例如 Phase 8，约 62% 进度），带有大胆的瑞士编辑风格赛车条形图正处于超越中，清晰可见的标注注释，以及对齐的表格数字，使初始 QA 截图看起来立即达到出版级水准！
  - 在 Playwright 中于 1440x900、1920x1080 和 390x844 移动端验证所有 4 种图表模式、所有 5 个故事、所有 4 个主题、16:9/9:16/1:1 比例、内联表格编辑、播放/拖动传输以及导出模态框。

## 变量
- [STUDIO_NAME] — 工作室品牌名称（默认：“KinoChart”）。虚构的数据视频工作室名称
- [STORY_TITLE] — 默认数据故事（默认：“Compute Efficiency Index · Stage Race”）。初始图表故事标题
- [CHART_MODES] — 支持的图表类型（默认：“Bar Race · Line · Bubble · Area”）。动画图表引擎摘要
- [FORMAT_LABEL] — 导出比例规格（默认：“16:9 · 9:16 · 1:1 WebM”）。视频格式徽章
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/animated-data-story-video-studio（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/animated-data-story-video-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
