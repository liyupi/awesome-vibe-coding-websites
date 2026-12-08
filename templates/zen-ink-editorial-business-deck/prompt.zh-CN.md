> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Zen Ink 编辑式商务演示文稿

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简报
为 [BRAND] 打造一场宁静的、中西合璧的 12 页 16:9 文化品牌与建筑策略主题演讲，[BRAND] 是位于 [STUDIO_CITY] 的一家虚构设计事务所与文化酒店集团。开场是一块透气、未漂白的宣纸画布（#F5F1E8），由极细的墨线边框围合，配有竖排等宽字体幻灯片索引（01 / 12）、朱砂朱红印章徽标（#C13B2A），以及克制的 Cormorant Garamond 展示字体（[DECK_TITLE]）。在 12 页疏朗的 16:9 演示幻灯片中流畅展开：（01）封面专著，带微妙的动态水墨地平线 SVG 和演示文稿元数据；（02）文化论点与静默恒久之道；（03）横跨 3 大支柱的作品集架构（空间亭阁、触感器物、聆听室）；（04）受众与藏家画像，配简洁的 SVG 同心比例环；（05）材料与工艺采购原则；（06）空间设计语法（纯 SVG 绘制的非对称双栏建筑立面图）；（07）互动式文化旗舰店与空间节奏模拟器（切换 Format：Boutique Tea Pavilion / Urban Design Gallery / Multi-Floor Cultural House，调节 Exhibition Cycles per Year 滑块 2–8，以及 Hospitality Mix % 滑块 15%–60%，实时更新 SVG 建筑楼层平面分区图、年访客容量和每平方米收入收益曲线）；（08）旗舰店委托经济性与回本桥接；（09）品牌体验仪式（抵达、触感研习、茶沙龙、私人档案）；（10）战略扩张阶段（Phase I Anchor → Phase II Sister Cities → Phase III Monograph Press，不含日历年）；（11）领导层与工作室工艺顾问（字母组合印章 + 角色）；（12）闭幕印章、咨询联系方式（[CONTACT_EMAIL]）以及打印为 PDF 操作。包含完整的演讲者人体工学：方向键/空格/Home/End 键、触摸滑动、微妙的底部细线进度条 + 幻灯片计数器、G 缩略图总览网格、N 演讲者备注抽屉，带开始/暂停实时计时器、F 全屏切换，以及专用的 @media print CSS，在每张横向页面上精确输出一张干净的 16:9 幻灯片。

- 受众：文化品牌创始人、建筑事务所、奢华酒店总监、博物馆策展人，以及向赞助人或合作伙伴提案的设计咨询公司。
- 目标：交付一套非凡、沉静、博物馆级的中西合璧互动幻灯片，与通用的企业 PowerPoint 模板截然不同，同时能干净地打印为 16:9 PDF。
- 基调：诗意、克制、从容、建筑感——日式宣纸的静谧遇上现代董事会的清晰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/cormorant-garamond（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 将全部 3 张生成的建筑摄影图片下载到 public/images/，并通过 ./images/<file> 引用（主视觉封面亭 ./images/zen-pavilion-cedar-light.webp，材料/工艺图版 ./images/sumi-ink-stone-xuan-paper.webp，宾客仪式与茶席图版 ./images/quiet-tea-salon-stone-vessel.webp）。
  - 将所有 12 张幻灯片的文案、指标、交互式模拟器预设和演讲者备注集中放在 src/content.ts 中，以便演讲者能在几分钟内自定义整个演示文稿。
  - 包含一个专用的 @media print 样式表（@page { size: 16in 9in landscape; margin: 0; }），将全部 12 张幻灯片清晰地每页一张渲染，并隐藏工具栏/控件。

## 变量
- [BRAND] — 文化机构或工作室名称（默认：“Kuro & Ma”）。虚构的东方与西方交融的文化品牌或建筑工作室名称
- [DECK_TITLE] — 演示标题（默认：“Spaces of Quiet Permanence”）。4-6 个词的诗意编辑式主题演讲标题
- [STUDIO_CITY] — 锚点工作室城市（默认：“Kyoto · Zurich”）。封面幻灯片上显示的虚构工作室城市
- [TARGET_RAISE] — 资本或预算标题（默认：“$6.4M Flagship Allocation”）。关键资本或项目分配数字
- [CONTACT_EMAIL] — 合作事务邮箱（默认：“atelier@kuroma.example”）。结尾幻灯片上的虚构联系邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/zen-ink-editorial-business-deck（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/zen-ink-editorial-business-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
