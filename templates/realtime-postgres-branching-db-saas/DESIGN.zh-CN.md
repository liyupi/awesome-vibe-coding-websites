---
name: "实时 Postgres 分支数据库 SaaS 官网"
name_en: "Realtime Postgres Branching DB SaaS"
rounded: "full"
colors:
  obsidian_void: "#06080B"
  graphite_panel: "#0D1117"
  blueprint_slate: "#131A24"
  electric_volt: "#C8FF2E"
  precision_cyan: "#38E8FF"
  signal_amber: "#FFB020"
  crisp_ink: "#F1F5F9"
  muted_telemetry: "#94A3B8"
  hairline_grid: "#1E293B"
typography:
  display_headings_and_hero_numerals: { family: "Space Grotesk", weights: [500, 600, 700] }
  body_copy_navigation_and_control_labels: { family: "Inter", weights: [400, 500, 600] }
  sql_editor_cli_commands_lsn_offsets_and_tabular_telemetry_metrics: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "容器最大宽度 1280px，移动端水平内边距 24px，桌面端 32px；核心区块之间保持 88px 至 112px 的舒展纵向节奏，技术仪器面板内部采用紧凑的 12px 至 16px 内边距，以 1px 发丝边框划分功能子区而非厚重阴影。"
radius: "克制的工程几何圆角：大型仪器外框 12px，卡片与交互按钮 8px，代码块与 SQL 输入区 6px，状态遥测胶囊 9999px。"
---

# 实时 Postgres 分支数据库 SaaS 官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜深空** `#06080B` — 主页面画布与极深技术背景底色
- **石墨仪表面** `#0D1117` — 抬升的仪器卡片、控制台边框与计算器容器表面
- **蓝图石板** `#131A24` — 次级交互标签页、代码块底色与悬停态控件槽
- **电光伏特** `#C8FF2E` — 高能量主强调色，用于活跃分支路径、算力脉冲指示器、主操作按钮与激活遥测高亮
- **精密冰青** `#38E8FF` — 技术辅强调色，用于只读副本、存储页服务器、缓存命中状态与首屏双色调视觉平衡
- **信号琥珀** `#FFB020` — Schema 迁移徽章、冷启动对比条与休眠态提示色
- **霜白墨色** `#F1F5F9` — 主标题、活跃数值与高对比度正文文案
- **静默遥测灰** `#94A3B8` — 次级标签、SQL 注释与辅助说明文字（在 #06080B 与 #0D1117 上均满足 WCAG AA 对比度）
- **发丝网格线** `#1E293B` — 1px 建筑感描边、表格分割线与背景蓝图网格线

## 字体排版
- **展示标题与首屏核心数字** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文内容、导航栏与控件标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **SQL 编辑器、CLI 命令、LSN 偏移量与等宽遥测数字** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：容器最大宽度 1280px，移动端水平内边距 24px，桌面端 32px；核心区块之间保持 88px 至 112px 的舒展纵向节奏，技术仪器面板内部采用紧凑的 12px 至 16px 内边距，以 1px 发丝边框划分功能子区而非厚重阴影。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的交互式 SVG 与 HTML5 Canvas 技术仪器可视化，搭配 Lucide 图标与 24px 细微点阵暗黑画布。首屏分支 DAG 与存算分离拓扑背后铺设柔和的电光伏特（#C8FF2E）与精密冰青（#38E8FF）双色调径向辉光，零外部位图照片。

## 形状与圆角
- 圆角规范：克制的工程几何圆角：大型仪器外框 12px，卡片与交互按钮 8px，代码块与 SQL 输入区 6px，状态遥测胶囊 9999px。（规范档位：`full`）

## 动效语言
- 新建子分支时，SVG 贝塞尔曲线路径通过 stroke-dashoffset 过渡（320ms cubic-bezier(0.22, 1, 0.36, 1)）自父节点平滑绘制至新节点，并伴随轻盈的电光绿节点光环脉冲。
- 活跃算力与存储架构通路之上以 requestAnimationFrame 或 SVG animateMotion 持续流转细腻的数据包光点；当缩容至零触发 0 CU 或系统开启 prefers-reduced-motion 时自动暂停。
- 访客点击「运行查询」后，SQL 延迟瀑布条按阶段（认证、唤醒、拉页、执行）依次自左向右展开动画，并配合 tabular-nums 等宽数字平滑跳动。
- 所有区块默认完整可见（opacity: 1，严禁使用 clip-path 遮挡隐藏）；悬停与选中态仅施加克制的位移与边框高亮，并在 prefers-reduced-motion: reduce 下无缝降级为瞬时响应。

## 品牌语气
克制、精准、以遥测数据为核心的工程技术文风，全部给出具体的毫秒数、GB 容量与算力单位（CU）指标，杜绝空洞营销口号。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/realtime-postgres-branching-db-saas · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
