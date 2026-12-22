> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 团队入职手册演示文稿

请严格按照以下说明构建此网站。用你自己的内容替换 [VARIABLES]；其余部分保持不变。

## 简介
为 [BRAND] 打造的温暖 11 页 16:9 新人入职与文化演示文稿（主题：「[WELCOME_TITLE]」），由 [BUDDY_NAME]（[STUDIO_LOCATION]）引导。涵盖交互式「找谁问」通讯录、每周例行节奏日历、30/60/90 天成长里程碑、持久化于 localStorage 的交互式首周入职清单，并支持键盘与手势翻页、G 键总览网格、N 键演讲者备注与计时器、F 键全屏以及横向打印 PDF 样式。

- 受众：刚加入分布式工作室的新成员、人力与组织运营团队，以及欢迎新伙伴的创始人。
- 目标：借助可自主掌控节奏的翻页导航与可保存进度的清单，让新人的第一周从容、清晰、有章可循。
- 语调：温暖、有人情味、透明坦诚、令人安心且条理分明。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/fraunces (OFL), @fontsource/plus-jakarta-sans (OFL), @fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置说明：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/fraunces（600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）与 @fontsource/jetbrains-mono（400、500、600）。
  - 将第 08 页交互式首周入职清单的勾选状态持久化至 localStorage，刷新页面后已完成任务不丢失。
  - 支持 ArrowLeft/ArrowRight/Space/Home/End 键盘导航、触屏滑动翻页、G 键总览网格、N 键演讲者备注与计时器、F 键全屏以及 @media print 横向 PDF 打印排版。

## 变量
- [BRAND] — 工作室名称（默认：「炉边工作室」）。虚构远程优先工作室
- [WELCOME_TITLE] — 封面主标题（默认：「欢迎回家：与我们共度的前 90 天」）。温暖的入职封面大标题
- [BUDDY_NAME] — 入职引导人（默认：「林汉娜，组织与人才负责人」）。展示在封面的引导人署名
- [STUDIO_LOCATION] — 远程分布（默认：「远程优先 · 14 座城市」）。展示在封面徽章中
- [CORE_VALUE] — 文化准则（默认：「写下来，守护深度工作，先假设善意。」）。重点突出的团队运作信条
- [CREDIT] — 在页脚保留一个轻巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/team-onboarding-handbook-deck（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应重写每一处标题、段落、标签和图片描述——保持相同长度、语调与结构。布局、配色、字体与动效保持不变。
将所有文案、图片路径与链接统一存放在单个内容文件（例如 `src/content.ts`）中并按区块分键，以便日后无需改动组件即可替换内容。

## 设计规范
### 色彩
- 暖奶油纸（Warm Cream） `#FAF7F2` — 主幻灯片杂志纸感背景色
- 浓缩咖啡墨（Espresso Ink） `#1E1B18` — 大标题、深色视觉锚点卡与高对比度文字
- 鼠尾草绿（Sage Green） `#2F855A` — 勾选完成态、达成里程碑与主强调色
- 柔杏色（Soft Apricot） `#F6AD55` — 温暖高亮、例行活动标签与亮点徽章
- 暖灰褐（Warm Taupe） `#6B6259` — 辅助标签与注释文字

### 字体排版
- 温暖的杂志感幻灯片标题：Fraunces (OFL)，字重 600/700
- 易读的手册正文与界面元素：Plus Jakarta Sans (OFL)，字重 400/500/600/700
- 页码序号、任务清单与例会时刻：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：舒展的 16:9 宽屏构图，桌面端醒目的 52px 衬线大标题搭配温润深咖啡色 90 天预览锚点卡片。
- 圆角：幻灯片画布 20px、通讯录与清单卡片 14px、胶囊徽章 999px。
- 动效：顺滑的清单完成度环形进度与幻灯片切换过渡。
- 动效：尊重 prefers-reduced-motion；所有内容即刻可见。
- 图像风格：100% 代码绘制的温暖杂志风视觉元素：30/60/90 天里程碑弧形进度图、每周节奏日历网格、清单进度条及 Lucide 图标。

## 页面与区块
### [BRAND] — 团队入职手册（`index.html`）
1. **11 页交互式团队入职手册** — 第 01 页封面（「[WELCOME_TITLE]」、[BUDDY_NAME]、[STUDIO_LOCATION]，配深咖啡色 30/60/90 天就绪概览锚点卡）。第 02 页使命与我们为何存在。第 03 页四条运作原则（「[CORE_VALUE]」）。第 04 页交互式组织架构与「找谁问」通讯录（可点击筛选部门：产品、设计、工程、运营）。第 05 页核心工具栈与异步沟通规范。第 06 页每周节奏日历（周一启动会、周二设计评审、周四成果演示、周五静默专注日）。第 07 页 30 / 60 / 90 天入职里程碑（交互式阶段切换器）。第 08 页交互式首周入职清单（8 项可勾选任务，持久化至 localStorage 并配实时完成度进度条）。第 09 页福利、居家办公津贴与休假制度一览。第 10 页反馈机制与成长评审如何运作。第 11 页常用导航链接与你的前几场咖啡闲聊。
   布局：16:9 宽屏演示画布，配顶部状态栏、底部段式进度坞、G 键总览网格、N 键演讲者备注与计时器、F 键全屏以及横向打印 PDF 支持。

## 素材
- icon: 安装 lucide-react (ISC) 用于手册翻页导航、勾选标记、咖啡闲聊、日历与打印图标。
- font: 通过 @fontsource 包本地自托管 Fraunces、Plus Jakarta Sans 与 JetBrains Mono (OFL)。
- image: 所有里程碑示意图与进度指示器均由 SVG/CSS 清晰绘制。零外部照片。

## 禁忌事项
- 禁止出现真实公司名、SaaS 商标或 Logo、具体日历日期及真实员工照片。
- 禁止 CDN 脚本、Google Fonts 或 source map；务必设置 base: './'。
- 在宽度小于 768px 的移动端不显示键盘快捷键提示，改为提示「左右滑动翻页」。
- 在 1440x900 桌面端与 390x844 移动端均不得出现水平溢出。
- 除可选的 [CREDIT] 外，不得提及 VibeFather 或其他竞品。

---
— Prompt by VibeFather · https://vibefather.ai/t/team-onboarding-handbook-deck · CC BY-NC 4.0（非商业用途免费；商业用途需 VibeFather Pro 许可）· 移除申请：https://vibefather.ai/takedown
