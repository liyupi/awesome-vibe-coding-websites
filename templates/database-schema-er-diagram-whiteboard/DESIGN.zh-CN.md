---
name: "数据库 Schema ER 图白板"
name_en: "Database Schema ER Diagram Whiteboard"
colors:
  blueprint_abyss: "#0B0F17"
  table_card_surface: "#141A24"
  grid_border: "#263042"
  table_cobalt: "#3B82F6"
  primary_key_amber: "#F59E0B"
  foreign_key_emerald: "#10B981"
  type_violet: "#A78BFA"
  blueprint_chalk: "#F1F5F9"
typography:
  workbench_title_panel_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  toolbar_controls_inspector_labels: { family: "Inter", weights: [400, 500, 600] }
  table_names_column_types_generated_sql_ddl: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 桌面端采用全视口 IDE 工作台布局：52px 顶部工具栏 + 宽阔的交互式无限点阵画布 + 380px 可收折右侧「检查器 / 实时 SQL DDL」侧边面板；390x844 移动端切换为清晰的「画布 / SQL / 编辑器」分页视图。"
radius: "利落工程风 8px 表节点圆角（顶部配 3px 彩色标识条）、4px PK/FK 约束标签圆角与精巧的工具栏胶囊。"
---

# 数据库 Schema ER 图白板 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **蓝图深渊黑** `#0B0F17` — 无限点阵网格绘图画布主背景
- **表卡岩板灰** `#141A24` — 可拖拽 SQL 数据表卡片与右侧 DDL/检查器抽屉底色
- **网格细边框** `#263042` — 利落的 1px 表卡描边与字段行分隔线
- **表头钴蓝** `#3B82F6` — 主实体表头强调色、选中节点外环及导出主按钮色
- **主键琥珀** `#F59E0B` — PK 主键图标与唯一索引徽章高亮色
- **外键翡翠绿** `#10B981` — 动态 SVG 鸦足关系连线与 FK 外键字段标识色
- **类型紫罗兰** `#A78BFA` — 等宽 SQL 字段数据类型语法高亮色
- **蓝图粉白** `#F1F5F9` — 高对比度表名与字段名文字色

## 字体排版
- **工作台标题与面板表头** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **工具栏控件与检查器标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **表名、字段数据类型与生成的 SQL DDL** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端采用全视口 IDE 工作台布局：52px 顶部工具栏 + 宽阔的交互式无限点阵画布 + 380px 可收折右侧「检查器 / 实时 SQL DDL」侧边面板；390x844 移动端切换为清晰的「画布 / SQL / 编辑器」分页视图。
- 圆角：利落工程风 8px 表节点圆角（顶部配 3px 彩色标识条）、4px PK/FK 约束标签圆角与精巧的工具栏胶囊。

## 动效语言
- 每张 SQL 表卡均支持零延迟流畅指针拖拽，并实时联动更新 SVG 三次贝塞尔鸦足关系连线
- 鼠标悬停任意外键关系连线时，跨表同步高亮两端关联的源字段与目标字段

## 视觉与图像风格
纯交互式工程 SVG/DOM 绘图画布，配有锋利的鸦足基数符号（`1` 与 `N`）、分色数据表表头以及带语法高亮的 PostgreSQL DDL 输出。

## 品牌语气
工程蓝图明晰感——深色 IDE 人体工学、分色标识的 PK/FK 语义系统以及锐利精准的等宽代码排版。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/database-schema-er-diagram-whiteboard · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
