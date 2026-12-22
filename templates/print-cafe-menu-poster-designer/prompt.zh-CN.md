> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 咖啡馆菜单海报设计器

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余部分保持不变。

## 简介
一款轻松愉悦且高实用性的可打印菜单与吧台海报设计工作室 [BRAND]（默认门店：[DEFAULT_VENUE]）。在 1440x900 首屏即刻呈现分屏排版工作台：（1）吸顶 56px 顶部印刷工作室工具栏，包含菜单卡徽标与 [BRAND]、5 个编辑风主题切换胶囊按钮（极简小酒馆 / 复古美式餐厅 / 瑞士风咖啡馆 / 植物茶舍 / 暗调鸡尾酒单——每个主题均大幅切换字体、边框纹饰、分栏结构与纸墨配色！）、版式切换（A4 竖版 / 4:5 吧台立牌）、「导出 2x PNG」按钮（通过纯净无污染的离屏 HTML5 Canvas/SVG 序列化调用内置字体真实渲染当前菜单，并下载高清 PNG）、「打印 / 保存 A4 PDF」按钮（调用 `window.print()` 并配合专用 `@media print` 隐藏全部编辑器界面，仅精准输出满版菜单纸页）以及「已存菜单 (N)」`localStorage` 抽屉；（2）左侧实时菜单编辑栏（桌面端 420px，390px 移动端切换为编辑/预览双标签），预置逼真的虚构菜单分区（意式与手冲咖啡、晨间维也纳酥点、当季轻食餐盘），支持编辑门店名称（[DEFAULT_VENUE]）、副标题/街区信息（[VENUE_LOCATION]）、营业时间、货币符号（`$`、`€`、`£`、`¥`），自由增删改排序分区与菜品、输入价格与简短风味说明，以及点击切换饮食标签徽章（`V`、`VG`、`GF`、`招牌推荐`）；（3）右侧实时等比 A4 / 吧台立牌打印预览画布，置身静谧的制图垫板之上，呈现实时排版框线与纯 CSS/SVG 绘制的细腻纸张肌理；（4）已存菜单抽屉，预置 3 套风格迥异的示例方案（晨间意式浓缩吧、夜间自然酒与小食、京都抹茶与和果子吧台），并完整持久化至 `localStorage`。

- 受众：独立咖啡馆、手工烘焙坊、鸡尾酒吧、快闪晚宴主理人及餐饮视觉设计师，无需 Adobe InDesign 即可快速制作可印刷菜单。
- 目标：提供一款操作零门槛、杂志级质感的印刷菜单生成器，内置 5 套辨识度极高的编辑风模板及真正的离线 A4 PDF 与高 DPI PNG 导出能力。
- 调性：富有触感、匠心手作、排版考究、即开即用——把版画印制工艺浓缩进浏览器中的顺滑体验。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/playfair-display (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中导入 `@fontsource/playfair-display`（500、600、700）、`@fontsource/space-grotesk`（500、600、700）、`@fontsource/dm-sans`（400、500、600）与 `@fontsource/ibm-plex-mono`（400、500）。
  - 实现 `src/lib/exportMenuPng.ts`，直接通过 HTML5 Canvas 2D 与本地打包字体将当前激活的菜单干净地渲染为高 DPI PNG（零画布污染、零外部资源依赖）。
  - 在 `src/index.css` 中编写专用 `@media print` 样式（`@page { size: A4 portrait; margin: 0; }`），打印时彻底隐藏编辑侧边栏与顶部工具栏，确保「打印 / 保存 PDF」精准输出排版无误的菜单单页。
  - 将 5 套编辑风菜单样式与 3 套示例门店菜单集中存放于 `src/content.ts`；用户自定义菜单持久化至 `localStorage`。

## 变量
- [BRAND] — 菜单设计工作室名称（默认：「印刻菜单」）。虚构的可打印菜单设计工作室名称
- [DEFAULT_VENUE] — 默认示例咖啡馆名称（默认：「向阳烘焙坊」）。虚构的示例咖啡馆/烘焙坊名称
- [VENUE_LOCATION] — 默认示例街区与营业时间（默认：「梧桐里南巷 · 每日 07:30-18:00」）。虚构的街区与营业时间条
- [DEFAULT_CURRENCY] — 默认菜单货币符号（默认：「¥」）。菜单价格前的货币前缀
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/print-cafe-menu-poster-designer（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步重写所有标题、段落、标签与配图，保持相同的篇幅、语气与结构。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单个内容文件中（例如 `src/content.ts`），按区块键名索引，方便日后直接替换内容而无需改动组件代码。

## 设计规范
### 配色
- 制图垫板灰 `#E8E5DE` — 外围印刷制图垫板底色，衬托利落的 A4 菜单纸页
- 小酒馆奶油纸 `#FBF8F1` — 默认极简小酒馆菜单纸面背景
- 浓缩活版墨黑 `#1C1816` — 主菜单文字排版与精致双细线边框
- 复古餐馆朱红 `#C83E2B` — 复古美式餐厅装饰条纹与「招牌推荐」徽章
- 植物抹茶深绿 `#2E4A36` — 植物茶舍主题油墨色与纯素标签
- 鸡尾酒午夜蓝 `#121720` — 暗调鸡尾酒单的戏剧感夜间底色，搭配黄铜色文字

### 字体排版
- 极简小酒馆、植物茶舍与暗调鸡尾酒单的编辑风衬线报头：Playfair Display (OFL)，字重 500/600/700
- 瑞士风咖啡馆与复古美式餐厅主题的粗体几何标题：Space Grotesk (OFL)，字重 500/600/700
- 菜品风味描述与编辑栏控件文案：DM Sans (OFL)，字重 400/500/600
- 点状价格引导线、等宽菜单价格与饮食标签：IBM Plex Mono (OFL)，字重 400/500

### 布局与动效
- 间距：1440x900 首屏即呈现分屏印刷工作室（左侧 420px 实时表单编辑器，右侧居中缩放的 A4 印刷海报）；390x844 移动端提供编辑/预览双标签切换。
- 圆角：利落的 6px 工作室控件包裹锐利真实的 0px-2px 印刷纸页边缘。
- 动效：5 套菜单设计方案之间即时实时切换，辅以克制的保存/导出轻提示，并遵循 `prefers-reduced-motion`。
- 图像风格：纯排版印刷美学，搭配代码绘制的 SVG 植物花卉边角纹饰、复古餐厅星爆徽章、瑞士细线网格及鸡尾酒杯线条徽标。

## 页面与区块
### [BRAND] — 咖啡馆菜单与海报印刷设计器（`index.html`）
1. **顶部印刷工作室工具栏（打印时隐藏）** — 菜单徽标与 [BRAND]、5 个主题切换按钮（极简小酒馆 / 复古餐厅 / 瑞士咖啡 / 植物茶舍 / 暗调酒单）、版式切换（A4 竖版 / 吧台立牌）、「导出 2x PNG」按钮、「打印 A4 PDF」按钮及「已存菜单」抽屉触发器。
   布局：吸顶 56px 工具栏，在 `@media print` 下完全隐藏。
   动效：干脆利落的即时主题切换。
2. **分屏菜单编辑器与实时 A4 印刷画板** — 左侧 420px 编辑器：门店名称（[DEFAULT_VENUE]）、街区/营业时间（[VENUE_LOCATION]）、货币符号（[DEFAULT_CURRENCY]），支持新增/编辑/删除菜单分区与菜品，并可点选饮食徽章（V、VG、GF、招牌）。右侧居中展示实时 A4 / 吧台立牌菜单纸页，装饰边框、点状价格引导线与编辑风排版随每次按键实时刷新。
   布局：桌面端全视口分屏工作区；390x844 移动端提供清晰的编辑/预览切换。
   动效：实时排版与版面重排。
3. **已存示例菜单抽屉** — 基于 `localStorage` 的侧滑预设抽屉，预置 3 套完整门店菜单（「向阳烘焙坊」晨间咖啡、「丝绒酒馆」自然酒与鸡尾酒、「木漏日茶室」抹茶与和果子），支持加载 / 保存当前 / 删除操作（严禁出现具体日历年份）。
   布局：380px 侧滑抽屉，在 `@media print` 下隐藏。
   动效：顺滑的抽屉滑入滑出过渡。

## 素材
- image：纯代码绘制（SVG & Canvas）：定制装饰性 SVG 边角边框、植物线条纹章、复古餐厅报头及高 DPI Canvas PNG 导出引擎。
- icon：`lucide-react` (ISC)，用于 utensils、printer、download、plus、trash-2、folder、sparkles、check、arrow-up、arrow-down 与 x 图标。
- font：通过 `@fontsource/playfair-display`、`@fontsource/space-grotesk`、`@fontsource/dm-sans` 与 `@fontsource/ibm-plex-mono` 本地自托管（均为 OFL-1.1）。

## 禁忌事项
- 严禁提及真实咖啡连锁品牌、餐厅或设计工具（例如 Starbucks、Blue Bottle、Canva、InDesign、Balthazar）。
- 严禁在示例菜单或页脚的任何位置展示具体日历年份。
- 严禁在 HTML5 Canvas PNG 导出中引入会导致画布污染的外部图片——所有纹饰与字体均须纯净离线绘制。
- 严禁在页面任何位置渲染「Template by VibeFather」或任何 VibeFather 水印。
- 严禁使用 `href='./'` 这类裸目录链接——所有站内链接必须为 `#section` 或 `./index.html`。

---
— Prompt by VibeFather · https://vibefather.ai/t/print-cafe-menu-poster-designer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
