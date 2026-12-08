> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 反馈路线图更新日志中心

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个面向虚构 SaaS 产品 [BRAND]（'[HUB_SUBTITLE]'，最新版本 '[LATEST_VERSION]'）的公开产品反馈板、3 列路线图和可视化更新日志中心。包含：(1) 带分类/状态筛选、Top/Trending/Newest 排序、有触感的实时点赞、带评论与定制 SVG 作者头像的详情线程抽屉，以及输入时显示实时重复匹配提示的“+ Submit Idea”模态框的反馈板；(2) 3 列公开路线图（Planned / In Progress / Shipped）；(3) 可视化更新日志信息流，每个版本配有代码绘制的微型功能预览卡片；以及 (4) 可切换的管理审核栏，用于更新条目状态、合并重复项和编辑标签——全部持久化在 localStorage 中。

- 受众：构建透明客户反馈与发布门户的 SaaS 创始人、产品经理、开发者工具团队和独立创作者。
- 目标：交付一个清晰、可立即交互的面向客户的反馈、路线图和更新日志中心，具备真实的审核与投票工作流。
- 语气：透明、清晰现代的 SaaS 实用风格，社区友好的精确感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 Vite，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans (600, 700)、@fontsource/inter (400, 500, 600) 和 @fontsource/jetbrains-mono (400, 500)。
  - 在 src/content.ts 中存储 10 条真实的预置功能请求，分布在 Planned/In Progress/Shipped/Under Review 中；14 条真实的用户与创始人嵌套评论；以及 4 个丰富的可视化更新日志版本（以 '[LATEST_VERSION]' 为首）；在 localStorage 中持久化点赞、评论、新想法、管理员状态变更和合并项。

## 变量
- [BRAND] — 虚构的 SaaS 产品名称（默认："Relaystack"）。虚构的 SaaS 平台名称
- [HUB_SUBTITLE] — 门户副标题（默认："Vote on upcoming capabilities, inspect our public roadmap and follow shipped releases."）。简短的页头社区标语
- [LATEST_VERSION] — 最新版本亮点（默认："v3.4 · Webhook Replay Studio"）。顶部更新日志版本胶囊标签
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/feedback-roadmap-changelog-hub（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色（Colors）
- 雪白画布（Snow Canvas）`#F8FAFC` — 主页面干净底色
- 纯白卡片（Pure White Card）`#FFFFFF` — 反馈行、路线图列、更新日志卡片和讨论抽屉
- 炭墨（Charcoal Ink）`#0F172A` — 主标题、投票数和导航激活文字
- 电光蓝（Electric Blue）`#2563EB` — 主“+ Submit Idea”CTA、激活的点赞填充、进行中徽章和激活的导航标签
- 已发布翡翠（Shipped Emerald）`#059669` — 已发布状态徽章、最新发布胶囊和管理员保存提示
- 计划琥珀（Planned Amber）`#D97706` — 计划状态徽章和管理模式高亮横幅
- 石板细线（Slate Hairline）`#E2E8F0` — 清晰的 1px 结构卡片和行边框

### 排版
- 门户页头、区块标题和更新日志发布标题：Plus Jakarta Sans（OFL），字重 600/700
- 功能请求标题、描述、评论和路线图卡片：Inter（OFL），字重 400/500/600
- 投票计数器、发布版本标签（v3.4）、条目 ID 和评论数：JetBrains Mono（OFL），字重 400/500

### 布局与动效
- 间距：清晰居中的 max-w-[1140px] 容器，由粘性顶部导航栏和主工作区严格共享（零溢出 CTA！）。反馈视图采用平衡的 8:4 桌面分栏（左侧为主反馈板 + 右侧为简洁的“Latest Shipped Visual Highlight”和“Quick Submit / Top Contributors”视觉栏，使首屏具有强烈视觉分量且零尾部空白！）。在 390x844 移动端上干净垂直堆叠。
- 圆角：清晰的现代 SaaS 曲线：卡片和路线图列为 14px，触感点赞块和按钮为 10px，状态/分类胶囊为 999px。
- 动效：触感点赞计数器弹跳和蓝色激活高亮切换（在 prefers-reduced-motion 下即时生效）。
- 动效：平滑滑入的反馈详情与评论抽屉，以及“+ Submit Idea”内的实时重复匹配下拉。
- 图像：丰富的代码绘制 SaaS UI 视觉锚点：为社区成员和产品负责人定制专属 SVG 编辑肖像头像（零纯首字母圆圈！），以及首屏“Latest Shipped · [LATEST_VERSION]”聚焦组件内和每个更新日志条目上的清晰代码绘制微型功能预览卡片！

## 页面与区块
### [BRAND] — 反馈、路线图与更新日志（`index.html`）
1. **对齐的顶部导航栏与管理员模式开关** — 60px 纯白栏严格对齐至 max-w-[1140px]：左侧显示 [BRAND] 几何蓝色标记 + 'Feedback Hub'；中间有 3 个简洁的主标签页（'Feedback (10)'、'Roadmap'、'Changelog (4)'）；右侧有一个简洁的 'Admin Mode' 切换胶囊（激活时显示琥珀色内联管理员审核栏！）和主色电光蓝 '+ Submit Idea' 按钮。
   布局：粘性清晰 1px 底边框页头；在 390px 移动端上干净折叠且标签页完全可见。
   动效：启用管理员模式时，琥珀色管理栏平滑下滑。
2. **反馈看板视图（含实时投票、筛选器、线程抽屉与最新发布预览栏）** — 紧凑的主视觉介绍条（'[BRAND] Public Product Portal' + '[HUB_SUBTITLE]' + 实时搜索输入框 + 分类筛选胶囊 'All / API / Workflows / UI & UX / Billing / Integrations' + 排序控件 'Top Voted / Trending / Newest'）。下方：均衡的 8:4 桌面分栏。左侧（8 列）：清晰的 10 条真实功能请求列表，每条都有触感垂直投票按钮（V 形箭头 + 实时表格数字，投票后变为电光蓝）、标题、简洁摘要、状态胶囊（'Planned'、'In Progress'、'Shipped'、'Under Review'）、分类标签、作者自定义 SVG 头像和评论数——点击任意条目打开滑入式线程抽屉，用户可在其中阅读评论、发布新回复，并（在管理员模式下）更改状态、编辑分类或合并到另一条目！右侧（4 列）：两张视觉丰富的卡片干净地锚定首屏——(1) 'Just Shipped · [LATEST_VERSION]'，包含 Webhook Replay Studio 的清晰代码绘制微型 UI 预览卡 + 'Read Changelog →' 链接，以及 (2) 'Roadmap Progress Pulse'，显示 Planned / In Progress / Shipped 的实时计数，配有迷你翡翠绿/蓝色进度条和 'Reset Demo' 按钮。
   布局：均衡的 8:4 桌面分栏，使用 items-start 并匹配视觉密度；移动端上干净堆叠布局。
   动效：触感投票弹出和滑入式评论线程抽屉。
3. **3 列公开路线图视图** — 干净的 3 列看板（'Planned' 琥珀色标题、'In Progress' 电光蓝标题、'Shipped' 翡翠绿标题）自动从实时反馈存储填充！每张卡片支持直接一键投票，点击打开评论线程抽屉，并且（当管理员模式开启时）显示即时快速移动状态按钮（'→ In Progress'、'→ Shipped'），使状态在路线图和反馈视图中实时更新。
   布局：桌面端 3 个等宽均衡列；移动端上水平标签页或干净的垂直堆叠。
   动效：管理员模式下即时实时列转移。
4. **可视化更新日志流** — 编辑式按时间顺序的发布流，展示 4 个详细产品发布，以 '[LATEST_VERSION]' 为首，每个都有翡翠绿版本徽章、发布标题、清晰代码绘制的 SVG 微型产品 UI 插图展示已发布内容（例如 Webhook Replay Timeline UI、Role-Based Access Matrix、Dark Mode Tokens、Bulk CSV Export）、结构化的 'New / Improved / Fixed' 项目符号标签和链接的已发布反馈条目。
   布局：干净的 2 列时间线轨道（版本粘性左侧，丰富视觉发布卡片右侧）位于 max-w-[920px] 内。
   动效：微妙的悬停边框清晰度。
5. **智能 '+ Submit Idea' 模态框，带实时重复匹配提示** — 干净的模态表单，包含标题输入框、分类选择器和描述文本区域。当用户在标题字段中输入时（例如输入 'webhook'、'dark'、'slack'、'SSO'、'export'），一个实时 'Similar requests already open — upvote instead?' 琥珀色/蓝色提示托盘会动态列出匹配的现有条目，并直接在模态框内提供一键 'Upvote Existing' 按钮！提交后立即在看板顶部创建一个全新条目。
   布局：居中的专注对话框，带实时重复匹配面板。
   动效：用户输入时平滑显示匹配条目。

## 资源
- 图标：Lucide React 图标（lucide-react，ISC 许可证），用于 chevron 点赞、消息线程、地图/路线图、sparkles 更新日志、shield 管理、搜索、加号和合并。
- 字体：通过 @fontsource/plus-jakarta-sans、@fontsource/inter 和 @fontsource/jetbrains-mono 自托管（均为 OFL-1.1）。

## 不要做的事
- 不要在页眉、侧边栏或页脚内渲染任何“Template by VibeFather”或第三方水印文字。
- 不要为用户/团队头像使用纯字母首字母圆圈；改用温暖的自定义 SVG 编辑风格肖像半身像。
- 不要让顶部栏超出 max-w-[1140px] 容器，也不要在右列下方留下空的尾部空白。
- 不要使用真实 SaaS 反馈工具品牌名（Canny、Linear、Productboard、Featurebase、GitHub）；只使用 [BRAND]。
- 不要加载 CDN 字体或生成 source map；将 Vite 配置为 base: './' 和 sourcemap: false。

---
— Prompt by VibeFather · https://vibefather.ai/t/feedback-roadmap-changelog-hub · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
