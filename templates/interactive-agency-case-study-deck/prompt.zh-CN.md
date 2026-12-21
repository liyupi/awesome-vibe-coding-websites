> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 互动机构案例研究演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
打造一份媲美 Pentagram 与 Linear 水准的 **10 页交互式机构作品集案例研究演示文稿**，展示 '[AGENCY_NAME] × [CLIENT_NAME]'，核心成果标题为 '[IMPACT_METRIC]'，结尾联系信息为 '[PITCH_CONTACT]'。默认采用清爽的 **瑞士暖石（Swiss Warm Stone）** 配色（`#F5F3EE` 档案纸画布、`#111315` 黑曜石瑞士墨色、`#E54826` 瑞士信号朱红红线与强调色、`#1D4ED8` 精密蓝图钴蓝、`#EAE6DD` 网格细线卡片），并可即时切换至 `Obsidian Studio`、`Klein Blue Grid` 和 `Forest Ink`，架构 24+ 个模块化 TypeScript 文件：(1) **10 页手工打造的交互式幻灯片（零通用项目符号列表！）** — 幻灯片 01 巨石式编辑封面（`[AGENCY_NAME] × [CLIENT_NAME]`、`[IMPACT_METRIC]` 主视觉胶囊标签），幻灯片 02 问题审计与 UX 摩擦热力图，幻灯片 03 **可拖拽的前后 UI 重设计幕帘滑块**（实时对比旧版杂乱结账页与简洁重设计界面！），幻灯片 04 交互式信息架构流程图，幻灯片 05 **可切换的 Figma 风格间距与栅格红线检查器**（点击 `Show Redlines` 在实时组件卡片上显示 `8px / 16px / 24px` 朱红像素规格！），幻灯片 06 实时字体比例与 WCAG 对比度令牌测试器，幻灯片 07 **实时弹簧动效曲线游乐场**（调整刚度/阻尼并观看真实 UI 卡片弹跳！），幻灯片 08 动画化影响指标与转化漏斗 SVG 增量图表（`[IMPACT_METRIC]`），幻灯片 09 四阶段冲刺交付时间线与客户引言，幻灯片 10 让我们一起构建联系与范围 CTA（`[PITCH_CONTACT]`）；(2) **Keynote Studio 页眉、10 页胶片条与演示者模式** — 键盘导航（`←/→/Space`）、实时 **编辑案例研究抽屉**，以及 **全屏演示者模式**，配备平滑发光的激光笔轨迹与演示计时器；(3) **细微触感点击 Web Audio**；以及 (4) **实时 `#gift=` 可分享客户提案 URL、2 倍当前幻灯片 PNG 与 20 秒自动化演示文稿亮点 `.webm` 短片导出**！

- 受众：设计机构、自由产品设计师、创意技术专家，以及向企业客户提案的工作室。
- 目标：让机构发送一份活的、交互式网页案例研究，使潜在客户真正拖拽前后滑块、切换红线并测试动效曲线。
- 基调：瑞士编辑权威感：锐利的字体网格、朱红红线工艺、清晰的数据叙事，以及毫不费力的自信。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/instrument-serif（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/instrument-serif（400、400-italic）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/deck/（caseStudyTypes.ts、defaultCaseStudy.ts 零年份丰富作品集数据、studioThemes.ts 4 套完整编辑调色板、LaserTrailOverlay.tsx 用于演示模式的平滑指针激光）、src/slides/（Slide01Cover.tsx、Slide02AuditMatrix.tsx、Slide03BeforeAfterSlider.tsx 可拖拽 UI 幕布！、Slide04FlowArchitecture.tsx、Slide05RedlineInspector.tsx 可切换间距红线标注！、Slide06TypeAndColorLab.tsx、Slide07MotionCurveLab.tsx 实时弹簧演示！、Slide08ImpactMetrics.tsx、Slide09DeliveryAndQuote.tsx、Slide10ContactCta.tsx）、src/audio/（deckClickAudio.ts 清脆的机械幻灯片点击音与切换滴答声 + MediaStreamDestination）、src/store/（studyStore.ts 含 #gift= 编码/解码）、src/exporters/（exportStudyDeck.ts 2x Canvas 渲染的幻灯片 PNG + 20s 幻灯片集锦 WebM）和 src/components/（StudioTopbar.tsx、SlideCanvasStage.tsx、FilmstripBar.tsx、EditStudyDrawer.tsx、ExportModal.tsx）中架构 24+ 个模块化 TypeScript 文件。
  - 立即打开幻灯片 01（'[AGENCY_NAME] × [CLIENT_NAME]'），采用清爽的 'Swiss Warm Stone' 主题，下方显示干净的 10 张幻灯片缩略图胶片条，以及醒目的 `Next Slide →` 和 `Present Mode` 控件。
  - 确保全部 10 张幻灯片中零日历年份、清脆的 390x844 移动端适配、零控制台错误，以及零个 <a href='./'> 链接。

## 变量
- [AGENCY_NAME] — 设计工作室名称（默认："Kova Studio"）。虚构的产品设计与工程代理机构
- [CLIENT_NAME] — 重点客户名称（默认："Meridian Pay"）。在作品集案例研究中展示的客户
- [IMPACT_METRIC] — 头条成果数据（默认："+58% Conversion Lift"）。在第 1 页和第 8 页重点展示的旗舰成果
- [PITCH_CONTACT] — 代理机构联系邮箱（默认："studio@kova.example"）。显示在第 10 页结尾的行动号召中
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/interactive-agency-case-study-deck（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/interactive-agency-case-study-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
