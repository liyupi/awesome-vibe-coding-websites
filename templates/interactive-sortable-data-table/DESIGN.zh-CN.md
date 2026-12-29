---
name: "交互式可排序数据表格"
name_en: "Interactive Sortable Data Table"
rounded: "full"
colors:
  deep_obsidian_canvas: "#080B10"
  carbon_bento_surface: "#0E131B"
  elevated_slate_well: "#141B26"
  precision_steel_hairline: "#1F2937"
  crisp_titanium_ink: "#F1F5F9"
  cool_slate_secondary: "#8B98AD"
  signal_cyan_accent: "#38BDF8"
  healthy_emerald_dot: "#10B981"
  canary_amber_signal: "#F59E0B"
  degraded_coral_alert: "#F43F5E"
typography:
  table_card_heading_bulk_action_labels_drawer_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  status_pills_search_input_filter_tabs_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  service_ids_region_codes_versions_p95_ms_uptime_req_s_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性画廊舞台，将一枚深色 Bento 遥测表格卡片正中置于充裕的 #080B10 黑曜石留白之中。桌面端宽 clamp(760px, 68vw, 940px)，顶栏内边距 22px，工具栏 Bento 间距 14px，行高舒适态 54px / 紧凑态 44px，触控热区 >=44px；390x844 手机端宽 calc(100vw - 24px)、视口 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "深色 Bento 卡片外壳 18px 圆角配 1px #1F2937 细线边框与克制深影；搜索框与分段筛选槽 10px 圆角；自定义复选框与延迟微柱 6px 圆角；状态胶囊、悬浮批量操作坞与右下角控制胶囊均为 9999px 全圆角。"
---

# 交互式可排序数据表格 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深黑曜石舞台** `#080B10` — 默认 100dvh 均匀纯色画廊舞台背景
- **碳黑 Bento 卡面** `#0E131B` — 居中深色遥测表格卡片外壳与悬浮批量操作坞
- **抬升岩板凹槽** `#141B26` — 工具栏搜索框、分段胶囊轨道、行悬停底色与角落控制胶囊
- **精密冷钢细线** `#1F2937` — 1px 卡片外框、Bento 分区分割线与表格行分隔线
- **清锐钛白主字** `#F1F5F9` — 表格标题、服务名称、激活排序列头与核心读数（对比度 >14:1）
- **冷灰次级文字** `#8B98AD` — 列标题、区域标签、版本号与未激活筛选文字（对比度 >6.0:1）
- **信号青强调色** `#38BDF8` — 激活排序箭头、选中复选框填充、选中行细微渲染与重启脉冲态
- **健康翠绿圆点** `#10B981` — 健康状态胶囊圆点/文字、低延迟微柱与导出成功确认
- **灰度琥珀信号** `#F59E0B` — 灰度发布状态徽章、中等延迟微柱与柔和灰度底纹
- **降级珊瑚告警** `#F43F5E` — 降级状态徽章、高延迟微柱与异常升高提示

## 字体排版
- **表格卡片标题、批量操作标签与抽屉标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **状态胶囊、搜索输入框、筛选标签与 Controls 界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **服务 ID、区域代号、版本号、P95 毫秒、可用率百分比、每秒请求数与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，将一枚深色 Bento 遥测表格卡片正中置于充裕的 #080B10 黑曜石留白之中。桌面端宽 clamp(760px, 68vw, 940px)，顶栏内边距 22px，工具栏 Bento 间距 14px，行高舒适态 54px / 紧凑态 44px，触控热区 >=44px；390x844 手机端宽 calc(100vw - 24px)、视口 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码深色 Bento 边框、比例 SVG/CSS 延迟微柱条、利落状态圆点、自定义矢量复选框与 Lucide 图标——零位图图片、外部字体或远程 URL。

## 形状与圆角
- 圆角规范：深色 Bento 卡片外壳 18px 圆角配 1px #1F2937 细线边框与克制深影；搜索框与分段筛选槽 10px 圆角；自定义复选框与延迟微柱 6px 圆角；状态胶囊、悬浮批量操作坞与右下角控制胶囊均为 9999px 全圆角。（规范档位：`full`）

## 动效语言
- FLIP 行重排动画：排序列、排序方向或状态筛选切换时，以 260ms cubic-bezier(0.22, 1, 0.36, 1) GPU 加速 translateY 平滑滑行重排。
- 悬浮批量操作坞弹入：勾选 >=1 行时，以 220ms cubic-bezier(0.22, 1, 0.36, 1) 向上弹性滑入（translateY 16px 至 0、scale 0.96 至 1、opacity 0 至 1）。
- 分段状态筛选过渡：160ms 利落胶囊抬升高亮与实时过滤行切换。
- 滚动重启反馈：选中行呈现 1100ms 细腻信号青脉冲扫光，随后稳定回落为清爽健康读数。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，FLIP 滑行与批量操作坞切换为干脆即时落位。

## 品牌语气
深黑曜石工程精密感、深色 Bento 结构清晰度、等宽数据排版纪律与克制触感工艺。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/interactive-sortable-data-table · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
