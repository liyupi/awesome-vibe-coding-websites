---
name: "SQL 与 ER 数据库模型可视化工作台"
name_en: "SQL & ER Schema Visualizer Studio"
rounded: "sm"
colors:
  canvas_obsidian: "#07090F"
  studio_slate: "#0D111A"
  entity_surface: "#121826"
  hairline_border: "#1E293B"
  electric_cobalt: "#38BDF8"
  luminous_emerald: "#34D399"
  signal_amber: "#FBBF24"
  violet_domain: "#A78BFA"
  diagnostic_rose: "#FB7185"
  primary_ink: "#F1F5F9"
  secondary_ink: "#94A3B8"
typography:
  display_studio_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_body_inspector_controls: { family: "Inter", weights: [400, 500, 600] }
  table_names_sql_types_codegen: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "紧凑精密工程密度：52px 顶部指令栏、248px 可折叠左侧大纲栏、380px 右侧检视/代码面板、16px 画布吸附网格、12px/16px 面板内节奏，移动端控件触摸目标 >= 44px。"
radius: "利落工程倒角：数据表卡片 10px、浮动控制坞与弹窗 8px、按钮与输入框 6px、行内键与类型徽章 4px。"
---

# SQL 与 ER 数据库模型可视化工作台 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜画布** `#07090F` — 无限 ER 架构图舞台背景，叠加克制径向纵深与精密点阵网格
- **工作台深岩** `#0D111A` — 顶部指令栏、左侧大纲导览栏、右侧检视/代码面板及弹窗背景
- **实体卡片面** `#121826` — 悬浮可拖拽数据表卡片、输入框、代码块及浮动画布控制坞
- **细丝边框** `#1E293B` — 1px 结构分隔线、数据表卡片描边与精细网格标线
- **电光钴蓝** `#38BDF8` — 主交互强调色：选中表高亮环、激活外键谱系曲线、主操作按钮及 SQL 关键字
- **莹润翠绿** `#34D399` — 首屏第二核心强调色：巡检通过状态、索引徽章、Drizzle/SQL 类型与目标连线高亮
- **信号琥珀** `#FBBF24` — 主键（PK）徽章、账本/审计域色条及中等级别巡检告警
- **紫罗兰域色** `#A78BFA` — 身份/权限表域色条、唯一约束（UQ）徽章及自定义枚举类型标识
- **诊断玫红** `#FB7185` — 错误级巡检告警、破坏性删除操作及 CASCADE 级联删除胶囊
- **主墨白** `#F1F5F9` — 高对比度标题、表名与主代码词元（深底达 WCAG AAA 级对比度）
- **次墨灰** `#94A3B8` — 字段类型、元信息标签、辅助说明与未激活页签（符合 WCAG AA 标准）

## 字体排版
- **展示标题与工作台顶栏** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面正文与检视器控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **数据表名、SQL 类型与代码生成** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：紧凑精密工程密度：52px 顶部指令栏、248px 可折叠左侧大纲栏、380px 右侧检视/代码面板、16px 画布吸附网格、12px/16px 面板内节奏，移动端控件触摸目标 >= 44px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制视觉工艺，零外部照片或 CDN 依赖：内联 SVG 几何工作台徽标、叠加钴蓝/翠绿双角氛围微光的矢量点阵画布背景、带基数符号的精密 SVG 鸡爪纹样条曲线、实时缩放 SVG 缩略导航图，以及确定性矢量转画布 SVG/PNG 导出。

## 形状与圆角
- 圆角规范：利落工程倒角：数据表卡片 10px、浮动控制坞与弹窗 8px、按钮与输入框 6px、行内键与类型徽章 4px。（规范档位：`sm`）

## 动效语言
- 无限画布采用硬件加速 CSS transform 平移缩放，触发适配视图、自动排版或跳转表聚焦时使用 220ms cubic-bezier(0.22, 1, 0.36, 1) 平滑缓动。
- 数据表卡片支持 60fps 直接指针拖拽，拖动瞬间抬升微阴影并实时重算所有 SVG 贝塞尔鸡爪纹外键曲线。
- 谱系悬停聚光灯：悬停任意数据表或外键连线时以电光钴蓝与莹润翠绿点亮关联路径并呈现细腻虚线流动，其余无关路径柔和淡化至 22% 不透明度。
- 工具栏与检视器控件采用 150ms 分段页签指示过渡与轻微按压缩放（0.98），完整遵循 prefers-reduced-motion。

## 品牌语气
精密深色开发者工具工艺：克制、静谧、工程优先，高密度却井然有序，零营销废话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/browser-sql-er-schema-visualizer-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
