> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 品牌焕新揭晓演示

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造的 Bold Swiss-Bauhaus 12 页 16:9 品牌形象焕新揭晓演示文稿。[BRAND] 是一个虚构的全球企业资金管理平台，正从其杂乱无章的旧有形象，重塑为由 [STUDIO_NAME] 打造的严谨建筑式系统。以画廊白（#FAFAFA）、工作室黑曜石（#111214）、电光群青（#1D4ED8）和信号朱红（#E0462B）为基调，搭配 Space Grotesk + Instrument Serif + JetBrains Mono 字体排印。贯穿 12 页有力的 16:9 幻灯片：(01) 品牌焕新揭晓标题卡，带粗犷几何网格构造标记；(02) 为何现在焕新——诊断旧有形象的碎片化（3 个清晰审计信号）；(03) 战略定位转变（“From Back-Office Utility → Architectural Capital Clarity”）；(04) 符号与字标构造网格（实时几何 SVG 比例线、留白比例、视觉平衡）；(05) 标志性交互幻灯片 #1——可拖拽的前后形象分割帘幕（拖动手柄 0%–100%，平滑揭示左侧旧有杂乱渐变仪表盘/卡片 vs 右侧清晰的新瑞士建筑式卡片/产品 UI，外加快速 0% / 50% / 100% 吸附胶囊按钮）；(06) 色彩系统与严格表面比例（60% 画廊白 / 28% 黑曜石 / 9% 群青 / 3% 朱红，带 WCAG 对比度徽章）；(07) 字体层级与模块化比例样本；(08) 标志性交互幻灯片 #2——实时品牌令牌与表面沙盒（切换表面模式 画廊白 / 工作室黑曜石 / 电光群青 和强调色模式，实时重塑三个代码绘制的品牌触点并排展示：金属企业卡、移动资金管理页头、交通户外广告海报）；(09) 数字产品与营销表面一致性；(10) 动效语法与触觉刻度（实时可点击缓动曲线对比）；(11) 分阶段推出清单（内部套件 → 产品 UI → 公开发布，零日历年）；(12) 品牌资产门户与桌面联系（[BRAND_EMAIL]），带打印为 PDF 按钮。完整的演示者人体工学：方向键/空格/Home/End 键、滑动、底部进度条、G 概览网格、N 演讲者备注 + 实时计时器、F 全屏，以及 @media print 16:9 横向 PDF 导出。

- 受众：品牌总监、设计机构、内部设计系统团队、CMO，以及揭晓视觉形象焕新的创始人。
- 目标：为品牌团队提供一场令人惊叹的交互式品牌焕新主题演讲，其实时前后分割帘幕和令牌沙盒能瞬间向高管和客户推销新形象。
- 基调：自信、建筑感、犀利、博物馆般洁净——瑞士平面设计专著遇上实时数字品牌手册。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/instrument-serif（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（400、500、600、700）、@fontsource/instrument-serif（400）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有 12 张幻灯片、旧版与新版对比数据、颜色令牌和演讲者备注集中放在 src/content.ts 中。
  - 包含一个专用的 @media print 样式表，将所有 12 张 16:9 幻灯片清晰地渲染为每张横向页面一张，并隐藏 UI 界面元素。

## 变量
- [BRAND] — 品牌重塑公司名称（默认：“Verve Treasury”）。虚构公司，正在揭晓其全新视觉形象
- [STUDIO_NAME] — 品牌设计工作室或内部团队（默认：“Forma Identity Group”）。封面上的虚构品牌团队署名
- [TAGLINE] — 新品牌定位宣言（默认：“Precision Architecture for Global Capital”）。用于揭晓环节的简短有力定位标题
- [PRIMARY_COLOR_NAME] — 标志性品牌色名称（默认：“Signal Ultramarine”）。旗舰品牌重塑颜色的名称
- [BRAND_EMAIL] — 品牌事务邮箱（默认：“brand@vervetreasury.example”）。虚构的品牌指南联系邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/brand-rebrand-reveal-presentation（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/brand-rebrand-reveal-presentation?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
