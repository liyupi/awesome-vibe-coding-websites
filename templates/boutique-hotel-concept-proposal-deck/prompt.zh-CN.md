> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 精品酒店概念提案演示文稿

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
为 [PROPERTY_NAME] 打造的、沐浴在阳光下的地中海风格 12 页 16:9 精品酒店概念与酒店投资可行性演示文稿。[PROPERTY_NAME] 是一处虚构的 [KEY_COUNT] 间客房的海岸石灰岩静居，位于 [DESTINATION]，由 [HOSPITALITY_GROUP] 开发。整体基调植根于原始石灰岩灰泥（#F5F0E6）、手工陶土（#B55A3C）、深柏树影（#1F2722）、海岸板岩泳池（#3A5F6B）与拉丝橄榄黄铜细线（#C9BFA9），并采用 Fraunces + DM Sans + JetBrains Mono 的酒店专著式字体排印。将四张零文字 Nano Banana 酒店摄影图（./images/hotel-cover-limestone-courtyard.webp、./images/hotel-terracotta-suite-interior.webp、./images/hotel-rooftop-dining-terrace.webp、./images/hotel-tactile-finishes-board.webp）分布于 12 页留白充足的 16:9 幻灯片中：(01) 概念专著封面（./images/hotel-cover-limestone-courtyard.webp，以平静的左侧石灰灰泥负空间框住 [PROPERTY_NAME]、[DESTINATION]、[KEY_COUNT] 与 [TARGET_CAPITAL]）；(02) 酒店投资论点与被忽视的海岸设计市场；(03) 场地总体规划与建筑抵达序列（SVG 庭院 + 倒影池平面图）；(04) 客房套房类型与房型配比（./images/hotel-terracotta-suite-interior.webp — 16 间庭院套房 48m2、12 间海景露台套房 64m2、6 间戏水池别墅 110m2）；(05) 餐饮与屋顶露台项目（./images/hotel-rooftop-dining-terrace.webp — 柴火海岸厨房、日落餐前酒酒吧、高毛利餐饮收益捕获）；(06) 触感材质与室内规格调色板（./images/hotel-tactile-finishes-board.webp — 石灰灰泥、手工陶土、比利时亚麻、橄榄木、未上漆黄铜）；(07) 康养、热浴场与慢生活项目；(08) 标志性互动幻灯片 — 房型配比、入住率与 ADR RevPAR 收益建模器（切换季节性情景：Conservative / Stabilized Base / Peak Coastal，并拖动平均每日房价 €380–€720、年入住率 58%–86%、每间已入住客房餐饮消费 €85–€220 滑块，实时更新 SVG 12 个月季节性 RevPAR 曲线、稳定年收入 €、营业毛利总额率 % 与预计现金回报率 %）；(09) 开发资本支出与 [TARGET_CAPITAL] 用途；(10) 开发分期与开业前路线图（收购 → 修复 → 软开业 → 稳定年，不含日历年）；(11) 运营领导层、建筑师与餐饮合作伙伴；(12) 投资者数据室与酒店咨询台（[INVESTOR_EMAIL]），附打印为 PDF 按钮。完整的演示者人体工学：方向键/空格/Home/End 键、触摸滑动、底部陶土色进度轨、G 概览网格、N 演讲者备注 + 实时计时器、F 全屏，以及干净的 @media print 16:9 横向 PDF 导出。

- 受众：酒店开发商、精品酒店创始人、室内建筑工作室与房地产股权合作伙伴。
- 目标：将令人无法抗拒的地中海建筑摄影与互动式 ADR/RevPAR 收益建模器融合，在会议现场打动酒店投资者。
- 基调：阳光温暖、触感鲜明、沉稳从容、财务表达流畅——建筑旅行杂志遇上严谨的酒店承销。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有 4 张生成的地中海酒店照片下载到 public/images/，并通过 ./images/<file> 引用。
  - 将所有 12 张幻灯片、套房组合、RevPAR 财务公式和演讲者备注集中到 src/content.ts 中。
  - 包含一个专用的 @media print 样式表，将所有 12 张 16:9 幻灯片清晰地渲染为每张横向页面一张，并隐藏 UI 界面元素。

## 变量
- [PROPERTY_NAME] — 精品酒店名称（默认值："Casa Calma"）。虚构的地中海精品酒店名称
- [DESTINATION] — 海滨目的地（默认值："Menorca · Cala Nord"）。虚构的海滨岛屿或山坡目的地
- [KEY_COUNT] — 套房数量与规模（默认值："34 Suites & Coastal Villas"）。简洁的酒店规模概述
- [TARGET_CAPITAL] — 股权或项目预算（默认值："€14.5M Equity & Restoration"）。标题中的项目预算数字
- [INVESTOR_EMAIL] — 开发事务联系邮箱（默认值："partners@casacalma.example"）。虚构的酒店投资邮箱
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/boutique-hotel-concept-proposal-deck（默认值：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/boutique-hotel-concept-proposal-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
