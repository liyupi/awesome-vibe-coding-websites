---
name: "高山雪场缆车通行证与雪道图移动应用"
name_en: "Ski Lift-Pass & Trail-Map Mobile App"
rounded: "full"
colors:
  glacial_snow_canvas: "#EEF3F8"
  stark_ice_surface: "#FFFFFF"
  obsidian_alpine_ink: "#0B1520"
  steel_ridge_slate: "#4B6073"
  alpine_safety_orange: "#FF4F17"
  glacial_signal_cyan: "#0284C7"
  piste_meadow_green: "#16A34A"
  piste_alpine_red: "#DC2626"
typography:
  tactical_display_headings_mountain_sectors_and_lift_names: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_labels_filter_controls_and_run_notes: { family: "Inter", weights: [400, 500, 600] }
  vertical_meters_wait_minutes_powder_cm_rfid_serials_and_coordinates: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "390px 移动外壳内执行严格 4px 网格体系：左右 14px 安全边距、1px 刚性结构线划分遥测矩阵、12px 模块间距，所有难度筛选、地图选点、缆车行与底部导航均满足 >=44px 戴手套友好触控尺寸。桌面端（>640px）保留 48px 舞台边距，居中排布 420px 战术控制栏与 390px 建筑感移动视口外壳，栏距 56px。"
radius: "凌厉几何秩序：结构网格瓦片与筛选条 8px、矢量雪道图卡与 NFC 通票卡 14px、仅在实时状态点与难度徽标使用 9999px、桌面端移动视口外壳圆角 28px。"
---

# 高山雪场缆车通行证与雪道图移动应用 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **冰川雪光画布** `#EEF3F8` — 主体霜感日光高山底色与清爽雪亮视口基底
- **极简冰白面板** `#FFFFFF` — 锐利磨砂网格面板、缆车排队卡与高可读性遥测格
- **黑曜雪岩墨色** `#0B1520` — 主标题、战术遥测读数、黑道徽标与 NFC 通票卡底色
- **钢脊岩灰** `#4B6073` — 次级海拔标注、网格坐标、未选中标签与技术副标
- **高山安全橙** `#FF4F17` — 高辨识度主操作按钮、活跃缆车标、NFC 高亮与预警徽章
- **冰川信号青** `#0284C7` — 蓝道中级雪道、新雪粉雪深度条与高程剖面折线
- **雪道草甸绿** `#16A34A` — 绿道初级雪道、开放状态指示点与低排队时长条
- **雪道高山红** `#DC2626` — 红道高级雪道、大风暂停徽标与陡坡提示标签

## 字体排版
- **战术展示标题、山体分区与缆车名称** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面标签、筛选控件与雪道说明** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **垂直落差、排队分钟数、粉雪深度、RFID 编号与高程坐标** — JetBrains Mono（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：390px 移动外壳内执行严格 4px 网格体系：左右 14px 安全边距、1px 刚性结构线划分遥测矩阵、12px 模块间距，所有难度筛选、地图选点、缆车行与底部导航均满足 >=44px 戴手套友好触控尺寸。桌面端（>640px）保留 48px 舞台边距，居中排布 420px 战术控制栏与 390px 建筑感移动视口外壳，栏距 56px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的精密高山矢量雪道图与战术仪表，零外部图片请求。交互式 SVG 雪道图刻画分层雪峰山脊、高程刻度、虚线索道与 8 条绿/蓝/红/黑雪道样条；落差页内置 SVG 多趟滑降高程剖面图；NFC 通票卡整合等高线底纹、动态感应电波 SVG 与确定性闸机条形码。

## 形状与圆角
- 圆角规范：凌厉几何秩序：结构网格瓦片与筛选条 8px、矢量雪道图卡与 NFC 通票卡 14px、仅在实时状态点与难度徽标使用 9999px、桌面端移动视口外壳圆角 28px。（规范档位：`full`）

## 动效语言
- 筛选绿/蓝/红/黑雪道难度时，矢量雪道描边透明度与高亮路径在 220ms 内平滑过渡。
- 记录一趟滑行时，SVG 垂直落差高程剖面曲线在 320ms 内平滑延展并跳升当日总落差读数。
- 刷新缆车排队时长时，等待进度条在 240ms 内平滑插值并伴随信号点微脉冲。
- 点击 NFC 通票卡上的模拟刷卡时，同心非接触 SVG 电波向外扩散并闪现翠绿过闸放行确认条。
- 全部动效严格遵循 prefers-reduced-motion。

## 品牌语气
凌厉精准、战术化仪表感、雪面强日照下极易识读，兼具精密高山仪器秩序而无冗余暗黑堆砌。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ski-lift-pass-trail-map-mobile-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
