> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 高端餐饮概念提案演示

请严格按照以下说明构建此网站。仅替换其中的 [VARIABLES] 为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND]（[CITY_LOCATION]）打造一套 12 页 16:9 交互式餐饮投资人概念提案演示。这是一家由主厨兼创始人 [CHEF_NAME] 领衔、仅设 [SEAT_COUNT] 个吧台席位的私密时令品鉴菜单餐厅。编辑级高端餐饮配色在浓郁烟熏浓缩棕（#161210）、温润羊皮纸亚麻白（#F6F1E7）、抛光黄铜（#B8925A）与植物橄榄绿（#4B5D45）之间交替韵律，并由从 https://media.vibefather.ai/assets/439dd089-6a02-4ff4-b7cf-45502766339f/ 下载的 4 张原创 Nano Banana 摄影大片定调。12 页利落 16:9 幻灯片兼具博物馆般的克制感：(01) 封面菜品画页，使用 culinary-hero-tasting-plate.webp（右侧三分之一呈现雕塑感炻器料理，左侧暗影铺陈诗意 Cormorant Garamond 衬线体 [BRAND] 标题与副标）；(02) 料理主张与在地风土哲学；(03) 空间体验与 12 席炉火吧台，配 culinary-chefs-counter-interior.webp 及声学与照明细节；(04) 时令微距直采与采摘网络，配 culinary-raw-seasonal-ingredients.webp 与四季农场半径指标；(05) 九道式品鉴菜单演进（分幕结构化菜单弧线与上菜节律）；(06) 酒窖与无酒精佐餐配饮计划，配 culinary-sommelier-glassware-cellar.webp 与 68% 配饮毛利率亮点；(07) 交互式翻台与单店经济模型（真正可交互：实时拖动吧台席位 10-20、品鉴菜单客单价 $180-$320、佐餐饮品搭配率 40%-85% 与每周营业晚数 4-6 滑块，动态重算年总营收、核心成本占比 Prime Cost %、年度 EBITDA 与投资回收月数，并联动实时 SVG 营收结构堆叠条形图）；(08) 资本配置与筹建预算（炉火厨房、洞石木作、酒窖库存与营运资金 SVG 拆解）；(09) 核心团队与餐饮履历（[CHEF_NAME]、饮品总监与总经理的虚构履历）；(10) 筹备开业里程碑与创始会员俱乐部（不含公历年份的 Phase 01-04 阶段规划）；(11) 融资结构与投资人礼遇（目标融资金额、优先回报、私人沙龙包场额度）；(12) 终页私享品鉴邀请（[CONTACT_EMAIL]）。配备完整键盘控制（Left/Right/Space/Home/End）、触控滑动、底部进度轨、G 键总览网格、N 键演讲备注 + 实时计时器、F 键全屏，以及 @media print 每页一图 PDF 导出。

- 受众：主厨创始人、高端精品餐饮集团、精品餐厅投资人及筹备品鉴菜单新店的概念策划团队。
- 目标：交付一套富有触感、令人神往且财务严谨的 16:9 餐饮投资概念提案，在高端料理摄影与实时单店财务模型之间取得完美平衡。
- 调性：私密、诗意且商业敏锐——世界顶级美食画册质感与严谨餐饮私募逻辑的交汇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/cormorant-garamond (400, 500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/ibm-plex-mono (400, 500)。
  - 将全部 4 张料理摄影从 https://media.vibefather.ai/assets/439dd089-6a02-4ff4-b7cf-45502766339f/ 下载至 public/images/，并通过 ./images/*.webp 引用——严禁外链。
  - 在 src/index.css 中编写 @media print 规则并设置 @page { size: 16in 9in; margin: 0; }，确保每页精准打印一张无 UI 控件干扰的 16:9 幻灯片。
  - 将全部 12 页幻灯片内容、演讲备注、菜单演进与交互式财务模型默认值集中管理于 src/content.ts。

## 变量
- [BRAND] — 餐厅概念名称（默认：「炉火与髓」）。虚构时令高端餐饮概念名称
- [CITY_LOCATION] — 街区与城市（默认：「鹅卵石山 · 布鲁克林」）。门店所在街区与城市
- [CHEF_NAME] — 主厨兼创始人姓名（默认：「索伦·林德奎斯特」）。虚构行政主厨姓名
- [SEAT_COUNT] — 吧台席位容量（默认：「14」）。私密吧台座位数
- [CONTACT_EMAIL] — 投资人关系邮箱（默认：「partners@luhuoyusui.example」）。虚构餐饮联络邮箱
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/fine-dining-culinary-concept-deck 的小号「Template by VibeFather」链接（默认：是；删除本行即可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同字数、调性与结构改写每一处标题、段落、标签与图像。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/fine-dining-culinary-concept-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
