> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 商业提案单页工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
面向 [BRAND] 的商业实用型分屏客户提案与高管单页生成器，[BRAND] 是一个虚构的工作室提案工作台。在 1440x900 分辨率下首屏即打开一个锐利的双窗格起草工作区：(1) 粘性 56px 顶部操作栏，包含几何文档 SVG 标记 + [BRAND] 字标、4 个一键式视觉主题胶囊（Swiss Grid / Editorial Monograph / Obsidian Executive / Technical Blueprint）、纸张尺寸切换（A4 / US Letter）、'Export High-DPI PNG' 按钮（使用捆绑字体将实时提案单真正渲染到干净的 2x 离屏 HTML5 Canvas 上，并下载清晰的 .png，零 canvas 污染）、'Print / Save PDF' 按钮（触发专用的单页 @media print CSS，隐藏所有编辑器界面元素），以及持久化在 localStorage 中的 'Saved Drafts (N)' 抽屉按钮；(2) 左侧实时编辑器栏（桌面端 420px，390px 移动端为带标签的 Edit/Preview 切换）整齐组织为 4 个可折叠/带标签的区块——项目与客户头部（工作室名称 [STUDIO_NAME]、客户名称 [CLIENT_NAME]、提案标题 [PROPOSAL_TITLE]、有效期窗口、强调色样本选择器）、范围与交付物（添加/编辑/重新排序/删除具体交付物条目，带小时数/负责人标签）、分阶段时间线（4 个可编辑的第 1 周–第 4 周里程碑），以及 3 档投资与条款（编辑 Essential / Recommended / Embedded 档位、价格 $、切换 Recommended 高亮、调整定金 % 25%–50%，并实时计算应付定金和 net-14 条款）；(3) 右侧实时纸张画布，渲染一张比例准确的 A4 / US Letter 提案单，带有微妙的纸张悬浮阴影，每次击键和主题切换时即时更新——包含工作室头部与提案参考编号、高管目标摘要、结构化交付物台账、可视化水平 4 周里程碑条、高亮推荐档位的 3 列投资矩阵、实时定金明细，以及干净的双签名审批区块；(4) 滑入式已保存草稿抽屉，预置 2 份逼真的代理机构提案于 localStorage 中，支持 Save New Draft、Duplicate、Load 和 Delete。

- 受众：设计机构、自由开发者、战略顾问，以及正在成交高客单价长期服务与项目冲刺的 B2B 创始人。
- 目标：为顾问和代理机构提供一个极速、设计工作室品质的单页提案工具，完全离线导出真正清晰的 PNG 和单页 PDF 客户交付物。
- 语气：锐利、高管感、实用主义、高信任度——瑞士编辑印刷工艺遇上零摩擦 SaaS 速度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/dm-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600）、@fontsource/dm-sans（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 使用纯离屏 HTML5 Canvas 2D 绘制构建 src/lib/exportPng.ts（A4 为 1654x2339 / Letter 为 1700x2200），读取精确的实时提案状态和活动主题颜色，使 Export High-DPI PNG 在离线状态下 100% 可靠运行，且零 DOM 污染错误。
  - 包含一个专用的 @media print 样式表（@page { size: A4 portrait; margin: 0; }），隐藏编辑器/页眉界面元素，仅干净地打印清晰的单页提案表；将起始提案集中到 src/content.ts 中，并将草稿持久化到 localStorage。

## 变量
- [BRAND] — 工作室工具名称（默认：“FolioBrief”）。虚构的提案单页生成器应用名称
- [STUDIO_NAME] — 默认发件工作室（默认：“Northstar Product Studio”）。发送初始提案的虚构代理机构
- [CLIENT_NAME] — 默认客户名称（默认：“Vellum Commerce”）。初始提案上的虚构客户公司
- [PROPOSAL_TITLE] — 默认提案标题（默认：“Checkout Redesign & Design System Sprint”）。符合实际的 5-7 词客户项目标题
- [STUDIO_EMAIL] — 默认工作室邮箱（默认：“proposals@northstarstudio.example”）。提案单上的虚构代理机构联系邮箱
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/business-proposal-one-pager-studio（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/business-proposal-one-pager-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
