> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动态数据图表动效套件

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余规范保持不变。

## 简介
为「[STUDIO_NAME]」构建一个清晰严谨的出版级 **12 模块确定性动态数据可视化工作室**，默认图表主标题为「[CHART_HEADLINE]」（核心指标呼出为「[HERO_STAT]」）。采用三栏式动效工作站布局，内置 **12 款确定性 60fps 动态图表模块**，全部基于高 DPI HTML5 Canvas 锐利渲染：(1) **动态条形图竞赛（Animated Bar Race）**（顺滑排名交换与实时数值计数器）；(2) **多系列折线绘制入场（Multi-Series Line Draw-In）**，配以动态端点徽标；(3) **堆叠面积增长曲线（Stacked Area Growth Curve）**；(4) **径向同心进度环（Radial Concentric Progress Rings）**；(5) **编辑风环形占比图（Editorial Donut Breakdown）**，带引导线注释；(6) **超大主视觉 KPI 里程碑计数器（Big Hero KPI Milestone Counter）**（以 `[HERO_STAT]` 呈现里程表滚轮数字 + 迷你走势折线）；(7) **前后对比瀑布增量图（Before / After Waterfall Delta Chart）**；(8) **散点气泡相关性呈现（Scatter Bubble Correlation Reveal）**；(9) **动态斜率对比图（Animated Slope Comparison Graph）**；(10) **百点华夫格百分比矩阵（100-Dot Waffle Percentage Grid）**；(11) **水平发散基准对比柱（Horizontal Diverging Benchmark Bars）**；(12) **时间轴里程碑节点序列（Timeline Milestone Node Sequence）**。内置实时行内数据编辑器（直接修改标签与数值，即可即时预览动态图表刷新）、主题切换器（`编辑暖纸 / 曜黑导播 / 透明 Alpha`）、`16:9 / 9:16` 画幅切换、可拖拽的 0–4 秒播放头、**导出 60fps WebM 与 2x PNG**，以及 **HTML+GSAP / Remotion TSX / AI 提示词** 复制标签页。

- 受众：数据新闻记者、科普与财经解说视频创作者、制作路演视频的创业者，以及 Remotion/HyperFrames 创作者。
- 目标：在数秒内将原始数字转化为广电级动态数据图形，支持确定性视频与代码导出。
- 语气：兼具《金融时报》与《经济学人》般的编辑清晰度与精密动效工程质感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/instrument-serif (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入并自托管全部 `@fontsource` 字体包；零外部字体或 CDN 请求。
  - 架构拆分为 18 个以上模块化文件，覆盖 `src/motion/`（`chartBlocks.ts` 12 个纯确定性 `renderChartAt(ctx, w, h, t, data, theme)` 渲染器、`defaultDatasets.ts` 可编辑示例数据集、`codeExport.ts` GSAP/Remotion 生成器）、`src/export/`（`capture.ts` WebM 与 2x PNG 录制导出）以及 `src/components/`（`ChartSidebar.tsx`、`CanvasStage.tsx`、`DataInspector.tsx`）。
  - 播放头初始位置设为 `t = 0.78`，确保首屏定格截图时全部柱条、曲线与标注均已清晰呈现。
  - 在任何可复制代码片段（HTML+GSAP / Remotion TSX / CSS）中，始终使用干净的 ESM 包导入语句（例如 `import gsap from 'gsap'` 或 `import { useCurrentFrame, interpolate } from 'remotion'`），绝不在源码任何位置写入外部 CDN URL（禁止出现 jsdelivr、unpkg、cdnjs 或 fonts.googleapis 字符串）。
  - 零控制台报错、零公历年份、零受保护商标品牌名、零 `<a href='./'>` 链接。确保在 1440x900 桌面端与 390x844 移动端视口下均具备利落的响应式布局。

## 变量
- [STUDIO_NAME] — 工作室品牌名称（默认：「数影图表」）。顶栏工作室名称
- [CHART_HEADLINE] — 默认图表主标题（默认：「季度开发者采用趋势」）。渲染在图表画布内的主标题
- [HERO_STAT] — 核心 KPI 指标数字（默认：「340万+」）。主视觉里程碑数据
- [CREDIT] — 在页脚保留一个轻量的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/animated-data-charts-motion-kit（默认：是；删除此行即可移除）

「页面与区块」中的示例文案均基于默认值编写。如你替换了变量值，请按同等篇幅、语气与结构重写所有标题、段落、标签与画面内容；布局、配色、字体与动效保持原规范不变。
请将全部文案、素材路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名索引，便于后续无需修改组件即可替换内容。

## 设计规范
### 色彩
- 刊物暖米白 `#F6F1E7` — 温润出版纸质舞台主题背景
- 导播深墨黑 `#0B1018` — 深色工作站外框与暗色舞台模式
- 炭黑排印 `#18181B` — 浅色纸面上的锐利图表标题与坐标轴刻度
- 信号青绿 `#0D9488` — 主数据系列填充色
- 编辑珊瑚红 `#E1523D` — 基准对比高亮数据系列
- 赭石琥珀金 `#D97706` — 第三数据系列强调色

### 字体排版
- 展示标题：Instrument Serif (OFL)，字重 400
- 正文内容：Inter (OFL)，字重 400/500/600
- 等宽数据：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：均衡的三栏式动效工作站布局，图表画布预留 24px 边距安全区。
- 圆角：监视器外框圆角 14px，检查器输入框与数据行圆角 8px。
- 动效：纯确定性缓动生长曲线、错落柱体弹射与平滑插值滚动数字计数器
- 视觉与图像：纯高清 Canvas 数据图形、等宽表格数字与编辑级极细线条；零外部图片。

## 页面与区块
### 动态数据图表动效套件（`index.html`）
1. **12 款图表模块选择器** — 左侧预设画廊，完整覆盖 12 种动态数据叙事图表类型。
   布局：左侧 260px 边栏
2. **实时 Canvas 监视器与时间轴** — 居中的 16:9/9:16/透明 Alpha 预览监视器，配以帧级精准拖拽轴与播放/循环开关。
   布局：居中自适应监视器
3. **数据表编辑、导出与代码面板** — 支持行内编辑标签与数值、主题切换器、WebM/PNG 导出及 GSAP/Remotion 代码复制。
   布局：右侧 310px 属性检查器

## 素材
- 字体：通过 Vite 本地打包自托管的 `@fontsource` OFL 开源字体。
- 图标：锐利的 `lucide-react` ISC 矢量图标，搭配纯程序化 Canvas/WebGL/SVG 动效渲染。

## 禁忌事项
- 严禁包含任何外部 CDN URL（jsdelivr、unpkg、cdnjs、fonts.googleapis），即使在可复制的代码字符串内亦不可出现。
- 严禁使用真实注册商标公司/产品名称或公历年份。
- 严禁在帧渲染逻辑中使用无种子的 `Math.random()`；所有动效模块必须是关于时间 `t` 的纯确定性函数。
- 严禁出现坐标轴文字重叠或未格式化的冗长浮点数；每个刻度数值必须采用等宽数字（tabular numerals）规范格式化。

---
— 提示词由 VibeFather 原创 · https://vibefather.ai/t/animated-data-charts-motion-kit · CC BY-NC 4.0（非商业免费使用；商业用途需 VibeFather Pro 授权）· 版权移除申请：https://vibefather.ai/takedown
