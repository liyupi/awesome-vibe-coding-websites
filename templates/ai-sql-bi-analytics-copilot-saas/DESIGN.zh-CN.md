---
name: "AI SQL 与实时 BI 分析副驾驶 SaaS"
name_en: "AI SQL BI Analytics Copilot SaaS"
rounded: "full"
colors:
  calm_obsidian: "#090C11"
  slate_surface: "#10151E"
  raised_panel: "#161D2A"
  hairline_slate: "#232D3F"
  porcelain_ink: "#EDF2F8"
  mist_slate: "#8E9BB0"
  luminous_mint: "#10E3A0"
  electric_periwinkle: "#6382FF"
  signal_amber: "#F59E0B"
typography:
  display_section_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  interface_body_copy: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  sql_editor_schema_tabular_numbers: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "容器最大宽度 1340px，桌面端左右内边距 24px / 移动端 16px。64px 吸顶深色磨砂导航栏下方紧接紧凑高冲击首屏标题与首屏立即可见的完整桌面工作台；下方各板块采用桌面端 92px / 移动端 60px 纵向留白，配 1px #232D3F 细线区隔。"
radius: "精密桌面 SaaS 几何体系：首屏主工作台窗口与定价卡 16px，内部分栏面板与连接器卡 12px，SQL 工具栏按钮、提问胶囊与输入框 8px，仅在紧凑状态标签与筛选胶囊上使用 9999px 全圆角。"
---

# AI SQL 与实时 BI 分析副驾驶 SaaS — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **静谧黑曜** `#090C11` — 沉静暗色 SaaS 主页面画布与首屏底色
- **岩板基底** `#10151E` — 交互式 SQL 工作台外壳、语义层检视器、连接器卡片与定价面板底色
- **抬升面板** `#161D2A` — 嵌套 SQL 编辑器井槽、激活态图表标签页与 KPI 摘要瓷贴
- **细线岩灰** `#232D3F` — 清晰 1px 精密窗口边框、数据表格细线与克制分隔线
- **瓷白墨色** `#EDF2F8` — 高对比主展示排版文字、核心 KPI 数字与激活表格数值
- **雾蓝次灰** `#8E9BB0` — 柔和辅助描述、SQL 注释文字、坐标轴刻度与元数据
- **荧光薄荷** `#10E3A0` — 首屏核心品牌强调色，用于主 CTA 按钮、语义校验徽章、执行延迟遥测与正向增长曲线
- **电光长春花** `#6382FF` — 首屏次级分析强调色，用于 SQL 关键字高亮、对比曲线序列、血缘连线与成长版主推高亮
- **信号琥珀** `#F59E0B` — 克制语义点缀色，用于 SQL 数值/字符串字面量、异常预警标与延迟指示

## 字体排版
- **展示标题与区块主标** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面控件与正文文案** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **SQL 编辑器、Schema 与等宽数据** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：容器最大宽度 1340px，桌面端左右内边距 24px / 移动端 16px。64px 吸顶深色磨砂导航栏下方紧接紧凑高冲击首屏标题与首屏立即可见的完整桌面工作台；下方各板块采用桌面端 92px / 移动端 60px 纵向留白，配 1px #232D3F 细线区隔。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 高清代码绘制 SaaS 界面视觉：多栏 AI SQL 与实时 BI 旗舰工作台（内置词法高亮 SQL 编辑器）、原创交互 SVG 面积/柱状/留存热力图表、交互式 SVG 表血缘关系图、8 枚虚构数仓连接器原创几何 SVG 图标，以及声明式语义 YAML 与护栏检视卡。零外部图片。

## 形状与圆角
- 圆角规范：精密桌面 SaaS 几何体系：首屏主工作台窗口与定价卡 16px，内部分栏面板与连接器卡 12px，SQL 工具栏按钮、提问胶囊与输入框 8px，仅在紧凑状态标签与筛选胶囊上使用 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 切换业务提问或运行自定义提示时，触发 280ms–360ms 利落的分段 SQL 编译高亮扫光与执行延迟数字跃动。
- 切换分析场景或图表序列时，SVG 曲线与柱条高度平滑过渡，并支持悬停十字准星浮层提示。
- 在 SQL / Schema 血缘 / 执行计划与图表 / 表格 / 高管摘要标签页之间呈现 160ms 干脆指示条切换，复制 SQL 与固定至看板均提供即时微反馈。
- 严格遵守 prefers-reduced-motion，将分段词元显现与动态 SVG 连线替换为干净即时的静态状态切换。

## 品牌语气
沉静、精准锐利、值得信赖且工程驱动——宛如现代暗色代码 IDE 与董事会级经营分析套件的完美融合。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ai-sql-bi-analytics-copilot-saas · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
