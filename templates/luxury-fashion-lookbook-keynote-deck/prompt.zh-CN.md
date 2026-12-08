> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 奢华时尚造型手册主题演讲幻灯片

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简报
为 [HOUSE_NAME] 打造的巴黎高级极简主义 12 页 16:9 胶囊系列造型手册与批发展厅买家主题演讲，[HOUSE_NAME] 是一家虚构的建筑感剪裁与针织时装屋，在其 [SHOWROOM_CITY] 沙龙呈现 [CAPSULE_TITLE]。基调植根于雪花石膏丝质象牙白（#F7F5F0）、秀场曜石黑（#121212）、暖驼灰褐（#A68A6B）与氧化勃艮第红（#6E262E），搭配 Cormorant Garamond + DM Sans + JetBrains Mono 字体系统。将四张风格统一的无文字工坊摄影（./images/fashion-showroom-coat-rack.webp、./images/fashion-cashmere-wool-macro.webp、./images/fashion-tailoring-bench-shears.webp、./images/fashion-stone-runway-corridor.webp）贯穿于 12 页精致的 16:9 幻灯片中：（01）展厅封面专著（./images/fashion-showroom-coat-rack.webp，以左侧平静的石膏质感留白构图，框住 [HOUSE_NAME]、[CAPSULE_TITLE]、[SHOWROOM_CITY] 与批发造型手册索引）；（02）创意方向与廓形宣言（3 条建筑感比例论点）；（03）胶囊架构——28 件精选企划（外套 8 / 剪裁 9 / 精纺针织 7 / 皮革 4）；（04）材质溯源与面料厂规格板（./images/fashion-cashmere-wool-macro.webp——540g 双面羊绒、巴拉提亚精纺羊毛、生丝绉纱）；（05）建筑感剪裁与工坊工艺（./images/fashion-tailoring-bench-shears.webp——帆布衬、牛角扣、挑缝驳领）；（06）展厅廓形研究（./images/fashion-stone-runway-corridor.webp 搭配 4 个主推 SKU 的批发价/建议零售价标注）；（07）色彩故事与胶囊色板矩阵（曜石黑、原生象牙白、暖驼色、烟熏灰褐、深牛血红）；（08）标志性互动页——批发买家组货与毛利规划器（配置精品店门数 1–12、组货层级 Core Edit / Full Runway / Flagship Exclusive，以及零售加价倍数 2.3x–2.8x，实时计算批发订单总额 $、预计零售售罄毛利率 %、各品类件数，以及一个交互式 SVG 品类分配柱状图）；（09）零售合作伙伴商品企划与视觉陈列指南；（10）生产周期与交付窗口（Drop I Pre-Collection → Drop II Mainline → Drop III Capsule，不含日历年）；（11）全球媒体、进货商版图与售罄基准；（12）私人展厅预约与买家服务台（[SHOWROOM_EMAIL]），附打印为 PDF 按钮。完整的演讲者人体工学：方向键/空格/Home/End 键、触摸滑动、发丝线底部进度条、G 总览网格、N 演讲者备注 + 实时计时器、F 全屏，以及 @media print 16:9 横向 PDF 导出。

- 受众：奢侈时尚品牌创始人、创意总监、批发展厅代理，以及向百货商场买家提案的独立服装品牌。
- 目标：为时尚品牌提供一本编辑杂志水准的数字展厅主题演讲，其中包含交互式批发毛利与组货规划器，买家可在预约洽谈时现场建模测算。
- 语调：沉稳、雕塑感、克制、触感十足——巴黎展厅的静奢风范与锐利的商业批发清晰度相遇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有 4 张生成的展厅和纺织品照片下载到 public/images/，并通过 ./images/<file> 引用。
  - 将所有 12 张幻灯片、主视觉 SKU 批发/建议零售价表格、买手组合公式和展厅演讲者备注集中放在 src/content.ts 中。
  - 包含一个专用的 @media print 样式表，将所有 12 张 16:9 幻灯片清晰地渲染为每张横向页面一张，并隐藏 UI 界面元素。

## 变量
- [HOUSE_NAME] — 时装屋名称（默认："Maison Vael"）。虚构的极简奢华时装屋名称
- [CAPSULE_TITLE] — 胶囊系列标题（默认："Capsule IV · Architectural Wool"）。不含日历年份的永恒胶囊系列标题
- [SHOWROOM_CITY] — 展厅城市（默认："Paris · Le Marais Salon"）。虚构的批发展厅地点
- [MIN_ORDER] — 首批批发最低订单额（默认："€18,000 Opening Buy"）。批发买手首批订单最低额
- [SHOWROOM_EMAIL] — 批发买手联络邮箱（默认："buyers@maisonvael.example"）。虚构的展厅联系邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/luxury-fashion-lookbook-keynote-deck（默认：是；删除此行即可移除）

Pages & Sections 下的文案是为默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/luxury-fashion-lookbook-keynote-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
