> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 年度回顾里程碑短片工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [STUDIO_NAME] 打造一个充满电光火石般活力、精心制作的年度回顾里程碑短片工作室，预载 '[RECAP_TITLE]'（'[CARD_COUNT]'、'[PALETTE_TAG]'）。采用极具感染力的高级时装图形海报美学（`#0D0D12` 工作室工作区，框住超鲜艳的编辑式故事画布，画布迸发酸性青柠 `#C8FF00`、电光钴蓝 `#3B5BFF`、暖珊瑚 `#FF4D6D` 和紫外光 `#9333EA` 的色彩网格）：(1) **7 张独特的动态故事卡片（每张 3.0s，共 21s 无缝短片）** — `Card 1: Kinetic Opener Poster`（滚动倾斜字体跑马灯 + 变形液态网格团块，引出 'YOUR SEASON IN MOTION'）、`Card 2: Giant Animated Hero Metric`（弹性滚动计数器，例如 `148,920 MINUTES CREATED`，周围环绕扩张的同心径向脉冲）、`Card 3: Top-5 Ranked Cascade`（交错弹簧滑入的排名胶囊卡片，配动画水平进度条）、`Card 4: Peak Streak & Rhythm Visualizer`（动态条形波强度爆发，突出 '47-DAY UNBROKEN FLOW'）、`Card 5: Creative Archetype Reveal`（戏剧性几何棱镜旋转，揭晓如 'THE NIGHT ARCHITECT' 的签名标题，配大胆编辑式特质标签）、`Card 6: Global Reach Orbit`（动画旋转地球/环形星座，带浮动里程碑节点）和 `Card 7: Shareable Summary Poster`（所有关键指标锁定在高冲击力可下载海报中，配节日几何丝带纸屑！）；(2) **4 套完整可编辑回顾套件（零日历年、零真实品牌！）** — `Creator Season Recap`、`Engineering Velocity Edition`、`Design Studio Highlights` 和 `Endurance Runner Milestones`；(3) **5 套色彩艺术指导包**（`Acid Editorial`、`Electric Bauhaus`、`Sunset Risograph`、`Velvet Cyber`、`Swiss Monochrome Pop`），带程序化细微印刷颗粒叠加；(4) **欢快程序化 Web Audio 合成器流行节拍** — 清脆的 124 BPM 贝斯合成器、明亮拨弦琶音和弦、响指打击乐，以及与 3s 故事卡片节奏锁定的清脆翻卡过渡扫频（带静音切换）；(5) **即时 `9:16 Story Reel` ↔ `16:9 Widescreen Recap` 重排** + 点击任意卡片内联指标/文案编辑器；以及 (6) **真实离线导出** — 真正的 `MediaRecorder` `.webm` 视频（视觉 + 欢快合成器音轨！）、2x 可分享摘要 `.png`，以及完整 7 卡片联系表 `.png` 导出！

- 受众：创作者、SaaS 增长团队、社区经理、社交营销人员和开发者关系团队。
- 目标：交付一个病毒式传播、令人无法抗拒的彩色动态里程碑视频构建器，访客可在数秒内自定义自己的统计数据，并导出真正的 WebM 回顾短片。
- 基调：大胆的编辑式海报能量：欢快的动态字体、鲜艳的色彩网格艺术、清脆的节奏感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/bricolage-grotesque (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/bricolage-grotesque（600、700、800）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/reel/ 下构建 14+ 个模块化 TypeScript 文件（meshBackdrop.ts 动画 60fps 彩色流体网格 + 孔版印刷颗粒 + 旭日几何图形，cards.ts 所有 7 个独特的动态故事卡片渲染器，带弹簧排版和彩纸物理效果，reelDirector.ts 21 秒多卡片过渡编排器，支持 9:16 和 16:9 重排）、src/audio/（synthGroove.ts 欢快的 124 BPM 程序化 Web Audio 贝斯/琶音/呼啸引擎，带 MediaStreamDestination）、src/presets/（recapKits.ts 4 个完整的 7 卡片可编辑套件，零日历年或真实品牌）、src/exporters/（webmExporter.ts + contactSheet.ts）和 src/components/（TopBar.tsx、ReelStage.tsx、CardStrip.tsx、CardEditor.tsx、StoryTimeline.tsx、ExportModal.tsx）。
  - 在视觉上标志性、充满活力的帧上打开预清洗（例如卡片 2 英雄指标或卡片 5 原型揭示，约 t=4.6s），带有清晰的动画彩色网格、大胆的编辑展示数字和顶部故事进度条，以便第一次 QA 捕获从屏幕上爆发出来！
  - 在 Playwright 中验证所有 7 张卡片、所有 4 个回顾套件、所有 5 个调色板、9:16 ↔ 16:9 重排、内联指标编辑、播放/擦洗传输和导出模态框，在 1440x900、1920x1080 和 390x844 移动端。

## 变量
- [STUDIO_NAME] — 工作室品牌名称（默认：“PulseWrap”）。虚构的回顾短片工作室名称
- [RECAP_TITLE] — 默认里程碑套件（默认：“Creator Season · Milestone Edition”）。初始故事套件标题（不含日历年）
- [CARD_COUNT] — 故事卡组徽章（默认：“7 Kinetic Story Cards · 21s”）。卡片数量与时长
- [PALETTE_TAG] — 美学徽章（默认：“Chromatic Mesh + Synth”）。视觉与音频摘要
- [CREDIT] — 在页脚保留一个小的“Template by VibeFather”链接，指向 https://vibefather.ai/t/annual-wrapped-milestone-reel-studio（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/annual-wrapped-milestone-reel-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
