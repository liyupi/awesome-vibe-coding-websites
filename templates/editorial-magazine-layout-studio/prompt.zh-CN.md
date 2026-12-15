> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 编辑杂志排版工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一座博物馆级的瑞士编辑印刷杂志与排版工作室，为 [BRAND]（'[ISSUE_TITLE]'、'[ISSUE_NUM]'，出版于 [CITY]）打造。风格仿若建筑书籍装帧师的光桌（温暖的画廊亚麻桌面包边、清晰的 1px 套准标记、档案级棉质纸张跨页、深碳墨色、朱红编辑强调色），核心是一块可交互的双页展开杂志跨页画布，展示 6 个完整可编辑跨页（01 封面与书脊、02 目录与刊头、03 带首字下沉与引文的核心文章、04 满版程序化半调/几何艺术与文章跨页、05 数据与索引账册、06 版权页与印刷规格）。用户可直接点击标题、导语、图注和引文进行实时编辑；切换基线网格、分栏参考线（6/8/12 栏）、边距/裁切/出血裁切标记和书脊阴影；切换每个跨页的版式构图（非对称分割、满版图版、3 栏瑞士文章、引文居中）；调整模块化字体比例、行距、字距，以及 4 种档案级纸张与油墨版本（Swiss Gallery White、Warm Newsprint Cream、Archival Charcoal、Terracotta Monograph）；查看实时排版遥测（每行字符数度量检查、油墨覆盖率 %、字数、阅读时间）；并导出清晰的多跨页 `@media print` PDF 小册子、2x 高 DPI 跨页 PNG，或 JSON 版式定义。

- 受众：编辑设计师、独立杂志出版人、创意总监、制作 lookbook 的品牌团队，以及排版爱好者。
- 目标：展示博物馆级的瑞士字体排印纪律与触感印刷工艺，同时提供真正实用的交互式跨页编辑器与可印刷导出工具。
- 基调：巴塞尔/苏黎世印刷专著式的尊贵感、外科手术般的字体排印精度、触感纸张与油墨的克制。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包 @fontsource/cormorant-garamond（400、500、600、700、400-italic）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/content.ts 中围绕建筑光线、材料声学和工业设计工艺的主题创建 6 个精心撰写、风格统一的编辑跨页（零 lorem ipsum，零日历日期——仅使用期号如 '[ISSUE_NUM]' 和页码 '01–12'）。
  - 在跨页内使用清晰的 Canvas2D/SVG 构图渲染程序化印刷级编辑艺术图版（包豪斯建筑几何、双色调点彩/半色调建筑阴影研究、声波网格和植物字体雕刻），自动适配所选的档案纸张与墨水配色。
  - 实现实时交互式跨页控件：检查器中的点击编辑文案字段（或内联编辑）、每跨页布局变体切换器（每跨页 3 种不同的编辑网格）、排版节奏滑块（显示缩放、正文字号 pt、行距比、栏间距 mm、首字下沉开关）、网格叠加开关（基线 8pt、6/8/12 栏、印刷裁切与出血标记、书脊阴影）、撤销/重做和 localStorage 持久化。
  - 实现真正的离线导出：(1) 高 DPI 2x Canvas2D 跨页渲染器，导出当前双页跨页的清晰 .png；(2) 专用 @media print 样式表，将所有 6 个跨页干净地渲染为每横向页面一个跨页，隐藏界面元素以便直接另存为 PDF；(3) JSON 期号保存/加载。
  - 遵循 prefers-reduced-motion，并保证在 1440x900 和 390x844 下零控制台错误或水平溢出。

## 变量
- [BRAND] — 出版物标题（默认："Folio Press"）。虚构的独立杂志或出版社名称
- [ISSUE_TITLE] — 期号主题标题（默认："Spatial Craft"）。所载期号的编辑主题
- [ISSUE_NUM] — 期号标签（默认："NO. 09"）。非日期型期号标记（不含日历日期）
- [CITY] — 出版城市（默认："Zurich"）。印在刊头（masthead）和版权页（colophon）上的城市
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/editorial-magazine-layout-studio 的小型 "Template by VibeFather" 链接（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块（section）作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/editorial-magazine-layout-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
