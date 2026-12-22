> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 互动式机构案例研究演示文稿

请严格按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
打造一套媲美 Pentagram 与 Linear 水准的 **10 页互动式设计机构案例研究演示文稿**，呈现「[AGENCY_NAME] × [CLIENT_NAME]」，突出核心业务战果「[IMPACT_METRIC]」与结语联系方式「[PITCH_CONTACT]」。默认采用利落的 **瑞士暖石白**（`#F5F3EE` 档案纸画布、`#111315` 黑曜瑞士墨、`#E54826` 瑞士信号朱红标注线与强调色、`#1D4ED8` 精密蓝图钴蓝、`#EAE6DD` 网格细线卡片），并支持一键切换至 `黑曜石工作室`、`克莱因蓝网格` 与 `深林墨韵` 主题。构建 24 个以上模块化 TypeScript 文件：(1) **10 页匠心打造的交互式幻灯片（杜绝千篇一律的要点列表！）** — 第 01 页 纪念碑式杂志封面（`[AGENCY_NAME] × [CLIENT_NAME]`、`[IMPACT_METRIC]` 主视觉徽章）、第 02 页 问题审计与体验摩擦热力图、第 03 页 **可拖拽 UI 改版前后对比卷帘滑块**（实时对比旧版杂乱结账页与焕新极简界面！）、第 04 页 交互式信息架构流程图、第 05 页 **可开关 Figma 风格间距与分栏红线检查器**（点击「显示红线」即可在实时组件卡片上浮现 `8px / 16px / 24px` 朱红像素标注！）、第 06 页 实时字阶比例与 WCAG 对比度令牌测试仪、第 07 页 **实时弹簧物理动效曲线实验场**（调节刚度/阻尼并实时观察真实 UI 卡片弹跳！）、第 08 页 动态业务影响指标与转化漏斗 SVG 增量图表（`[IMPACT_METRIC]`）、第 09 页 四阶段冲刺交付时间线与客户证言、第 10 页 「携手共创」联系与合作范围行动页（`[PITCH_CONTACT]`）；(2) **Keynote 演播室顶栏、10 页胶片缩略图条与演讲模式** — 键盘翻页（`←/→/Space`）、实时 **编辑案例抽屉**，以及自带平滑发光激光笔拖尾与提案计时器的 **全屏演讲模式**；(3) **细腻触感机械按键 Web Audio 音效**；以及 (4) **实时 `#gift=` 可分享客户提案链接、2x 当前页 PNG 与 20s 自动轮播精华 `.webm` 短片导出**！

- 目标受众：品牌与产品设计机构、独立产品设计师、创意技术专家以及面向企业级客户提案的工作室。
- 核心目标：让设计机构向潜在客户发送一份“活的”交互式网页案例集，客户可以亲手拖动改版前后对比帘、开启红线标注并测试弹簧动效曲线。
- 整体调性：瑞士编辑权威感：锐利排版网格、朱红标注工艺、清晰数据叙事与从容自信。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字体 @fontsource/instrument-serif (400, 400-italic)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 及 @fontsource/jetbrains-mono (400, 500)。
  - 规划 24 个以上模块化 TypeScript 文件，分布在 src/deck/（caseStudyTypes.ts、defaultCaseStudy.ts 零年份丰富案例数据、studioThemes.ts 4 套完整编辑配色、LaserTrailOverlay.tsx 演讲模式平滑指针激光拖尾）、src/slides/（Slide01Cover.tsx、Slide02AuditMatrix.tsx、Slide03BeforeAfterSlider.tsx 可拖拽 UI 对比帘！、Slide04FlowArchitecture.tsx、Slide05RedlineInspector.tsx 可开关间距红线！、Slide06TypeAndColorLab.tsx、Slide07MotionCurveLab.tsx 实时弹簧演示！、Slide08ImpactMetrics.tsx、Slide09DeliveryAndQuote.tsx、Slide10ContactCta.tsx）、src/audio/（deckClickAudio.ts 清脆机械翻页咔嗒与切换滴答声 + MediaStreamDestination）、src/store/（studyStore.ts 含 #gift= 编解码）、src/exporters/（exportStudyDeck.ts 2x Canvas 渲染单页 PNG + 20s 提案精华 WebM）及 src/components/（StudioTopbar.tsx、SlideCanvasStage.tsx、FilmstripBar.tsx、EditStudyDrawer.tsx、ExportModal.tsx）。
  - 打开即默认定格在利落「瑞士暖石白」主题的第 01 页（「[AGENCY_NAME] × [CLIENT_NAME]」），下方呈现整洁的 10 页缩略图胶片条以及醒目的「下一页 →」与「演讲模式」控件。
  - 确保全部 10 页幻灯片中零日历年份、390x844 移动端清晰适配、零控制台报错，且杜绝任何 <a href='./'> 链接。

## 变量
- [AGENCY_NAME] — 设计工作室名称（默认：「科瓦工作室」）。虚构产品设计与工程机构
- [CLIENT_NAME] — 展示客户品牌名（默认：「子午支付」）。作品集案例研究中展示的客户
- [IMPACT_METRIC] — 核心成果指标（默认：「+58% 转化率提升」）。第 1 页与第 8 页重点呈现的旗舰战果
- [PITCH_CONTACT] — 机构商务联系邮箱（默认：「studio@kova.example」）。展示于第 10 页收尾行动号召
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/interactive-agency-case-study-deck 的小号「Template by VibeFather」链接（默认：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、调性和结构改写每一处标题、段落、标签与画面文案。布局、色彩、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/interactive-agency-case-study-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
