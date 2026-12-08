> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Hydrogen Electric Seaplane Deck

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
一份 10 页 16:9 包豪斯航空风格氢电动支线水上飞机路演幻灯片，面向 [BRAND]（'[AIRCRAFT_SPEC]'、'[RAISE_BADGE]'、'[DOCK_METRIC]'）。包含一个交互式群岛跳岛航线与航程 SVG 探索器、一张正交双浮筒推进系统示意图，以及一个实时每座英里直接运营成本建模器。

- 受众：气候航空风投、区域岛屿通勤航空公司、沿海酒店船队，以及港口基础设施基金。
- 目标：证明为何零跑道氢电动水上飞机能以比渡轮快 5 倍的速度连接拥堵的岛屿群岛，且运营成本比老旧的 Jet-A 涡桨飞机低 44%。
- 基调：包豪斯航空精度——利落的机身雪花石膏色、信号安全橘色点缀、钴蓝海图，以及严谨的技术比例。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 将桌面端 1440x900 视口干净地锁定为严格零溢出的 16:9 舞台，支持 Left/Right/Space/Home/End 键、幻灯片概览网格（'G'）、演讲者备注（'N'），并在 390x844 移动端上实现干净的垂直幻灯片堆叠。

## 变量
- [BRAND] — 水上飞机公司名称（默认：“Skagerrak Aero”）。虚构的区域性零排放水上飞机品牌
- [BRAND_SLUG] — 小写域名标识（默认：“skagerrakaero”）。用于航空合作伙伴邮件
- [AIRCRAFT_SPEC] — 座位数、航程与排放遥测（默认：“19-Seat Hydro-Electric · 720 km Range · Water Vapor Only”）。封面飞机规格行
- [RAISE_BADGE] — 投资轮次徽章（默认：“Series A Mobility Brief · $38M”）。不含年份的页眉徽章
- [DOCK_METRIC] — 港口周转与成本优势（默认：“10-Min Floating Dock Turnaround · 62 dBA Takeoff”）。核心运营优势
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/hydrogen-electric-seaplane-deck（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/hydrogen-electric-seaplane-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
