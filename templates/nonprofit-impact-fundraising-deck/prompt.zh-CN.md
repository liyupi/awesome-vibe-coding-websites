> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 非营利影响力筹款演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一份 11 页 16:9 的交互式年度影响力报告与捐赠者筹款演示文稿，面向 [ORG_NAME]——一家虚构的沿海红树林与蓝碳再造林非营利组织，业务覆盖 [REGION]。严格按高管演示文稿标准打造：键盘（`←`/`→`/`Space`/`Home`/`End`）、触摸滑动、点击箭头、低调的底部进度条 + 幻灯片计数器（`01 / 11`）、`G` 缩略图总览网格、`N` 演讲者备注抽屉（带实时演示计时器）、`F` 全屏切换，以及专用的 `@media print` 样式表，每页精确打印一张干净的 16:9 幻灯片并隐藏 UI 外框。视觉工艺融合温暖的纪实摄影（6 张风格统一的阳光海岸照片）与克制的字体排印，并包含两张真正的交互式幻灯片：交互式资助影响计算器（将资助金额从 $5,000 滑动到 $250,000，或点击 Patron/Watershed/Anchor 预设，实时计算修复的沿海公顷数、种植的本土树苗、当地管护工作日以及预计的风暴潮防护）和交互式资金分配 SVG 环形图（点击扇区——84% Field Restoration、9% Ecological Monitoring、7% Core Stewardship——以查看经审计的明细项）。

- 受众：环保非营利组织、气候保护基金会、慈善事务主管以及影响力资助团队。
- 目标：在一份令人难忘的浏览器原生演示文稿中，推动机构捐赠者和家族基金会从情感紧迫感转向经核实的生态问责。
- 基调：温暖的纪实庄重感、生态严谨性、透明的财务管护。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（400、500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）。
  - 将所有 11 个幻灯片载荷、演讲者备注、资助计算器转换乘数、资金分配明细切片、社区故事、3 年里程碑和捐赠层级保留在 src/content.ts 中。
  - 将所有 6 张生成的图片下载到 public/images/ 中，并通过 ./images/<file> 引用。

## 变量
- [ORG_NAME] — 非营利组织名称（默认值："Tideward Collective"）。虚构的沿海再造林非营利组织名称
- [REGION] — 修复流域（默认值："Indo-Pacific Tidal Estuaries"）。虚构的沿海运营区域
- [DECK_TITLE] — 封面主标题（默认值："Rebuilding living coastlines, one estuary at a time."）。6-10 个词的编辑式封面标题
- [CAMPAIGN_GOAL] — 筹款目标（默认值："$3.6M Coastal Fund"）。目标筹款金额
- [DONOR_EMAIL] — 合作伙伴关系邮箱（默认值："grants@tideward.example"）。虚构的捐赠方合作伙伴关系邮箱
- [CREDIT] — 在页脚保留一个小的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/nonprofit-impact-fundraising-deck（默认值：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色
- 海岸石灰岩（Coastal Limestone）`#F6F2E9` — 主暖色编辑式幻灯片画布
- 深红树林青（Deep Mangrove Teal）`#123B35` — 封面幻灯片背景、高对比度排版墨色与激活态界面元素
- 潮汐陶土（Tidal Terracotta）`#C4623B` — 暖色捐赠者高亮、激活进度条与 CTA 强调色
- 海带鼠尾草（Kelp Leaf Sage）`#4D8A6B` — 生态增长指标、图表分段与恢复公顷数指示器
- 暖沙表面（Warm Sand Surface）`#EAE3D4` — 次级数据卡片、计算器框与演讲者备注托盘
- 河口墨色（Estuary Ink）`#1A2522` — 石灰岩幻灯片上清晰可读的正文排版

### 字体排印
- 编辑式衬线幻灯片标题与引言：Fraunces（OFL），字重 400/500/600/700
- 便于扫读的幻灯片要点、标签与捐赠者 UI：Plus Jakarta Sans（OFL），字重 400/500/600/700
- 公顷数、碳吨数、赠款 USD 与幻灯片计数器：JetBrains Mono（OFL），字重 400/500

### 布局与动效
- 间距：桌面端为真正适配 16:9 视口的演示舞台，390px 移动端具备干净且滚动安全的响应式缩放，幻灯片内边距宽裕为 48px-64px，视觉密度克制（绝不出现文字墙）。
- 圆角：柔和的有机编辑式边框（12px 摄影框、8px 指标卡、胶囊形控制面板栏）。
- 动效：清晰的水平幻灯片交叉淡入淡出过渡，零突兀弹跳。
- 动效：实时交互式 SVG 环形图高亮与流畅的赠款计算器数字反馈。
- 动效：键盘快捷键提示浮层，并完全遵循 prefers-reduced-motion。
- 图像：六张风格统一的暖色阳光纪实摄影：黄金时刻红树林河口航拍主视觉、海岸苗圃中双手栽种红树幼苗、野外海洋生态学家测量潮水清澈度、修复后翡翠色海岸线上的手工木船、海岸村庄合作社分拣种子桌，以及宁静的暮色河口地平线。

## 页面与区块
### [ORG_NAME] — 年度影响力与筹款演示文稿（`index.html`）
1. **演示界面框架栏与模态框（G 网格、N 演讲者备注 + 计时器、F 全屏、打印 PDF）** — 极简半透明顶部/底部演示控件（在 @media print 中隐藏）：[ORG_NAME] 徽标、幻灯片计数器（`01 / 11`）、网格（`G`）、备注（`N`，切换演讲者备注抽屉，含开始/暂停/重置计时器）、全屏（`F`）和 `Print / Save PDF` 的快捷按钮，外加微妙的 Tidal Terracotta 底部进度条和左右边缘点击区域。
   布局：固定低调的浮动 HUD，干净地框住居中的 16:9 幻灯片舞台，不遮挡幻灯片文案。
   动效：网格概览和备注抽屉采用清晰的模态淡入效果。
2. **幻灯片 01–04：封面、海岸危机、我们的修复模型与影响数字** — 幻灯片 01（封面）：深红树林青（Deep Mangrove Teal）全出血分屏，配图 ./images/hero-estuary.webp、[ORG_NAME] 标志、Fraunces 展示级 H1（[DECK_TITLE]）、[REGION] 与 [CAMPAIGN_GOAL] 眉题。幻灯片 02（海岸危机）：3 张鲜明的量化脆弱性卡片（42% 红树林冠层丧失、$18B 年度风暴损失、14M 海岸线家庭受威胁），配图 ./images/shoreline-skiff.webp。幻灯片 03（社区主导模型）：3 步修复循环（本地苗圃 → 水文再湿润 → 5 年卫星与实地验证），配图 ./images/nursery-seedlings.webp。幻灯片 04（已验证影响记分板）：4 个超大 Fraunces KPI 磁贴（4,820 Hectares Restored、3.1M Native Saplings、1,460 Local Steward Jobs、91% 3-Year Survival Rate）。
   布局：每张幻灯片严格按单一 16:9 画幅构图，照片与文字之间的负空间均衡，零溢出。
   动效：平滑的幻灯片过渡。
3. **幻灯片 05–07：交互式赠款影响计算器、透明资金分配与生态科学** — 幻灯片 05（交互式赠款影响计算器）：标志性交互幻灯片 — 将赠款金额从 $5,000 滑动到 $250,000（或点击 $15k Village Nursery / $50k Estuary Corridor / $150k Basin Anchor 预设），动态计算 Hectares Restored、Saplings Planted、Steward Work-Days Funded 和 Households Buffered。幻灯片 06（透明资金分配）：交互式 SVG 环形图（84% Field Restoration & Local Payroll、9% Field Science & eDNA Monitoring、7% Governance & Audit）— 点击任一分段会更新右侧经审计的明细账目。幻灯片 07（实地验证与科学）：分屏视觉幻灯片，配图 ./images/field-ecologist.webp 和 3 项可验证的监测指标（Drone Lidar Canopy、Tidal Salinity Logs、Open Public Ledger）。
   布局：16:9 双栏交互式工作台，移动端触控目标舒适，在 1440x900 下清晰可读。
   动效：响应式滑块与 SVG 分段选择。
4. **幻灯片 08–11：社区守护者聚焦、3 年路线图、捐赠层级与承诺行动号召** — 幻灯片 08（社区守护者）：编辑式肖像跨页，配图 ./images/community-cooperative.webp，附 2 段扎根于现实的虚构本地苗圃负责人引述和家庭收入提升指标。幻灯片 09（3 年流域路线图）：简洁的 3 阶段水平 SVG 里程碑轨道（Phase I: 1,200 ha Expansion → Phase II: 6 Regional Seed Banks → Phase III: Self-Sustaining Coastal Endowment）。幻灯片 10（捐赠合作伙伴层级）：3 个简洁的机构栏目（Estuary Ally $25k+、Watershed Partner $75k+、Basin Anchor $200k+），带交互式“Select Tier”高亮。幻灯片 11（加入行动）：明亮的收尾幻灯片，以 ./images/twilight-horizon.webp、[CAMPAIGN_GOAL]、交互式 Pledge Interest 抽屉（持久化于 localStorage）和直接联系方式 [DONOR_EMAIL] 为锚点。
   布局：16:9 均衡的编辑式收尾弧线；@media print 以横向 A4/Letter 每页一张干净渲染全部 11 张幻灯片。
   动效：简洁的层级选择与承诺确认模态框。

## 资源
- 图片：将 https://media.vibefather.ai/assets/621e429b-2648-4041-96bb-f395a94fbd39/hero-estuary.webp 下载到 public/images/hero-estuary.webp —— 黄金时刻航拍编辑风格照片，郁郁葱葱的翡翠色海岸红树林水道与平静的绿松石色潮水交汇（Slide 01 Cover）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/621e429b-2648-4041-96bb-f395a94fbd39/nursery-seedlings.webp 下载到 public/images/nursery-seedlings.webp —— 温暖阳光下的特写纪实照片，成排生机勃勃的幼嫩绿色红树幼苗生长在露天海岸苗圃的可降解编织盆中（Slide 03）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/621e429b-2648-4041-96bb-f395a94fbd39/shoreline-skiff.webp 下载到 public/images/shoreline-skiff.webp —— 温暖的编辑风格照片，一艘传统手工木制小艇在低潮时静静停泊在茂密的海岸红树林根系旁，笼罩在柔和的晨雾中（Slide 02）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/621e429b-2648-4041-96bb-f395a94fbd39/field-ecologist.webp 下载到 public/images/field-ecologist.webp —— 阳光下的纪实照片，一位虚构的海岸野外生物学家戴着宽檐亚麻遮阳帽，沿着清澈的浅潮汐溪流查看幼嫩的红树叶（Slide 07）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/621e429b-2648-4041-96bb-f395a94fbd39/community-cooperative.webp 下载到 public/images/community-cooperative.webp —— 温暖的纪实照片，海岸村庄合作社成员在斑驳的棕榈树荫下，于编织芦苇席上分拣刚采收的红树繁殖体（Slide 08）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：将 https://media.vibefather.ai/assets/621e429b-2648-4041-96bb-f395a94fbd39/twilight-horizon.webp 下载到 public/images/twilight-horizon.webp —— 宁静的宽幅编辑风格风景照片，修复后的海岸湿地河口在镜面般平静的水面上倒映着温暖的琥珀色与青绿色黄昏云霞（Slide 11 Closing）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图标：lucide-react（ISC），用于幻灯片箭头、网格概览、演讲者备注、计时器、全屏、打印机、叶子、水滴和爱心图标。
- 字体：通过 @fontsource/fraunces、@fontsource/plus-jakarta-sans 和 @fontsource/jetbrains-mono 自托管（均为 OFL-1.1）。

## 不要做的事
- 不要引用任何真实的环保非政府组织、真实的保护基金会或可识别的真实人物。
- 不要在任何一个 16:9 幻灯片中塞满密集的段落；保持幻灯片文字简洁、易扫读，并与视觉锚点保持平衡。
- 不要在演示文稿或打印输出中的任何位置渲染 'Template by VibeFather' 或任何 VibeFather 水印。
- 不要使用像 href='./' 这样的裸目录链接——每个内部链接必须是 '#slide-N' 或 './index.html'。
- 不要加载外部 CDN 字体、外部图片 URL 或真实的捐款结账 API；dist/ 中不要有 source maps。
- 不要在幻灯片或页脚上显示版权年份或具体日历年。

---
— Prompt by VibeFather · https://vibefather.ai/t/nonprofit-impact-fundraising-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
