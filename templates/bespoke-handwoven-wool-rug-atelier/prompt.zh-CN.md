> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 定制手工编织羊毛地毯工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为您自己的值；其余内容保持不变。

## 简介
一个阳光充沛、融合地中海与北欧风格的建筑感手工编织植物染羊毛地毯工坊，以四张画廊照片为核心，配有交互式 SVG 房间尺寸与家具净距地毯配置器、植物染样品探索器、免费纱线样品套件抽屉，以及基于 localStorage 的织机定制购物袋。

- 受众：室内建筑师、住宅设计师、酒店项目规格制定者，以及委托定制手工打结天然羊毛地毯的收藏者。
- 目标：让规格制定者对真实房间比例、可触知的纱线配色以及确切的手工织机交付周期建立信心，从而委托定制地毯或订购纱线盒。
- 语调：温暖、具雕塑感、平静且富有触感——以建筑纺织领域的专业素养书写，不带任何喧闹的促销炒作。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react（ISC）、@fontsource/cormorant-garamond（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/ibm-plex-mono（OFL-1.1）
- 构建（Build）：`npm run build` → `dist` 中的静态文件。无后端、无服务端代码、无外部 API。
- 安装（Setup）：
  - npm install

## 变量
- [BRAND] — 地毯工坊名称（默认：“Loom & Chalk”）。虚构的定制手工编织羊毛地毯工作室
- [CITY] — 展厅与织机所在城市（默认：“Antwerp & Atlas Foothills”）。画廊展厅与编织工坊所在地
- [MASTER_WEAVER] — 创意或编织负责人（默认：“Nadia Benali, Master Weaver”）。虚构的工作室总监或首席织工
- [SIGNATURE_COLLECTION] — 旗舰地毯织法（默认：“Monolith High-Low Relief”）。标志性建筑感手工编织系列
- [SQM_BASE_PRICE] — 每平方米起价（默认：“$420 / m²”）。定制编织每平方米基础价格
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/bespoke-handwoven-wool-rug-atelier（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/bespoke-handwoven-wool-rug-atelier?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
