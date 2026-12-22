> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# UX 研究洞察报告演示文稿

严格按照以下说明构建此网站。仅替换其中的 [VARIABLES] 为你自己的内容，其余细节全部保留。

## 简介
由 [RESEARCH_LEAD] 主导、围绕 [PRODUCT_NAME] 结账流程重构研究（[PARTICIPANT_COUNT]）打造的温暖触感研究实验室风格 11 页 16:9 UX 研究洞察与可用性测试汇报演示文稿。视觉体系融合研究工作室奶油白（#FAF8F4）、洁净综合洞察卡片白（#FFFFFF）、观察石墨黑（#191B1F）、阻滞陶土红（#D45B3E）、任务达成青绿（#1D7A72）与洞察赭石黄（#D99B26），配以 Space Grotesk + DM Sans + JetBrains Mono 清晰层级。全套 11 页 16:9 幻灯片脉络分明、一目了然：（01）研究项目封面（[PRODUCT_NAME]、[STUDY_TITLE]、[RESEARCH_LEAD]、[PARTICIPANT_COUNT]）；（02）核心研究问题与验证假设；（03）研究方法与受访者队列构成（主持人引导任务拆分 + 设备与经验分布条形图）；（04）核心任务完成率、任务耗时与 SUS 可用性评分卡（原型测试由 68% 提升至 91%）；（05）标志性交互幻灯片——结账可用性漏斗与痛点严重度探索器（可切换用户分群：全部用户 / 首次移动端用户 / 复购桌面端用户 / 快捷钱包用户，并点击 5 个结账步骤中的任意一步——购物车核对 → 收货地址 → 配送时效 → 支付信息录入 → 订单确认——实时查看 SVG 完成流失率 %、平均停留秒数、P0/P1 严重度标签、受访者原话摘录及推荐 UI 改进方案）；（06）三大核心痛点与便利贴式原话证据卡；（07）移动端 vs 桌面端可用性差距矩阵；（08）机会规模测算与预期结账转化率提升 SVG 图表；（09）优先级行动路线图（即刻快赢项 / 下个迭代冲刺 / 底层结构重构，不含任何公历年份）；（10）原型复测验证提升差值；（11）研究资料库与研究咨询台（[RESEARCH_EMAIL]），内置一键打印导出 PDF 按钮。具备完备的演示者人机交互支持：方向键/空格键/Home/End 翻页、移动端滑动切换、底部进度条、G 键缩略图总览网格、N 键演讲者备注与实时计时器、F 键全屏演示，以及 @media print 16:9 横版 PDF 导出样式。

- 目标受众：UX 研究员、产品设计师、产品经理以及向产品管理层汇报可用性测试成果的转化率优化（CRO）负责人。
- 核心目标：将零散繁杂的用户访谈记录提炼为令人印象深刻、论据扎实的交互式汇报演示文稿，让利益相关方现场按用户分群剖析流程痛点。
- 语调风格：富有同理心、利落清晰、重观察且证据先行——富有触感的 UX 研究实验室与高管决策清晰度的交汇。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/dm-sans (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将全部 11 页幻灯片文案、各分群漏斗数据、受访者原话摘录与演讲者备注集中维护在 src/content.ts 中。
  - 编写专属 @media print 打印样式表，隐藏界面操控条，使全部 11 页 16:9 幻灯片干净利落地按每页一幅横版输出。

## 变量
- [PRODUCT_NAME] — 被研产品或应用名（默认：「卡特市集」）。虚构电商或 SaaS 产品名称
- [STUDY_TITLE] — UX 研究课题标题（默认：「移动端结账痛点与体验重构研究」）。精炼的研究报告主标题
- [RESEARCH_LEAD] — 首席研究员署名（默认：「陈望舒 · 资深 UX 研究员」）。虚构研究员姓名与头衔
- [PARTICIPANT_COUNT] — 样本量徽章（默认：「n = 36 场一对一引导测试」）。受访者人数与研究方法
- [RESEARCH_EMAIL] — 研究团队联系邮箱（默认：「uxr@cartwright.example」）。虚构研究团队邮箱
- [CREDIT] — 在页脚保留一处小号“Template by VibeFather”链接指向 https://vibefather.ai/t/ux-research-findings-insights-deck（默认：是；删除此行即可移除）

“页面与区块”中的文案按默认值撰写。若你的变量值不同，请按相同字数、语气和结构重写每一处标题、段落、标签与配图描述。布局、色彩、排版与动效保持原规范不变。
将全部文案、图片路径与链接统一存放在单一内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续替换内容而无需修改组件代码。

## 设计规范
### 色彩
- 暖调研究工作室奶油白 `#FAF8F4` — 亲和舒适的主 16:9 幻灯片画布底色
- 洁净洞察卡片白 `#FFFFFF` — 抬升洞察卡片、漏斗舞台与受访者原话卡片底色
- 观察石墨黑 `#191B1F` — 高对比主标题与核心正文墨色
- 阻滞陶土红 `#D45B3E` — 关键 P0 级可用性流失点与错误警示高亮色
- 任务达成青绿 `#1D7A72` — 已完成漏斗步骤、SUS 评分提升与进度条主色
- 洞察赭石黄 `#D99B26` — 受访者原话标签与 P1 级预警徽章色

### 排版
- 清晰现代的幻灯片主标题与核心研究数据：Space Grotesk (OFL)，字重 500/600/700
- 受访者原话、洞察正文与演讲者备注：DM Sans (OFL)，字重 400/500/600
- 样本量（n=36）、任务耗时秒数、SUS 评分与页码索引：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：1440x900 视口下居中呈现 16:9 洞察合成舞台，卡片间距充裕、视觉层级一目了然；390x844 移动端纵向排版整洁适配。
- 圆角：富有触感的 6px-8px 研究卡片圆角，搭配锐利 1px 描边。
- 动效：在第 05 页切换用户分群时呈现平滑的 SVG 漏斗柱状过渡，页间采用轻柔淡入淡出并严格遵循 prefers-reduced-motion。
- 图像视觉：纯代码绘制的交互式 SVG 结账可用性漏斗、受访者队列分布条形图、转化率提升图表与触感便利贴原话卡片——零外部照片。

## 页面与区块
### [PRODUCT_NAME] — [STUDY_TITLE]（`index.html`）
1. **极简演示者控制条与快捷键** — 右上角工具栏（总览网格 'G'、演讲者备注 'N'、全屏 'F'、打印 PDF）+ 底部青绿进度轨，配备上一页/下一页按钮与 '01 / 11' 页码计数器。全面支持键盘快捷键（方向键/空格/Home/End/G/N/F）与移动端左右滑动。
   布局：不喧宾夺主的外围工具条，轻盈环绕 16:9 主画布。
   动效：利落的细线进度指示。
2. **11 页 UX 研究洞察 16:9 幻灯片** — 十一页干练清晰的汇报幻灯片：01 封面（[PRODUCT_NAME]、[STUDY_TITLE]、[RESEARCH_LEAD]、[PARTICIPANT_COUNT]）、02 研究目标与核心假设、03 研究方法与受访者队列配比、04 任务完成率与 SUS 评分卡、05 标志性交互结账可用性漏斗与痛点探索器（分群切换 + 可点击 5 步 SVG 漏斗，实时联动刷新流失率 %、平均耗时秒数、严重度、受访者原话与 UI 改进建议）、06 三大核心痛点原话墙、07 移动端 vs 桌面端差距矩阵、08 机会规模测算与转化提升 SVG 图表、09 优先级行动路线图（不含公历年份）、10 原型复测验证差值、11 研究资料库与咨询台（[RESEARCH_EMAIL]）+ 打印 PDF 按钮。
   布局：在 1440x900 下严格以 16:9 主舞台完整落幅；在 390x844 下自适应呈现洁净纵向布局。
   动效：交互式分群切换与步骤点选联动。
3. **总览网格（G）、演讲者备注（N）与打印 CSS** — 紧凑的缩略图切页网格、带实时汇报计时器的演讲者备注控制台，以及让 11 页幻灯片逐页横版精美输出的 @media print 16:9 样式表。
   布局：简洁浮层，支持按 Esc 键一键关闭。
   动效：柔和淡入淡出。

## 素材
- 图片：纯代码绘制（SVG）：交互式 5 步可用性漏斗图、受访者队列构成柱状图以及原型复测对比条形图。
- 图标：使用 lucide-react (ISC) 提供 search、users、alert-triangle、check-circle、message-square、chevron-left、chevron-right、layout-grid、sticky-note、maximize、printer 与 x 图标。
- 字体：通过 @fontsource/space-grotesk、@fontsource/dm-sans 与 @fontsource/jetbrains-mono 本地自托管（均为 OFL-1.1 协议）。

## 禁忌事项
- 严禁提及任何真实 UX 工具或公司名称（如 Figma、Miro、Maze、Dovetail、UserTesting、Shopify、Stripe、Amazon）。
- 严禁在幻灯片或页脚任意位置出现具体公历年份。
- 严禁在站内任意位置渲染 'Template by VibeFather' 或任何 VibeFather 水印。
- 严禁使用裸目录链接（如 href='./'）—— 所有站内链接必须指向 '#section' 或 './index.html'。

---
— Prompt by VibeFather · https://vibefather.ai/t/ux-research-findings-insights-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
