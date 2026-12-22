> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 年度回顾里程碑短片工作室

请严格按照以下说明构建此网站。仅替换其中的 [VARIABLES] 为你自己的内容，其余部分保持不变。

## 简介
为 [STUDIO_NAME] 打造一座活力迸发、匠心独具的年度回顾里程碑短片工作室，默认预载「[RECAP_TITLE]」（「[CARD_COUNT]」、「[PALETTE_TAG]」）。整体视觉洋溢极具感染力的高阶潮流平面海报美学（以 `#0D0D12` 影棚工作台框起色彩饱满的编辑故事画布，绽放酸性青柠 `#C8FF00`、电光钴蓝 `#3B5BFF`、暖调珊瑚红 `#FF4D6D` 与紫外紫 `#9333EA` 弥散流体色网）：(1) **7 张风格迥异的动态故事卡（每张 3.0s，共 21s 无缝短片）** — `卡片 1：动态开篇海报`（倾斜滚动的排版跑马灯 + 变形液态色网团块，引出「你的高光一季」）、`卡片 2：超大动态核心指标`（弹性滚动递增计数器，如 `148,920 分钟持续创造`，四周扩散同心径向脉冲波纹）、`卡片 3：Top-5 榜单级联`（带弹性错峰滑入的排名胶囊卡片与动态水平进度条）、`卡片 4：巅峰连胜与节奏可视化`（跃动柱状波浪能量爆发，高亮「连续 47 天心流不断」）、`卡片 5：创造者人格原型揭晓`（戏剧化几何棱镜旋转揭晓专属称号如「暗夜构筑师」，搭配醒目编辑特质标签）、`卡片 6：全球影响轨道`（旋转地球/星环星座配悬浮里程碑节点），以及 `卡片 7：可分享总览海报`（将全部核心指标定格为高冲击力可下载海报，并漫天飘落欢庆几何彩带纸屑！）；(2) **4 套可完整编辑的回顾套件（零公历年份、零真实品牌！）** — `创作者季末回顾`、`工程交付效能版`、`设计工作室高光集` 与 `耐力跑者里程碑`；(3) **5 套色彩艺术指导主题包**（`酸性编辑风`、`电光包豪斯`、`落日孔版印刷`、`丝绒赛博`、`瑞士黑白波普`），均叠加细腻程序化印刷颗粒纹理；(4) **轻快程序化 Web Audio 合成器流行节拍** — 利落的 124 BPM 贝斯合成器、明亮拨弦琶音和弦、响指打击乐，以及精准踩在每 3 秒卡片切换点的干脆翻卡扫频音效（支持静音切换）；(5) **瞬时 `9:16 竖屏故事` ↔ `16:9 宽屏回顾` 画幅重构** + 点击任意卡片即可内联编辑指标与文案；(6) **真实离线导出** — 支持真实 `MediaRecorder` `.webm` 视频导出（画面 + 轻快合成器音轨同步封装！）、2x 可分享总览 `.png`，以及完整 7 卡拼图联系表 `.png` 导出！

- 受众：内容创作者、SaaS 增长团队、社区运营、社交媒体营销团队与开发者关系团队。
- 目标：交付一款极具传播力、色彩令人难以抗拒的动态里程碑视频生成器，让访客在数秒内替换自有数据并导出真实 WebM 回顾短片。
- 调性：大胆的编辑海报能量：欢快的动态排版、鲜活的弥散色网艺术与明快利落的节奏感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/bricolage-grotesque (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包引入 @fontsource/bricolage-grotesque (600, 700, 800)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 规划 14+ 个模块化 TypeScript 文件，分布于 src/reel/（meshBackdrop.ts 60fps 动态弥散流体色网 + 孔版印刷颗粒 + 放射光纹几何、cards.ts 全部 7 张带弹簧排版与彩带物理的独立动态故事卡渲染器、reelDirector.ts 支持 9:16 与 16:9 双画幅重构的 21 秒多卡转场编排器）、src/audio/（synthGroove.ts 基于 MediaStreamDestination 的轻快 124 BPM 程序化 Web Audio 贝斯/琶音/扫频引擎）、src/presets/（recapKits.ts 4 套零公历年份、零真实品牌的完整 7 卡可编辑套件）、src/exporters/（webmExporter.ts + contactSheet.ts），以及 src/components/（TopBar.tsx、ReelStage.tsx、CardStrip.tsx、CardEditor.tsx、StoryTimeline.tsx、ExportModal.tsx）。
  - 打开页面即预定位至极具冲击力的经典鲜活帧（例如 t=4.6s 附近的卡片 2 核心指标或卡片 5 人格原型揭晓），呈现锐利动态弥散色网、大胆编辑展示数字与顶部故事进度条，让首屏截图跃然屏上！
  - 在 Playwright 的 1440x900、1920x1080 与 390x844 移动端视口下验证全部 7 张卡片、4 套回顾套件、5 套配色主题、9:16 ↔ 16:9 画幅重构、内联指标编辑、播放/拖拽控制及导出弹窗。

## 变量
- [STUDIO_NAME] — 工作室品牌名（默认：「脉动纪」）。虚构回顾短片工作室名称
- [RECAP_TITLE] — 默认里程碑套件（默认：「创作者之季 · 里程碑典藏版」）。初始故事套件标题（不含公历年份）
- [CARD_COUNT] — 故事卡组徽章（默认：「7 张动态故事卡 · 21s」）。卡片数量与总时长
- [PALETTE_TAG] — 视觉美学徽章（默认：「弥散色网 + 合成节拍」）。视觉与音频亮点概览
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/annual-wrapped-milestone-reel-studio 的小号「Template by VibeFather」链接（默认：是；删除本行即可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同字数、调性与结构改写每一处标题、段落、标签与图像。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/annual-wrapped-milestone-reel-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
