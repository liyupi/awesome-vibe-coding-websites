> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 企业年度产品发布会交互演示文稿

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
为 [BRAND] 构建一套采用「极简巨石网格（Stark Monolith Grid）」美学的 12 页 16:9 企业级交互式产品发布演示文稿，正式发布 [RELEASE_NAME]。完整支持键盘、触控滑动与点击翻页、底部进度条与页码计数、按 `G` 打开缩略图总览网格、按 `N` 打开演讲者备注与实时计时器、按 `F` 切换全屏模式、清晰的 16:9 `@media print` 一页一帧 PDF 打印导出，以及两页深度交互演示页（支持故障切换模拟的可点击分布式架构拓扑图与实时 ROI 及算力规模滑块模型）。

- 目标受众：技术创始人、CTO、企业架构师与 B2B 产品负责人，需直接在浏览器中或通过导出 PDF 呈现年度平台发布、董事会汇报与客户主题演讲。
- 核心目标：交付一套克制低密度、极具权威感的高管级演示文稿，以超大指标数字、工程架构图与现场可交互测算模型掌控全场，突破传统静态幻灯片局限。
- 品牌调性：建筑感、干脆利落、笃定且具瑞士平面编辑气质——零营销空话、克制文本密度与直击要害的工程遥测数据。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/archivo (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保演示文稿可在静态对象存储下干净运行且不生成 source map。
  - 在 `src/main.tsx` 中引入自托管字体权重：`@fontsource/archivo`（600、700、800）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）；严禁外链外部字体 CDN。
  - 在 Tailwind 中配置字体家族：`display`（`'Archivo', sans-serif`）、`sans`（`'Inter', sans-serif`）与 `mono`（`'JetBrains Mono', monospace`），并对指标与计时器启用 `tabular-nums`。
  - 将全部 12 页的标题、核心指标、演讲者备注、架构节点参数、基准测试序列与 ROI 默认参数集中存放在 `src/content.ts`，以便在单文件内快速定制整套演示。
  - 在 `src/index.css` 中编写专属 `@media print` 打印样式表，声明 `@page { size: 16in 9in; margin: 0; }`，隐藏全部演示控制栏、备注面板与总览浮层，并将全部 12 页以精确 16:9 比例按每页一帧顺序输出（`break-after: page`）。
  - 确保键盘快捷键（`ArrowLeft`、`ArrowRight`、`Space`、`Home`、`End`、`G`、`N`、`F`、`Escape`）在焦点位于输入框或范围滑块内时自动忽略，同时触控滑动手势在拖动滑块时主动让位。

## 变量
- [BRAND] — 企业品牌名称（默认值：「科瓦系统」）。虚构的 B2B 基础设施或科技企业名称。
- [RELEASE_NAME] — 核心发布版本名（默认值：「Kova Core v4」）。贯穿整场发布会的平台或版本代号。
- [KEYNOTE_TITLE] — 封面主标语（默认值：「零摩擦基础设施」）。展示在第 01 页封面的精炼核心主张。
- [SPEAKER_NAME] — 演讲者姓名与职务（默认值：「林若汐，首席架构师」）。展示在封面与演讲者备注面板的虚构高管信息。
- [PRIMARY_METRIC] — 核心可靠性或规模指标（默认值：「99.998% 多地域可用性」）。展示在第 02 页的头条佐证指标。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/enterprise-annual-product-keynote-deck（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案均按默认值编写。若你修改了变量值，请同步改写所有标题、段落、标签与图示文案——保持相近长度、语气与结构不变；布局、配色、字体与动效严格按规范执行。
请将全部文案、资源路径与链接按区块键名集中存放在单个内容文件（例如 `src/content.ts`）中，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/enterprise-annual-product-keynote-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
