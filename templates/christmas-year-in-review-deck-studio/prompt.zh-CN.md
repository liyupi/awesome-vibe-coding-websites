> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 圣诞年度回顾演示文稿工作室

请严格按照以下说明构建本网站。请将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为「[ORG_NAME]」打造杂志级、高转化率的 **10 页交互式圣诞年度回顾与节日致谢演示文稿工作室**，封面副标题为「[DECK_SUBTITLE]」，聚焦年度旗舰里程碑「[HERO_METRIC]」，落款署名为「[CLOSING_SENDER]」。默认采用惊艳的编辑风**北欧松林与奶油白**美学（`#F5F0E6` 温润奶油白幻灯片画布、`#153428` 深邃北欧常青松首屏页、`#9E2130` 节日蔓越莓红强调色、`#C89B3C` 拉丝复古金数据高亮、`#1C2522` 利落编辑墨色），并支持一键切换至 `午夜香槟`、`天鹅绒蔓越莓` 与 `霜雪极简` 主题。全站基于 24 个以上模块化 TypeScript 文件构建：（1）**10 页精雕交互式幻灯片（杜绝千篇一律的要点列表！）**——第 1 页首屏封面（`[ORG_NAME]`、`[DECK_SUBTITLE]`、动态金星徽章与飘雪）、第 2 页动态 4 项核心 KPI 展示（`[HERO_METRIC]` + 3 组弹簧动画计数器）、第 3 页交互式四季旅程弧线（点击春/夏/秋/冬节点查看里程碑卡片！）、第 4 页带悬停提示的交互式径向/环形影响力与区域触达 SVG 可视化图表、第 5 页年度三大产品/工艺发布 Bento 展板、第 6 页**可点击团队致谢礼盒墙**（6 只包装精美的节日礼盒——点击解开丝带并绽放微彩纸，揭晓真挚的团队与客户感谢信！）、第 7 页社区之声引语轮播、第 8 页工艺与愉悦度条形指标拆解、第 9 页展望新程 · 下一季愿景支柱、第 10 页温暖节日祝酒辞与交互式雪花绽放署名卡（`[CLOSING_SENDER]`）；（2）**Keynote 级工作室框架、底部缩略图胶片条与全屏演讲模式**——支持 10 页缩略图胶片条快速跳转、键盘 `←/→/Space` 翻页、实时**编辑文稿内容抽屉**（实时修改 `[ORG_NAME]`、副标题、核心 KPI、礼盒感谢语与结尾祝酒署名！）、隐藏工作台外框并附带发光金色**激光笔轨迹**的**演讲模式**，以及可开关的柔和飘雪叠加层；（3）**程序化冬日钟琴与翻页滑音 Web Audio**——轻柔木琴/钢片琴切页音效、礼盒拆封丝带清音与终章祝酒和弦；（4）**实时 `#gift=` 交互文稿分享链接、2 倍高清幻灯片 PNG 导出与 20 秒自动播放精华 `.webm` 演示短片导出器**！

- 目标受众：创始人、SaaS 团队、设计机构、专栏通讯作者与内容创作者，面向客户、投资人或团队成员呈现令人难忘的节日年度回顾。
- 核心目标：证明网页版演示文稿可以比静态 PPT 更具生命力、愉悦感与高级质感——将真实的交互数据叙事与节日温暖完美融合。
- 语气风格：编辑级主题演讲格调：利落的衬线大标题、宽裕的建筑感留白、细腻的金松配色图表以及真挚动人的致谢氛围。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字体 @fontsource/fraunces (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 架构 24 个以上模块化 TypeScript 文件，分布于 src/deck/（deckTypes.ts、defaultDeckData.ts 为全部 10 页提供丰富且零年份的节日回顾数据、deckThemes.ts 内置 4 套完整编辑风配色方案、AmbientSnowCanvas.tsx 可开关的柔和飘雪图层、LaserPointerCanvas.tsx 演讲模式下的流畅金色激光笔轨迹）、src/slides/（Slide01Cover.tsx、Slide02KpiGrid.tsx、Slide03SeasonArc.tsx、Slide04ImpactChart.tsx、Slide05HighlightsBento.tsx、Slide06GratitudeGiftWall.tsx 可拆封交互礼盒墙！、Slide07VoicesCarousel.tsx、Slide08DelightMetrics.tsx、Slide09NextSeason.tsx、Slide10HolidayToast.tsx）、src/audio/（deckAudio.ts 基于 Web Audio 的轻柔钢片琴切页音、礼盒拆封弹音与终章祝酒星光和弦 + MediaStreamDestination）、src/store/（deckStore.ts 支持 #gift= 可分享状态）、src/exporters/（exportDeckMedia.ts 2x Canvas 渲染幻灯片 PNG + 20 秒自动推进演示精华 WebM）与 src/components/（DeckHeader.tsx、SlideStage.tsx、SlideFilmstrip.tsx、DeckEditorDrawer.tsx、ExportModal.tsx）。
  - 打开页面即直接停留在日光温润的「北欧松林与奶油白」主题第 1 页（「[ORG_NAME] · 节日年度回顾」），配有清晰的 1/10 页码徽章、整洁的缩略图胶片条、醒目的 `下一页 →` 与 `演讲模式` 操作按钮以及柔和环境飘雪。
  - 确保全部 10 页任何位置均不出现日历年份；在 390x844 移动端提供支持滑动/点击切换的利落演示体验，零控制台报错，且不使用任何 <a href='./'> 链接。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 全面验证：遍历全部 10 页（重点验证第 3 页交互四季弧线、第 4 页径向图表、第 6 页可点击礼盒墙拆封与第 10 页祝酒雪花绽放）、切换全部 4 套主题、进入演讲模式、实时编辑机构名与核心指标、测试 #gift= 分享链接以及 PNG/WebM 导出弹窗。

## 变量
- [ORG_NAME] — 公司或团队名称（默认：「雪松工坊」）。展示于节日回顾文稿中的品牌或团队名称
- [DECK_SUBTITLE] — 封面副标题（默认：「匠心、成长与感恩的一季」）。不含日历年份的常青封面副标题
- [HERO_METRIC] — 年度核心里程碑数字（默认：「240,000+」）。第 2 页首屏动态滚动核心指标
- [CLOSING_SENDER] — 结尾祝酒落款署名（默认：「致以最诚挚的祝愿 · 雪松工坊全体成员」）。显示于第 10 页节日终章卡片
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/christmas-year-in-review-deck-studio 的小号「Template by VibeFather」链接（默认：是；删除本行即可移除）

「页面与区块」下的文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一条标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将全部文案、图片路径与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/christmas-year-in-review-deck-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
