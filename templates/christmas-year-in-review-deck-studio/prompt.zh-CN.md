> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 圣诞年度回顾幻灯片工作室

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为'[ORG_NAME]'打造一个杂志级、高转化率的**10 页幻灯片交互式圣诞年度回顾与节日感恩演示文稿工作室**，标题为'[DECK_SUBTITLE]'，重点突出旗舰里程碑'[HERO_METRIC]'，署名'[CLOSING_SENDER]'。默认采用惊艳的编辑式**北欧松绿与奶油（Nordic Pine & Cream）**美学（`#F5F0E6` 暖奶油色演示画布、`#153428` 深北欧常青绿主视觉幻灯片、`#9E2130` 节日蔓越莓红点缀、`#C89B3C` 拉丝古董金数据高亮、`#1C2522` 清晰编辑墨色），并可即时切换至`Midnight Champagne`、`Velvet Cranberry`和`Frost Minimal`主题，架构 24+ 个模块化 TypeScript 文件：(1) **10 页手工打造的交互式幻灯片（零通用项目符号列表！）**——第 1 页主视觉封面（`[ORG_NAME]`、`[DECK_SUBTITLE]`、动态金色星徽与飘雪），第 2 页动态 4 指标 KPI 展示（`[HERO_METRIC]` + 3 个动态弹簧计数器），第 3 页交互式四季旅程弧线（点击春/夏/秋/冬节点查看里程碑卡片！），第 4 页交互式径向/环形影响力与区域覆盖 SVG 可视化，带悬停提示，第 5 页前三产品/工艺发布 Bento 展示，第 6 页**可点击的团队感恩礼盒墙**（6 个精美包装的节日礼盒——点击后丝带展开并伴随微型彩纸，揭示真挚的团队与客户感谢留言！），第 7 页社区之声引言轮播，第 8 页工艺与愉悦条形分解，第 9 页前方地平线 · 下一季愿景支柱，第 10 页温暖节日祝酒与交互式雪爆签名卡（`[CLOSING_SENDER]`）；(2) **Keynote 工作室框架、幻灯片胶片条与全屏演示者模式**——为全部 10 页幻灯片提供清晰的左侧/底部缩略图胶片条，键盘`←/→/Space`导航，实时**编辑演示内容抽屉**（实时编辑`[ORG_NAME]`、副标题、旗舰 KPI、礼物留言与闭幕祝酒！），**演示者模式**隐藏工作室框架，带交互式发光金色**激光笔轨迹**，以及可切换的细微飘雪叠加层；(3) **程序化冬日风铃与页面滑动 Web Audio**——柔和的木质/钢片琴幻灯片过渡、拆礼丝带风铃与终场祝酒和弦；以及 (4) **实时`#gift=`交互式演示链接、2x 高 DPI 幻灯片 PNG 与 20 秒自动化 Keynote 高光 `.webm` 短片导出器**！

- 受众：创始人、SaaS 团队、设计机构、新闻通讯与创作者，向客户、投资者或队友呈现令人难忘的节日年度回顾。
- 目标：证明网页演示文稿可以比静态幻灯片鲜活 10 倍、欢乐 10 倍、高级 10 倍——将真实的交互式数据叙事与节日温暖融为一体。
- 基调：编辑式主题演讲的精致感：清晰的衬线展示标题、充裕的建筑感留白、触感十足的金与松绿图表，以及真挚的人类感恩。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/fraunces（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/deck/ 下架构 24+ 个模块化 TypeScript 文件（deckTypes.ts、defaultDeckData.ts 为全部 10 张幻灯片提供丰富的零年份节日回顾数据、deckThemes.ts 4 套完整的编辑风格配色方案、AmbientSnowCanvas.tsx 可切换的微妙降雪层、LaserPointerCanvas.tsx 为演示者模式提供平滑的金色指针轨迹）、src/slides/（Slide01Cover.tsx、Slide02KpiGrid.tsx、Slide03SeasonArc.tsx、Slide04ImpactChart.tsx、Slide05HighlightsBento.tsx、Slide06GratitudeGiftWall.tsx 可交互的拆礼物盒！、Slide07VoicesCarousel.tsx、Slide08DelightMetrics.tsx、Slide09NextSeason.tsx、Slide10HolidayToast.tsx）、src/audio/（deckAudio.ts Web Audio 轻柔钢片琴幻灯片提示音、拆礼物弹出音效与终场祝酒闪光音效 + MediaStreamDestination）、src/store/（deckStore.ts 带 #gift= 可分享状态）、src/exporters/（exportDeckMedia.ts 2x Canvas 渲染的幻灯片 PNG + 20 秒自动播放幻灯片集锦 WebM），以及 src/components/（DeckHeader.tsx、SlideStage.tsx、SlideFilmstrip.tsx、DeckEditorDrawer.tsx、ExportModal.tsx）。
  - 立即打开第 1 张幻灯片（'[ORG_NAME] · Annual Holiday Review'），采用阳光明媚的 'Nordic Pine & Cream' 主题，带有清晰的 Slide 1/10 徽章、简洁的缩略图胶片条、醒目的 `Next Slide →` 和 `Present Mode` 操作按钮，以及微妙的氛围降雪。
  - 确保全部 10 张幻灯片中任何地方都零日历年份、在 390x844 移动端呈现清晰的幻灯片演示并支持滑动/点击控制、零控制台错误，以及零 <a href='./'> 链接。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下彻底验证：导航全部 10 张幻灯片（特别验证第 3 张幻灯片上的可交互 Season Arc、第 4 张幻灯片上的径向图表、第 6 张幻灯片上可点击的 Gift Wall 拆礼物，以及第 10 张幻灯片上的 Toast 爆发），切换全部 4 个主题，切换演示者模式，实时编辑组织名称/指标，测试 #gift= URL，并测试 PNG/WebM 导出模态框。

## 变量
- [ORG_NAME] — 公司或团队名称（默认：“Cedar & Co.”）。节日演示文稿中展示的品牌或团队
- [DECK_SUBTITLE] — 演示文稿封面副标题（默认：“A Season of Craft, Growth & Gratitude”）。不含年份的永恒封面副标题
- [HERO_METRIC] — 头条年度里程碑（默认：“240,000+”）。第 2 页的主视觉动画计数器
- [CLOSING_SENDER] — 结尾祝酒署名（默认：“Warmest Wishes · The Cedar & Co. Team”）。显示在第 10 页节日终章
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/christmas-year-in-review-deck-studio（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/christmas-year-in-review-deck-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
