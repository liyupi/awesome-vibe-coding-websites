> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 创始人年度报告编辑风演示文稿

严格按照下方规范构建此网站。请使用你的实际内容替换所有 [VARIABLES]，其余设计与技术细节保持不变。

## 简介
为「[COMPANY_NAME]」打造一套出版物级别的 **12 页编辑风年度报告与投资人主题演示文稿**，报告标题为「[REPORT_TITLE]」，重点突出「[ARR_FIGURE]」ARR 业绩（增长「[GROWTH_RATE]」）。采用温润典藏的编辑配色体系（`#F7F4EE` 纯棉暖纸、`#121514` 深森炭墨、`#0B6B4F` 机构祖母绿主强调色、`#C88A2E` 古铜黄铜金辅色），且全程不出现任何公历年份！整套演示具备严谨的 16:9 画幅构图、流畅克制的切页编排、核心页面的交互式数据可视化、全键盘导航（`←/→/Space/G/N`）、12 页缩略图总览抽屉、演讲者备注与演播计时面板、浅深主题切换（`纯棉暖纸` / `董事暗墨`），以及规范的 16:9 横版 `@media print` 样式——按下打印即可直接导出达到董事会汇报水准的 PDF 演示文稿：（01）专著封面（`[COMPANY_NAME]` · `[REPORT_TITLE]`）；（02）致股东公开信与 3 大里程碑；（03）核心财务快照（`[ARR_FIGURE]`、`[GROWTH_RATE]`、134% 净金额留存率 NDR、82% 毛利率）；（04）交互式季度 ARR 增长轨迹图（支持悬停浮层提示与分业务板块拆解切换）；（05）产品研发速率与核心架构交付；（06）客户群组留存热力图（Cohort Heatmap）；（07）交互式单位经济模型与回收期模拟器（可在问答环节实时拖动获客成本 CAC 与增购率滑块测算！）；（08）全球业务版图与企业级客户结构；（09）标杆客户案例（3 张编辑风实证卡片）；（10）战略路线图（未来 4 个季度——不含公历年份）；（11）资本配置效率与现金流跑道纪律；（12）结语愿景与联络落款页。

- 受众：创业公司创始人、CFO、投资者关系负责人以及承接董事会与年度报告项目的设计工作室。
- 目标：交付一套具备出版物级权威感的 16:9 交互式网页主题演讲稿，既支持现场实时演播，又可锐利导出为横版 PDF。
- 语气：兼具 Stripe Press 出版质感与瑞士财经专著风范：沉静权威、慷慨留白与严谨的等宽数字财务排版。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/instrument-serif (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入并自托管所有 `@fontsource` 字体包；零外部字体或 CDN 请求。
  - 规划 18+ 个模块化文件，分布于 `src/data/`（`reportSlides.ts` 12 页结构化数据与演讲者逐字备注）、`src/components/charts/`（`ArrTrajectoryChart.tsx`、`CohortHeatmap.tsx`、`UnitEconomicsSim.tsx` 交互式 SVG 可视化图表）以及 `src/components/`（`SlideFrame.tsx`、`DeckNavBar.tsx`、`OverviewGridModal.tsx`、`PresenterNotesDrawer.tsx`、`PrintAllSlides.tsx`）。
  - 内置整洁的 `@page { size: landscape; margin: 0; }` 打印样式，将全部 12 页幻灯片按一页一版完整清晰地输出。
  - 在任何可复制代码片段（HTML+GSAP / Remotion TSX / CSS）中，始终使用规范的 ESM 包导入语句（例如 `import gsap from 'gsap'` 或 `import { useCurrentFrame, interpolate } from 'remotion'`），严禁写入任何外部 CDN URL（源码中不得出现 jsdelivr、unpkg、cdnjs 或 fonts.googleapis 字符串）。
  - 零控制台报错、零公历年份、零真实注册商标名称、零 `<a href='./'>` 链接。确保在 1440x900 桌面端与 390x844 移动端视口下均具备清晰利落的响应式布局。

## 变量
- [COMPANY_NAME] — 公司名称（默认："经纬云际"）。展示在封面与页脚的公司名称
- [REPORT_TITLE] — 报告标题（默认："年度股东回顾报告"）。封面主标题（不含公历年份）
- [ARR_FIGURE] — 核心 ARR 指标（默认："¥9,800万"）。展示在第 3 页与第 4 页的核心营收数据
- [GROWTH_RATE] — 核心增长徽章（默认："+128% 同比"）。与 ARR 指标配对展示的同比增长徽章
- [CREDIT] — 在页脚保留一处小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/founder-annual-report-editorial-deck（默认：是；删除本行即可移除）

「页面与区块」中的示例文案均基于默认值编写。若你替换了自定义变量值，请同步改写所有标题、段落、标签与配图，保持相同的篇幅、语气与结构；布局、配色、字体与动效规范维持不变。
请将所有文案、图片路径与链接集中存放于单一内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需修改组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/founder-annual-report-editorial-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
