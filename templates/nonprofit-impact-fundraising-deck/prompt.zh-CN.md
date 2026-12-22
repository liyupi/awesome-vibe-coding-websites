> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 非营利组织影响力筹款演示文稿

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为活跃于 [REGION] 的虚构海岸红树林与蓝碳生态修复非营利组织 [ORG_NAME] 打造的 11 页 16:9 互动年度影响力报告与捐赠筹款演示文稿。严格遵循高管级幻灯片工程标准：完整支持键盘导航（`←`/`→`/`Space`/`Home`/`End`）、触控滑动、点击边缘翻页、克制的底部进度条与页码计数（`01 / 11`）、`G` 缩略图总览网格、`N` 演讲者备注抽屉（内置实时计时器）、`F` 全屏模式，以及专用 `@media print` 打印样式表，自动隐藏界面外框并按每页一屏精准输出 16:9 演示页。视觉匠艺融合温润纪实摄影（6 张风格统一的日光海岸实景摄影）、克制排版与两页真正实用的互动数据页：其一为「互动资助影响力计算器」（将资助金额从 $5,000 滑动至 $250,000，或一键选择村落苗圃 / 流域廊道 / 盆地基石预设，实时测算可修复海岸公顷数、本土红树幼苗种植量、当地管护员工作天数与预计风暴潮缓冲受益家庭）；其二为「透明资金分配互动 SVG 环形图」（点击扇区——84% 一线生态修复、9% 生态监测科研、7% 核心治理与审计——右侧同步检视经审计的明细科目）。

- 目标受众：环保非营利组织、气候保育基金会、慈善捐赠总监及影响力资助团队。
- 建设目标：在令人过目难忘的浏览器原生演示文稿中，引领机构捐赠人与家族基金会从真切的情感紧迫感迈向可验证的生态问责与捐赠承诺。
- 风格基调：温润纪实尊严、严谨生态科学、透明财务受托精神。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/fraunces (400, 500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部 11 页幻灯片数据、演讲备注、资助影响力换算系数、资金分配环形图扇区明细、社区故事、三年里程碑与捐赠伙伴等级统一存放在 src/content.ts 中。
  - 将全部 6 张生成摄影图片下载至 public/images/，并通过 ./images/<file> 相对路径引用。

## 变量
- [ORG_NAME] — 非营利组织名称（默认：「潮向共护联盟」）。虚构海岸生态修复非营利组织名称
- [REGION] — 生态修复流域（默认：「印太潮汐河口湿地」）。虚构海岸生态运营区域
- [DECK_TITLE] — 封面主标题（默认：「重塑生机海岸线，从每一处河口起步。」）。6–10 词（中文约 12–20 字）编辑级演示封面标题
- [CAMPAIGN_GOAL] — 筹款募资目标（默认：「$3.6M 海岸修复基金」）。本次筹款计划目标金额
- [DONOR_EMAIL] — 捐赠合作邮箱（默认：「grants@tideward.example」）。虚构捐赠伙伴联系邮箱
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/nonprofit-impact-fundraising-deck（默认：是；删除本行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步重写每一处标题、段落、标签与配图描述——保持相同的篇幅、语气与结构；布局、配色、字体与动效则严格按规范保留。
请将所有文案、图片路径与链接集中在单一内容文件中（例如 `src/content.ts`），按区块分键管理，以便日后无需改动组件即可替换内容。

## 设计规范
### 色彩
- 海岸石灰岩 `#F6F2E9` — 主暖调编辑幻灯片画布底色
- 深红树林青 `#123B35` — 封面背景、高对比度排版主墨色与激活控制栏
- 潮汐赤陶 `#C4623B` — 暖色捐赠人高亮、激活进度条与主行动按钮强调色
- 海藻叶鼠尾草 `#4D8A6B` — 生态增长指标、图表扇区与修复公顷数指示色
- 暖沙表面 `#EAE3D4` — 次级数据卡片、计算器面板与演讲备注托盘
- 河口墨黑 `#1A2522` — 石灰岩浅色幻灯片上的清晰易读正文文字

### 排版
- 编辑级衬线幻灯片标题与核心引语：Fraunces (OFL)，字重 400/500/600/700
- 易扫读要点、标签与捐赠人界面：Plus Jakarta Sans (OFL)，字重 400/500/600/700
- 公顷数、碳汇吨数、资助美元金额与页码计数：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：桌面端采用真正适配视口的 16:9 演示舞台，390px 移动端具备流畅防溢出的响应式缩放；每页保留 48px–64px 阔绰内边距并严格控制视觉密度（绝不堆砌大段文字墙）。
- 圆角：柔和有机编辑框架（12px 摄影画框、8px 指标卡片、胶囊式演示控制条）。
- 动效：利落的水平滑动淡入淡出翻页过渡，杜绝突兀弹跳。
- 动效：实时交互式 SVG 环形图扇区高亮与流畅的资助计算器数字跳变反馈。
- 动效：键盘快捷键轻提示浮层，并全面遵循 prefers-reduced-motion。
- 影像：六张统一暖调日光纪实摄影：黄金时刻航拍红树林河口湿地（封面）、海岸苗圃中悉心培育的红树林幼苗、野外海洋生态学者观测潮汐水质、停泊于翠绿修复岸线的手工木舟、沿海村落合作社在椰林树影下分拣胚轴种子，以及镜面般宁静的暮色河口天际线。

## 页面与区块
### [ORG_NAME] — 年度影响力与筹款演示文稿 (`index.html`)
1. **演示外框控制条与弹窗（G 总览网格、N 演讲备注与计时器、F 全屏、打印 PDF）** — 极简半透明顶部/底部演示控件（在 @media print 中自动隐藏）：[ORG_NAME] 徽标、页码计数器（`01 / 11`）、总览网格（`G`）、演讲备注（`N` 展开带开始/暂停/重置计时器的备注抽屉）、全屏（`F`）与 `打印 / 导出 PDF` 快捷按钮，配以细腻的潮汐赤陶底部进度条及左右边缘点击翻页热区。
   布局：低存在感固定悬浮 HUD，利落框住居中 16:9 演示舞台，绝不遮挡幻灯片正文。
   动效：总览网格与演讲备注抽屉采用干脆利落的淡入淡出过渡。
2. **Slides 01–04：封面、海岸危机、社区主导修复模式与影响力成绩单** — Slide 01（封面）：深红树林青全出血分割布局，呈现 ./images/hero-estuary.webp、[ORG_NAME] 徽标、Fraunces 展示主标题（[DECK_TITLE]）以及 [REGION] 与 [CAMPAIGN_GOAL] 眉标。Slide 02（海岸危机）：3 张直击痛点的量化脆弱性卡片（42% 红树林冠层流失、$18B 年均风暴灾损、1,400 万户岸线家庭面临风险），配以 ./images/shoreline-skiff.webp。Slide 03（社区主导修复模式）：三步修复闭环（本地社区苗圃 → 水文复湿修复 → 5 年卫星与实地核验），配以 ./images/nursery-seedlings.webp。Slide 04（实证影响力成绩单）：4 枚超大字号 Fraunces KPI 卡片（4,820 公顷已修复湿地、310 万株本土红树幼苗、1,460 个当地管护岗位、91% 三年成活率）。
   布局：每一页严格按单帧 16:9 构图，图文留白均衡且零内容溢出。
   动效：流畅沉稳的切页过渡。
3. **Slides 05–07：互动资助影响力计算器、透明资金分配与野外生态科研** — Slide 05（互动资助影响力计算器）：标志性互动核心页——将资助金额从 $5,000 滑动至 $250,000（或一键点击 $15k 村落苗圃 / $50k 河口廊道 / $150k 流域基石预设），实时动态测算修复公顷数、种植红树幼苗株数、资助管护员工作日数与风暴缓冲受益户数。Slide 06（透明资金分配）：可交互 SVG 环形图（84% 一线生态修复与本地薪酬、9% 野外科研与 eDNA 环境基因监测、7% 机构治理与独立审计）——点击任意扇区即可实时刷新右侧经审计的明细账目。Slide 07（野外核验与生态科学）：分栏视觉页呈现 ./images/field-ecologist.webp 与 3 项可公开核验的监测指标（无人机激光雷达冠层测绘、潮汐盐度连续日志、公开透明数据账本）。
   布局：16:9 双栏互动工作台，在移动端提供舒适触控热区，在 1440x900 桌面端保持晶莹易读。
   动效：响应灵敏的滑块反馈与 SVG 扇区选中高亮。
4. **Slides 08–11：社区管护者群像、三年流域路线图、捐赠伙伴等级与认捐倡议** — Slide 08（社区管护者）：编辑级人物跨页，以 ./images/community-cooperative.webp 搭配两位虚构本地苗圃负责人的真挚引语与家庭增收实绩指标。Slide 09（三年流域路线图）：清晰的三阶段横向 SVG 里程碑轨道（第一阶段：扩增 1,200 公顷 → 第二阶段：建成 6 座区域种子库 → 第三阶段：建立自持型海岸永续基金）。Slide 10（捐赠伙伴等级）：三栏机构合作阶梯（河口同行者 $25k+、流域伙伴 $75k+、盆地基石 $200k+），支持交互式「选择等级」高亮联动。Slide 11（携手加入行动）：光晕温润的收尾页，以 ./images/twilight-horizon.webp 与 [CAMPAIGN_GOAL] 锚定视觉，内置持久化至 localStorage 的「认捐意向抽屉」与直联邮箱 [DONOR_EMAIL]。
   布局：16:9 均衡编辑收尾弧线；@media print 以横向 A4/Letter 精准输出全部 11 页，每页一屏。
   动效：清晰的等级选中反馈与认捐确认弹窗。

## 素材
- 图片：下载 https://media.vibefather.ai/assets/621e429b-2648-4041-96bb-f395a94fbd39/hero-estuary.webp 至 public/images/hero-estuary.webp — 黄金时刻航拍编辑摄影：郁郁葱葱的翠绿海岸红树林水道与静谧碧绿潮汐水面交汇（第 01 页封面）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：下载 https://media.vibefather.ai/assets/621e429b-2648-4041-96bb-f395a94fbd39/nursery-seedlings.webp 至 public/images/nursery-seedlings.webp — 温暖日光近景纪实摄影：露天海岸苗圃中一排排生机勃勃的红树幼苗在可降解编织盆中茁壮成长（第 03 页）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：下载 https://media.vibefather.ai/assets/621e429b-2648-4041-96bb-f395a94fbd39/shoreline-skiff.webp 至 public/images/shoreline-skiff.webp — 暖调编辑摄影：清晨薄雾退潮时分，一艘传统手工木舟静静停泊在茂密海岸红树根系旁（第 02 页）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：下载 https://media.vibefather.ai/assets/621e429b-2648-4041-96bb-f395a94fbd39/field-ecologist.webp 至 public/images/field-ecologist.webp — 日光纪实摄影：一位头戴宽檐亚麻遮阳帽的虚构海岸野外生物学家正于清澈浅潮溪畔仔细观察红树幼叶（第 07 页）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：下载 https://media.vibefather.ai/assets/621e429b-2648-4041-96bb-f395a94fbd39/community-cooperative.webp 至 public/images/community-cooperative.webp — 温暖纪实摄影：沿海村落合作社成员在斑驳棕榈树影下于编织芦苇席上分拣新采红树胚轴（第 08 页）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图片：下载 https://media.vibefather.ai/assets/621e429b-2648-4041-96bb-f395a94fbd39/twilight-horizon.webp 至 public/images/twilight-horizon.webp — 宁静宽幅编辑风景摄影：生态修复后的海岸河口湿地如明镜般倒映着琥珀与青蓝交织的黄昏云霞（第 11 页收尾）。由 VibeFather 使用 qwen-image-3.0-pro 生成，可随本模板再分发。
- 图标：使用 lucide-react (ISC) 提供的翻页箭头、网格总览、演讲备注、计时器、全屏、打印、树叶、水滴与爱心图标。
- 字体：通过 @fontsource/fraunces、@fontsource/plus-jakarta-sans 与 @fontsource/jetbrains-mono（均为 OFL-1.1）本地自托管加载。

## 禁忌事项
- 严禁提及任何现实中的环保 NGO、真实保育基金会或可辨识的真实人物。
- 严禁在任意 16:9 幻灯片中塞入冗长密集段落；保持幻灯片文案精炼易扫读，与视觉锚点均衡呼应。
- 严禁在演示文稿或打印输出的任何位置渲染「Template by VibeFather」或任何 VibeFather 水印。
- 严禁使用诸如 href='./' 之类的裸目录链接——所有站内链接必须使用 '#slide-N' 或 './index.html'。
- 严禁加载外部 CDN 字体、外部图片 URL 或真实捐赠结账 API；dist/ 目录中不得包含 source map。
- 严禁在幻灯片或页脚任何位置显示版权年份或具体公历年份。

---
— Prompt by VibeFather · https://vibefather.ai/t/nonprofit-impact-fundraising-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
