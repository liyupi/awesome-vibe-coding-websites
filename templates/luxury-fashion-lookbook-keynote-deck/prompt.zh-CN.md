> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 奢华时装作品集主题演讲模板

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
巴黎高定极简主义 12 页 16:9 胶囊系列型录与买手订货会演示文稿，专为虚构的建筑感剪裁与精纺针织时装屋 [HOUSE_NAME] 打造，在其 [SHOWROOM_CITY] 展厅呈献 [CAPSULE_TITLE]。整体以雪花丝绸象牙白（#F7F5F0）、秀场黑曜石（#121212）、暖驼灰褐（#A68A6B）与氧化酒红（#6E262E）为基调，搭配 Cormorant Garamond + DM Sans + JetBrains Mono 杂志感排印。将 4 张质感统一的零文字工坊摄影（./images/fashion-showroom-coat-rack.webp、./images/fashion-cashmere-wool-macro.webp、./images/fashion-tailoring-bench-shears.webp、./images/fashion-stone-runway-corridor.webp）编排于 12 页雅致 16:9 幻灯片：（01）展厅封面画册（./images/fashion-showroom-coat-rack.webp，左侧留白灰泥空间承托 [HOUSE_NAME]、[CAPSULE_TITLE]、[SHOWROOM_CITY] 与买手型录索引）；（02）创意方向与廓形宣言（3 条建筑比例核心主张）；（03）胶囊系列架构——28 件精选款式（大衣外套 8 款 / 精裁正装 9 款 / 精纺针织 7 款 / 皮革制品 4 款）；（04）面料溯源与织厂规格图版（./images/fashion-cashmere-wool-macro.webp——540g 双面羊绒、巴拉西尔初剪羊毛、生丝绉绸）；（05）建筑剪裁与工坊工艺（./images/fashion-tailoring-bench-shears.webp——手工马尾衬、天然牛角扣、手挑针驳头）；（06）展厅廓形研究（./images/fashion-stone-runway-corridor.webp 搭配 4 款主力 SKU 批发价/建议零售价标注）；（07）色彩叙事与胶囊色板矩阵（黑曜石、生象牙白、暖驼色、烟灰褐、深牛血红）；（08）核心交互页——买手批发货盘组合与毛利规划器（可配置精品门店数量 1–12 家、选品档位：核心精选 / 完整秀款 / 旗舰独家，以及零售加价倍率 2.3x–2.8x，实时测算批发订货总额 $、预计零售售罄毛利率 %、各品类件数，并联动交互式 SVG 品类配比柱状图）；（09）零售合作伙伴陈列与视觉展示规范；（10）生产交期与波段发货窗口（第一波 预售系列 → 第二波 主线系列 → 第三波 胶囊限定，不含任何具体日历年份）；（11）全球媒体口碑、买手店版图与售罄率基准；（12）私密展厅预约与买手联络台（[SHOWROOM_EMAIL]）附打印为 PDF 按钮。配备完整演讲人体工学：方向键/空格/Home/End 翻页、触控滑动、底部细线进度条、G 总览网格、N 演讲备注 + 实时计时器、F 全屏以及 @media print 16:9 横向 PDF 导出。

- 受众：奢华时装品牌创始人、创意总监、买手展厅代理商，以及面向百货商场买手提案的独立服装品牌。
- 目标：为时装品牌提供杂志画册级水准的数字展厅演示文稿，并内置可供买手在预约现场实时测算的交互式批发毛利与货盘规划器。
- 语调：从容、雕塑感、克制且富有触感——巴黎展厅静奢美学与清晰犀利的商业批发逻辑兼备。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/cormorant-garamond (400, 500, 600)、@fontsource/dm-sans (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 将全部 4 张生成的展厅与面料摄影图下载至 public/images/，并通过 ./images/<file> 相对路径引用。
  - 将全部 12 页幻灯片、主力 SKU 批发/建议零售价表、买手货盘公式与展厅演讲备注集中存放在 src/content.ts 中。
  - 包含专用的 @media print 样式表，隐藏界面操作条并将全部 12 页 16:9 幻灯片以每页一张横向页面干净打印。

## 变量
- [HOUSE_NAME] — 时装屋名称（默认：「薇尔时装屋」）。虚构的极简奢华时装屋名称
- [CAPSULE_TITLE] — 胶囊系列标题（默认：「第四胶囊 · 建筑羊毛系列」）。不含日历年份的隽永胶囊系列名
- [SHOWROOM_CITY] — 展厅所在城市（默认：「巴黎 · 玛黑区沙龙」）。虚构的批发买手展厅地址
- [MIN_ORDER] — 首单最低起订额（默认：「€18,000 首单起订」）。买手批发首次订货最低金额
- [SHOWROOM_EMAIL] — 批发买手联络台邮箱（默认：「buyers@maisonvael.example」）。虚构的展厅联系邮箱
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/luxury-fashion-lookbook-keynote-deck 的小字「Template by VibeFather」链接（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与画面内容——保持相同的字数长度、语调与结构。布局、色彩、字体与动效保持原描述不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/luxury-fashion-lookbook-keynote-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
