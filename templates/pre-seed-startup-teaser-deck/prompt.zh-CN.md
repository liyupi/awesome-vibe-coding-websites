> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Pre Seed Startup Teaser Deck

完全按照下面的描述构建这个网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND]（[ONE_LINE_HOOK]）打造的一份犀利有力的 10 页 16:9 pre-seed 创始人 teaser deck，专为在 90 秒内赢得天使投资人信心而构建。高对比度动态编辑风格配色：pitch ink（#0C0E12）、paper chalk（#F7F6F2）、electric acid volt（#C6FF00）和 cobalt signal（#2563EB）。全部 10 页聚焦幻灯片保持零“文字墙”密度：(01) 大胆的一句话钩子封面，包含 [BRAND]、[ONE_LINE_HOOK]、'[RAISE_AMOUNT] Pre-Seed SAFE' 胶囊标签和键盘提示；(02) 直击痛点的问题（3 个超大痛点成本数字 + SVG 摩擦时间线）；(03) 反共识洞察（现有工作流为何失效 + 前后架构转变图）；(04) 可交互点击原型预览（真正可交互：在 Slide 04 内嵌迷你可点击产品 UI mockup，让天使可以切换 3 个实时工作流步骤并观看实时输出卡片更新）；(05) 早期验证与试点吸引力（waitlist 增长曲线 SVG、设计合作伙伴 logo 以极简几何虚构标记绘制、试点转化引述）；(06) 可交互自下而上市场规模计算器（真正可交互：目标中端市场客户数 5K-100K、年度合同价值 $4K-$36K、现实 3 年捕获率 1%-8% 的滑块，动态计算自下而上 TAM、SAM 和第 3 年 ARR，并配有动画同心 SVG 条形图）；(07) 为何是现在与不公平分发楔子；(08) 创始人与市场契合度（两位虚构联合创始人，具备清晰的过往执行里程碑，零日历年份）；(09) Pre-Seed 融资诉求与 18 个月里程碑（[RAISE_AMOUNT] SAFE 在工程、试点 GTM、基础设施之间的分配 SVG 环形图 + 3 个清晰解锁关卡）；(10) 结尾直接天使联系方式（[FOUNDER_EMAIL] + 快速“Copy Investor Memo Link”交互）。完整 deck 导航：Left/Right/Space/Home/End 键、触摸滑动、底部 acid-volt 进度细线 + 幻灯片计数器（01/10）、G 缩略图网格、N 演讲者备注 + 秒表计时器、F 全屏，以及专用的 @media print 每页 1 张幻灯片的 PDF 导出。

- 受众：技术型 pre-seed 创始人、独立黑客和种子阶段构建者，向天使和微型 VC 路演。
- 目标：交付一份极其犀利、高信念感的 10 页 teaser deck，让天使能在 90 秒内快速浏览，在第 4 页和第 6 页直接交互，并能干净地打印为 PDF。
- 语气：直接、充满能量、高信号、零废话——锐利的技术创始人信念。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/syne（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/syne（600、700、800）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在 src/index.css 中编写 @media print CSS，使用 @page { size: 16in 9in; margin: 0; }，每页输出 1 张干净的 16:9 幻灯片，并隐藏 UI 控件。
  - 将所有 10 张幻灯片、原型步骤、市场规模默认值和演讲者备注集中放在 src/content.ts 中。

## 变量
- [BRAND] — 初创品牌名称（默认："RelayMesh"）。虚构的 pre-seed 初创公司名称
- [ONE_LINE_HOOK] — 一句话推介钩子（默认："Zero-touch billing reconciliation for multi-region logistics fleets."）。精炼的 8-12 词天使推介钩子
- [RAISE_AMOUNT] — Pre-seed 融资目标（默认："$1.5M"）。SAFE 轮规模
- [FOUNDER_EMAIL] — 创始人联系邮箱（默认："founders@relaymesh.example"）。虚构的创始人邮箱
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/pre-seed-startup-teaser-deck（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色
- 漆黑黑曜石（Pitch Obsidian）`#0C0E12` — 主戏剧性幻灯片背景及浅色幻灯片上的文字
- 纸白粉笔（Paper Chalk）`#F7F6F2` — 交替的高对比度浅色幻灯片背景
- 电光酸绿（Electric Acid Volt）`#C6FF00` — 高能量关键指标高亮、进度条及活动原型标签页
- 信号钴蓝（Signal Cobalt）`#2563EB` — 次要图表系列及自下而上 SOM 高亮
- 石墨面板（Graphite Panel）`#161922` — 嵌入式原型模型框架及计算器表面
- 微妙细线（Subtle Hairline）`#272C3A` — 1px 网格线和表格线

### 排版
- 醒目高冲击力幻灯片标题和主视觉数字：Syne（OFL），字重 600/700/800
- 易扫读的要点、原型标签和演讲者备注：Inter（OFL），字重 400/500/600
- SAFE 条款、ARR 计算、幻灯片计数器（01/10）和数据标签：JetBrains Mono（OFL），字重 400/500/600

### 布局与动效
- 间距：在 1440x900 下呈现清晰居中的 16:9 剧场式布局，留有充裕呼吸空间；在 390x844 下呈现干净的可滑动幻灯片卡片。
- 圆角：锐利的 6px-8px 创始人现代几何框架。
- 动效：200ms 快速幻灯片过渡、实时 SVG 市场条形增长、交互式原型步骤高亮，并遵循 prefers-reduced-motion。
- 图像：纯代码绘制的建筑感 SVG 图表、可点击的实时产品 UI 模型、同心自下而上的 TAM/SAM/SOM 条形图，以及自定义几何标记。

## 页面与区块
### [BRAND] — 种子前预告演示文稿（`index.html`）
1. **16:9 预告演示剧场与浮动演示栏** — 通过键盘（左/右/空格/Home/End）、触摸滑动、酸绿色底部进度轨、01/10 计数器、网格（G）、备注与计时器（N）、全屏（F）以及打印 PDF 按钮，流畅导航全部 10 张高对比度幻灯片。
   布局：在 1440x900 下居中 16:9 框架；在 390x844 下为可滑动的全高幻灯片布局。
   动效：清脆的 200ms 淡入滑动。
2. **交互式幻灯片 04（原型）与幻灯片 06（市场规模计算器）** — 幻灯片 04 内嵌 [BRAND] 的实时 3 步可点击 UI 工作流演示；幻灯片 06 内嵌实时目标客户 / ACV / 捕获率 % 滑块，实时计算 TAM、SAM 和第 3 年 ARR。
   布局：16:9 画布内的 2 列分栏交互模块。
   动效：即时响应式状态更新。
3. **概览网格（G）与演讲者备注抽屉（N）** — 5x2 缩略图网格跳转模态框（G）+ 可折叠演讲者脚本和实时秒表（N），在 @media print 中隐藏。
   布局：干净的半透明深色覆盖层。
   动效：微妙的缩放淡入。

## 资产
- 图像：用代码绘制（SVG/CSS）：交互式产品工作流模型、摩擦时间线、牵引力曲线、TAM/SAM/SOM 可视化器，以及 SAFE 分配环形图。
- 图标：lucide-react（ISC）用于 chevron-left、chevron-right、grid、file-text、maximize-2、printer、sliders、copy、check、zap 和 x。
- 字体：通过 @fontsource/syne、@fontsource/inter 和 @fontsource/jetbrains-mono 自托管（均为 OFL-1.1）。

## 禁止事项
- 不要引用真实的 VC 基金、加速器或初创公司（例如 Y Combinator、Sequoia、a16z、Stripe、Uber、Airbnb、OpenAI）。
- 不要在幻灯片、里程碑或页脚的任何位置显示具体日历年——请使用 Month 1-18 或 Year 1-3。
- 不要在任何位置渲染 'Template by VibeFather' 或任何 VibeFather 水印。
- 不要使用像 href='./' 这样的裸目录链接——每个内部链接都必须是 '#section' 或 './index.html'。

---
— Prompt by VibeFather · https://vibefather.ai/t/pre-seed-startup-teaser-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
