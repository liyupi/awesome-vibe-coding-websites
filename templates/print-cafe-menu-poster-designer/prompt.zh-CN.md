> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 印刷咖啡馆菜单海报设计器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个为 [BRAND]（[DEFAULT_VENUE]）打造的愉悦、高实用性的可打印菜单与柜台海报设计工作室。在 1440x900 分辨率下首屏即打开为分屏布局工作室：(1) 粘性 56px 顶部打印工作室栏，含菜单卡片徽标 + [BRAND]、5 个编辑主题切换胶囊按钮（Minimalist Bistro / Retro Diner / Swiss Cafe / Botanical Tea House / Dark Cocktail List——每个都会大幅改变字体排印、边框装饰、分栏布局和墨色/纸张配色！）、格式切换（A4 竖版 / 柜台帐篷卡 4:5）、'Export 2x PNG' 按钮（通过纯无污染离屏 HTML5 Canvas/SVG 序列化并捆绑字体，真实渲染实时菜单并下载清晰 PNG）、'Print / Save A4 PDF' 按钮（`window.print()` 配合专用 @media print 隐藏所有编辑器界面元素，仅打印清晰的全出血菜单页），以及 'Saved Menus (N)' localStorage 抽屉；(2) 左侧实时菜单编辑器栏（桌面端 420px，390px 移动端为 Edit/Preview 标签页），预填充真实感的虚构菜单分区（Espresso & Filter、Morning Viennoiserie、Seasonal Plates），可编辑 Venue Name（[DEFAULT_VENUE]）、Subtitle/Neighborhood（[VENUE_LOCATION]）、Opening Hours、货币符号（`$`、`€`、`£`、`¥`）、添加/编辑/重排/删除分区与条目、价格输入、简短描述，以及可点击的 Dietary Badge 开关（`V`、`VG`、`GF`、`House Fav`）；(3) 右侧实时按比例的 A4 / 柜台卡片打印预览画布，周围环绕安静的绘图垫，带有实时字体排印取景和纯由 CSS/SVG 绘制的细微纸张纹理；(4) Saved Menus 抽屉预置 3 个不同的起始概念（Morning Espresso Bar、Evening Natural Wine & Small Plates、Kyoto Matcha & Pastry Counter），干净地持久化在 localStorage 中。

- 受众：独立咖啡店、手工烘焙坊、鸡尾酒吧、快闪晚餐俱乐部，以及需要即时可打印菜单而无需 Adobe InDesign 的餐饮设计师。
- 目标：交付轻松、杂志品质的打印菜单生成器，具备 5 种鲜明编辑风格和真正的离线 A4 PDF + 高 DPI PNG 导出。
- 基调：触感、手工艺、字体排印丰富、即时实用——版画匠人的手艺在浏览器中轻松实现。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/playfair-display（OFL-1.1）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/ibm-plex-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/playfair-display（500、600、700）、@fontsource/space-grotesk（500、600、700）、@fontsource/dm-sans（400、500、600）和 @fontsource/ibm-plex-mono（400、500）。
  - 实现 src/lib/exportMenuPng.ts，使用打包字体通过 HTML5 Canvas 2D 将当前菜单清晰渲染为高 DPI PNG（零污染、零外部资源）。
  - 在 src/index.css 中编写专用的 @media print CSS（@page { size: A4 portrait; margin: 0; }），隐藏编辑器侧边栏和顶部栏，使打印 / 保存 PDF 能清晰输出完全符合样式的菜单页。
  - 将 5 种编辑风格菜单和 3 个入门场地菜单集中到 src/content.ts 中；将用户菜单持久化到 localStorage。

## 变量
- [BRAND] — 菜单设计师工作室名称（默认："CartePress"）。虚构的可打印菜单工作室名称
- [DEFAULT_VENUE] — 默认示例咖啡馆名称（默认："Boulangerie Soleil"）。虚构的示例咖啡馆/面包店名称
- [VENUE_LOCATION] — 默认示例街区（默认："Canal Saint-Martin · Daily 07:30-18:00"）。虚构的街区和营业时间条
- [DEFAULT_CURRENCY] — 默认菜单货币符号（默认："€"）。菜单价格前的货币前缀
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/print-cafe-menu-poster-designer（默认：是；删除此行即可移除）

Pages & Sections 下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后可以在不触碰组件的情况下替换内容。

## 设计
### 颜色
- 工作室制图石板灰（Studio Drafting Slate）`#E8E5DE` — 外层印刷垫背景，衬托清晰的 A4 菜单纸
- 小酒馆奶油纸色（Bistro Cream Paper）`#FBF8F1` — 默认极简小酒馆菜单纸背景
- 浓缩咖啡活版印刷墨色（Espresso Letterpress Ink）`#1C1816` — 主菜单字体与清晰的双细线边框
- 餐馆朱砂红（Diner Vermilion Red）`#C83E2B` — 复古餐馆点缀条纹与招牌推荐徽章
- 植物抹茶森林绿（Botanical Matcha Forest）`#2E4A36` — 植物茶室主题墨色与纯素徽章
- 鸡尾酒午夜藏青（Cocktail Midnight Navy）`#121720` — 深色鸡尾酒单戏剧化晚宴菜单背景，配黄铜色文字

### 字体排印
- 小酒馆、植物与鸡尾酒菜单的编辑风衬线报头：Playfair Display（OFL），字重 500/600/700
- 瑞士咖啡馆与复古餐馆主题的粗体几何标题：Space Grotesk（OFL），字重 500/600/700
- 菜单项描述与编辑器侧栏控件：DM Sans（OFL），字重 400/500/600
- 点状价格引导线、等宽菜单价格与饮食标签：IBM Plex Mono（OFL），字重 400/500

### 布局与动效
- 间距：首屏为 1440x900 下的分屏印刷工作室（左侧 420px 实时表单编辑器，右侧居中缩放 A4 印刷海报）；390x844 移动端为编辑/预览标签切换器。
- 圆角：印刷纸边缘为锐利的 0px-2px 真实感，置于清晰的 6px 工作室控件内。
- 动效：全部 5 种菜单设计即时实时主题变换，细微的保存/导出提示，遵循 prefers-reduced-motion。
- 图像：纯字体排印印刷设计，配以代码绘制的 SVG 植物角饰、餐馆星芒徽章、瑞士细线网格与鸡尾酒杯线条徽标。

## 页面与区块
### [BRAND] — 印刷咖啡馆菜单与海报设计器（`index.html`）
1. **顶部印刷工作室栏（打印时隐藏）** — 菜单徽标 + [BRAND]、5 个主题切换按钮（极简小酒馆（Minimalist Bistro）/ 复古餐车（Retro Diner）/ 瑞士咖啡馆（Swiss Cafe）/ 植物茶室（Botanical Tea）/ 暗色鸡尾酒（Dark Cocktail））、格式切换（A4 竖版（A4 Portrait）/ 柜台卡片（Counter Card））、'Export 2x PNG' 按钮、'Print A4 PDF' 按钮，以及 'Saved Menus' 抽屉触发器。
   布局：粘性 56px 栏，在 @media print 中完全隐藏。
   动效：清晰即时的主题过渡。
2. **分屏菜单编辑器与实时 A4 印刷画板** — 左侧 420px 编辑器：场所名称（[DEFAULT_VENUE]）、位置/营业时间（[VENUE_LOCATION]）、货币（[DEFAULT_CURRENCY]）、添加/编辑/删除区块和菜单项，并带有饮食标签（V、VG、GF、Fav）。右侧居中的实时 A4/柜台卡片菜单表渲染装饰性边框、点状价格引导线和编辑排版，每次按键时即时更新。
   布局：全视口桌面分屏工作区；在 390x844 移动端上提供简洁的编辑/预览切换。
   动效：实时排版与布局重排。
3. **已保存的入门菜单抽屉** — 滑出式 localStorage 预设抽屉，预加载 3 个完整场所菜单（Boulangerie Soleil Morning Cafe、Bar Velours Natural Wine & Cocktails、Komorebi Matcha & Wagashi），带有加载 / 保存当前 / 删除操作（零日历年）。
   布局：380px 抽屉，在 @media print 中隐藏。
   动效：平滑抽屉滑动。

## 资源
- 图像：用代码绘制（SVG 与 Canvas）：定制的装饰性 SVG 角框、植物线条标记、复古餐馆标题，以及高 DPI Canvas PNG 导出器。
- 图标：lucide-react（ISC），用于 utensils、printer、download、plus、trash-2、folder、sparkles、check、arrow-up、arrow-down 和 x。
- 字体：通过 @fontsource/playfair-display、@fontsource/space-grotesk、@fontsource/dm-sans 和 @fontsource/ibm-plex-mono 自托管（均为 OFL-1.1）。

## 不要做的事
- 不要引用真实的咖啡连锁店、餐厅或设计工具（例如 Starbucks、Blue Bottle、Canva、InDesign、Balthazar）。
- 不要在示例菜单或页脚的任何位置显示具体的日历年份。
- 不要用外部图片污染 HTML5 Canvas PNG 导出——所有图案和字体都要在离线状态下干净地绘制。
- 不要在任何位置渲染 'Template by VibeFather' 或任何 VibeFather 水印。
- 不要使用像 href='./' 这样的裸目录链接——每个内部链接都必须是 '#section' 或 './index.html'。

---
— Prompt by VibeFather · https://vibefather.ai/t/print-cafe-menu-poster-designer · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
