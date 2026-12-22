> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动画数据故事视频工作室

请严格按照以下说明构建本网站。将文中的 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [STUDIO_NAME] 打造一款锐利清晰、出版级水准的动画数据故事视频工作室，默认预载「[STORY_TITLE]」（「[CHART_MODES]」，「[FORMAT_LABEL]」）。整体视觉如同沉静克制的瑞士编辑部新闻室与动态影像制作台（`#F7F5F0` 温润典藏纸面工作室外壳，视频舞台内支持一键切换浅色或深色画布主题，配备极度工整的等宽表格数字与零冗余视觉干扰）：（1）**4 套真实 60fps Canvas2D 动画图表引擎**——`横向动态条形竞赛图`（如丝般顺滑的弹簧 Y 轴排位超车动效、动态缩放坐标网格线、领跑者反超登顶 #1 时的细腻辉光脉冲、实时滚动的等宽数值计数器与大号水印阶段角标）、`自动绘制多序列折线故事图`（带发光领航圆点的平滑笔尖绘线、自动避让防重叠的末端标签以及里程碑垂直标注图钉）、`动态气泡轨迹图`（支持 X/Y/半径平滑插值并附带半透明运动拖尾的气泡）、以及`堆叠份额面积流图`（如丝带般流动展现市场份额演变的动态面积图）；（2）**5 套引人入胜的预置数据故事（零真实品牌、零日历年份！）**——`算力能效指数`（虚构实验室：曜阳、隼翼、矢量、晴光、子午、北极光，跨越 `Phase 1 → Phase 12`）、`全球电动出行渗透曲线`（各区域 `Q1 → Q12`）、`企业级 SaaS ARR 扩张轨迹`（各产品线 `Cycle 1 → Cycle 12`）、`边缘云吞吐量基准竞赛` 以及 `清洁电网发电结构演变`——每套故事均自带开场标题卡、2 枚按节拍触发的中段要点注释弹窗（例如「曜阳在第 7 阶段反超登顶」），以及利落的片尾来源/行动号召卡；（3）**实时内联数据与故事编辑器**——实时编辑标题、副标题、单位后缀（`TFLOPS`、`$M ARR`、`GW`、`%`）、数据序列名称/配色与表格单元格数值，改动即刻重算预览，同时支持 CSV 粘贴/导入；（4）**4 套出版级视觉主题**（`瑞士象牙纸刊`、`金融终端暗黑`、`财经鲑鱼纸报`、`演讲厅午夜蓝`），并支持 `16:9 横屏 / 9:16 竖屏 / 1:1 方形` 画幅比例一键自适应重排；（5）**克制播报级音频提示（Web Audio）**——阶段推进时的清脆木鱼/马林巴轻敲声，以及有序列登顶 #1 时的细腻共鸣钟声（附静音开关）；（6）**真实离线导出**——支持 `MediaRecorder` 真实 `.webm` 视频录制（画面 + 音频提示同步合成！）、2 倍高 DPI 出版级 `.png` 静态帧快照，以及可二次编辑的 `.csv` / `.json` 工程文件导出。

- 目标受众：数据新闻记者、SaaS 增长营销人员、视频创作者、创业公司创始人以及金融分析师。
- 目标：交付一款锋锐干练、开箱即用的动画数据故事视频工作室，以毫不费力的编辑体验与播报级 WebM 成片输出在第一眼打动访客。
- 调性：权威克制的瑞士数据新闻美学：工整等宽表格数字、顺滑自然的排位超车物理动效、洗练的新闻室版式节制感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/newsreader (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 @fontsource/newsreader（500、600、700）、@fontsource/inter（400、500、600、700）与 @fontsource/jetbrains-mono（400、500、600）。
  - 架构 14 个以上模块化 TypeScript 文件，分布于 src/charts/（dataTypes.ts、interpolation.ts 平滑三次插值与弹簧 Y 轴排位超车求解器、barRaceRenderer.ts、lineStoryRenderer.ts、bubbleOrbitRenderer.ts、stackedAreaRenderer.ts、storyDirector.ts 支持 16:9/9:16/1:1 的高 DPI Canvas2D 片头/主体/批注/片尾序列导演引擎）、src/audio/（tickAudio.ts 基于 Web Audio 与 MediaStreamDestination 的阶段节拍音与榜首反超钟声）、src/presets/（stories.ts 含 5 套 12 阶段丰富数据集，严禁真实品牌名或日历年份）、src/store/（storyStore.ts 含实时表格编辑与 CSV 导入导出）、src/exporters/（webmExporter.ts）以及 src/components/（TopBar.tsx、ChartStage.tsx、DataTableDrawer.tsx、StyleInspector.tsx、StoryTimeline.tsx、ExportModal.tsx）。
  - 首屏打开即预设定位在激动人心的竞赛高潮帧（例如 Phase 8，进度约 62%），呈现醒目的瑞士编辑风动态条形正处于激烈超车瞬间、清晰批注角标可见、等宽数字严格对齐，确保初始 QA 截图瞬间具备出版级成片水准！
  - 在 Playwright 中针对 1440x900、1920x1080 及 390x844 移动端视口，验证全部 4 种图表模式、全部 5 套故事、全部 4 套主题、16:9/9:16/1:1 画幅比例、内联表格编辑、播放/拖拽进度条以及导出弹窗。

## 变量
- [STUDIO_NAME] — 工作室品牌名称（默认：「影数工坊」）。虚构数据视频工作室名
- [STORY_TITLE] — 默认数据故事标题（默认：「算力能效指数 · 阶段排位赛」）。初始图表故事主标题
- [CHART_MODES] — 支持的图表类型（默认：「条形竞赛 · 折线 · 气泡 · 面积」）。动画图表引擎摘要
- [FORMAT_LABEL] — 导出画幅规格（默认：「16:9 · 9:16 · 1:1 WebM」）。视频格式徽章
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/animated-data-story-video-studio（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应改写每一处标题、段落、标签与画面内容——保持相同的篇幅、语气与结构。布局、色彩、字体与动效则保持与说明一致。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/animated-data-story-video-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
