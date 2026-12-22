> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 对比信息图图表工作室

请严格按照以下说明构建此网站。用你的内容替换 [VARIABLES]，其余部分保持不变。

## 简介
面向创作者与创业者的虚构可视化数据卡片工作台 [BRAND]，提供出版级对比信息图与社交图表卡片制作体验。在桌面端 1440x900 首屏即刻呈现锐利的分屏工作室界面：（1）吸顶 56px 顶部操作栏，包含几何柱状图徽标 + [BRAND] 字标、4 个版式切换胶囊（基准柱状图 / 前后对比分栏 / 功能矩阵 / 指标网格）、画幅比例切换（16:9 社交与幻灯片 / 4:5 竖版长图 / 1:1 方形）、「导出 2x PNG」按钮（通过纯净无污染的离屏 HTML5 Canvas 2D 以 2 倍分辨率真实渲染当前信息图卡片）、「导出 SVG」按钮（下载干净的独立矢量 .svg 文件）以及持久化于 localStorage 的「已保存图表 (N)」抽屉按钮；（2）左侧实时数据与样式编辑栏（桌面端 400px，移动端 390px 切换为「编辑/预览」标签页），提供 4 套出版级卡片配色方案（瑞士纸白 / 黑曜开发 / 账本羊皮纸 / 植物板岩）、可编辑眉标（[DEFAULT_KICKER]）、卡片主标题（[DEFAULT_TITLE]）、副标题、来源脚注、「高亮胜出项」开关、单位后缀（`ms`、`%`、`x`、`$`）以及预填充真实感虚构基准数据的实时新增/编辑/排序/删除数据行（绝不留空）；（3）右侧实时出版画板舞台，按精确 16:9、4:5 或 1:1 比例渲染信息图卡片，具备干脆的编辑排版、等宽数字强调、增幅胶囊与出版装帧边框，随每次敲击键盘即时更新；（4）滑出式「已保存图表」抽屉，预置 3 张风格迥异的起始信息图（API 延迟基准测试、改版前后转化率提升、套餐功能矩阵）并持久化至 localStorage。

- 受众：独立开发者、SaaS 营销人员、技术博主、行业研究分析师以及在社交媒体和融资路演中发布高质量数据视觉的通讯作者。
- 目标：打造一款迅捷、零冗余的信息图生成器，其成品宛如顶级数据新闻编辑部出品，并可在完全离线环境下无损导出高清 2x PNG 或矢量 SVG。
- 调性：利落、理性分析、出版级成片、高信息密度——瑞士数据新闻编辑台与即时创作者工具的融合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/dm-sans（400、500、600）与 @fontsource/jetbrains-mono（400、500）。
  - 实现 src/lib/renderInfographicSvg.ts，为全部 4 种版式与 3 种画幅比例生成干净的自包含 SVG 字符串，供「导出 SVG」与「导出 2x PNG」（借助打包字体通过离屏 Canvas 以 2x DPI 绘制，零跨域污染）共用。
  - 在 src/content.ts 中集中管理起始基准数据集、4 套出版配色与版式配置，并将已保存的信息图持久化至 localStorage。

## 变量
- [BRAND] — 信息图工作室名称（默认值：「图印工坊」）。虚构的信息图与基准图表工作室名称
- [DEFAULT_KICKER] — 默认图表眉标（默认值：「延迟基准测试 · P99 冷启动」）。简短的大写数据分类标签
- [DEFAULT_TITLE] — 默认信息图主标题（默认值：「边缘 Worker 运行时将冷启动耗时降低 71%」）。有力的数据新闻风格主标题
- [DEFAULT_SOURCE] — 默认来源脚注（默认值：「来源：10,000 并发请求内部压测 · 数值越低越快」）。不含日历年份的写实数据口径脚注
- [STUDIO_EMAIL] — 支持联系邮箱（默认值：「hello@chartpress.example」）。虚构的工作室邮箱
- [CREDIT] — 在页脚保留一个轻巧的「Template by VibeFather」链接指向 https://vibefather.ai/t/comparison-infographic-chart-studio（默认值：yes；删除此行即可移除）

「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相同的篇幅、语气与结构重写每一条标题、段落、标签和配图说明；布局、色彩、字体和动效保持不变。
将所有文案、图片路径和链接统一存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/comparison-infographic-chart-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
