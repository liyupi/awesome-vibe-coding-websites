> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 群组费用分摊账单应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款简洁无边框、移动优先的 Group Trip & Bill Split PWA，具备多行程切换器、Equal / Exact / Percentage 支出编辑器、真正的贪心 Minimum-Transaction Debt Simplification 引擎（“Who Pays Whom”）、一键 Settle Up 记录、SVG Category Spend Insights，以及完整的 localStorage 持久化。

- 受众：旅行团体、室友、聚餐主人，以及希望获得快速、诚实的分账体验和清晰透彻余额计算的移动优先金融科技开发者。
- 目标：通过即时支出录入、精确到分的平衡分摊和最少转账的结算清晰度，消除群体金钱计算中的尴尬。
- 基调：友好、轻盈、简洁，并在数学上令人安心——干净的暖白色卡片、翡翠色的“欠你”高亮，以及零杂乱的广告横幅。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist` 中的静态文件。无后端、无服务器代码、无外部 API。
- 安装：
  - npm install

## 变量
- [BRAND] — 应用名称（默认：“Evenly”）。虚构的群组账单分摊移动端 PWA 名称
- [DEFAULT_TRIP] — 初始激活的群组旅行（默认：“Kyoto Autumn Trip · 4 Friends”）。打开时默认加载的共享旅行账本
- [CURRENCY_SYMBOL] — 货币符号（默认：“$”）。在费用和余额中显示的货币符号
- [CURRENT_USER] — 本地用户的名字（默认：“Maya”）。群组内高亮显示的“你”参与者
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/group-expense-split-bill-app（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色
- mist-canvas `#F6F7F9` — 干净的日光移动端 PWA 画布
- card-pure `#FFFFFF` — 支出卡片、结算转账与底部标签栏
- ink-slate `#0F172A` — 主要金额、行程标题与参与者姓名
- muted-slate `#64748B` — 相对日期、付款人标签与分摊详情
- owed-emerald `#059669` — 正净余额（'Owed to you'）与已结清胶囊标签
- owe-coral `#E11D48` — 负净余额（'You owe'）
- brand-teal `#0F766E` — 主要 '+ Add Expense' 操作与激活的底部标签

### 字体排版
- 导航、支出标题、群组卡片与底部弹层：Plus Jakarta Sans（OFL），字重 400/500/600/700
- 精确货币金额（$48.50）、百分比与净总计：JetBrains Mono（OFL），字重 400/500/600

### 布局与动效
- 间距：零边框移动优先 PWA，在 390x844 上边到边填充，并在 1440x900 桌面端以 max-w-[440px] 干净居中（无伪造 iPhone 边框/刘海），配有舒适的 64px 底部导航与 >= 44px 触控目标。
- 圆角：14px 平滑移动端卡片、全胶囊分类标签与悬浮添加按钮。
- 动效：'+ Add Expense' 与 'Settle Up' 确认的灵敏上滑弹层
- 动效：平滑的净余额重新计算与庆祝式已结清勾选状态
- 图像：纯粹清晰的金融科技 UI：颜色编码的成员首字母头像、内联 SVG Category Spend Donut Ring，以及水平 Per-Person Paid vs Fair-Share 条形图。零外部照片。

## 页面与区块
### Evenly — 群组开销与账单分摊 PWA（`index.html`）
1. **零边框应用外壳、群组行程切换器与底部导航** — 简洁的顶部页头，包含 [BRAND]、可交互的群组切换胶囊（[DEFAULT_TRIP]、'Tahoe Ski Cabin · 5 Friends'、'+ New Group' 弹窗），以及重置演示操作。固定底部 4 标签栏：`Expenses`、`Balances`（带待处理转账数量）、`+ Add` 和 `Insights`。
   布局：在 390x844 上为边到边移动端布局，在桌面端为居中的 max-w-[440px] 外壳（零虚假手机边框）。
2. **Expenses 标签页 — 群组汇总横幅与时间顺序动态流** — 紧凑的顶部汇总卡片，显示群组总支出（[CURRENCY_SYMBOL]）、你的分摊额和你的净头寸（例如翡翠色的 'You are owed $64.25' 或珊瑚色的 'You owe $22.00'）+ 分类筛选标签（All、Dining、Lodging、Transit、Groceries、Tickets）。下方为逐项支出行，显示分类图标、描述、付款人（'Paid by Kenji'）、分摊摘要（'Split equally · 4 ways'）、相对时间戳（'Day 3 · 2h ago' — 零日历年）、金额，以及点击查看/删除的详情面板。
   布局：简洁的移动端动态流，带吸顶筛选条和触感点击卡片。
3. **Balances 标签页 — 确定性的最少转账债务简化** — 两个清晰区块：(1) 成员净余额条，列出每位好友的精确净 +/- 头寸；(2) 由贪心债权人-债务人匹配算法实时生成的简化结算方案，最小化总转账次数（例如 'Devon -> Maya · $42.50'、'Sora -> Kenji · $21.75'），配有可用的 'Mark Settled' 按钮，记录一笔结算付款并实时将该转账清零，另有 'Copy Settlement Summary' 纯文本分享按钮。
   布局：简洁堆叠的移动端结算卡片，带高对比度操作按钮。
4. **+ Add Expense 面板与 Insights 标签页** — 可用的添加支出视图/弹窗，包含描述、金额、付款人选择器、分类标签、参与者复选框，以及 3 个分摊标签页：`Equal`（自动公平分配分币）、`Exact`（实时剩余待分配计数器）和 `Percent`（校验总和 = 100%）。Insights 标签页渲染自定义 SVG 环形图，按分类展示支出，并配有每人已付总额 vs 公平分摊的横向条形图——全部干净地持久化在 localStorage 中。
   布局：适合拇指操作的移动端录入表单和简洁的视觉支出明细卡片。

## 资源
- 字体：通过 `src/main.tsx` 中的 npm 导入自托管 @fontsource/plus-jakarta-sans 和 @fontsource/jetbrains-mono
- 图标：为 Receipt、Scale、Plus、PieChart、Utensils、Home、Train、ShoppingBag、Ticket、Check、Copy 和 Trash2 使用 lucide-react 图标

## 不要做
- 不要绘制假的 iPhone 边框、刘海或状态栏模型——要构建真正的零边框移动优先 PWA。
- 不要引用真实的账单分摊或支付品牌（不要 Splitwise、Tricount、Venmo、Cash App、PayPal、Zelle、Revolut）。
- 不要在行程标签或支出时间戳中显示具体日历年（使用 'Day 3 · 2h ago'、'Yesterday'）。
- 不要在余额计算中允许浮点漂移——内部使用整数分运算，并干净地格式化为 2 位小数。
- 不要让 Exact 或 Percentage 分摊验证处于无保护状态——保存前清楚显示剩余的分/% 。

---
— Prompt by VibeFather · https://vibefather.ai/t/group-expense-split-bill-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
