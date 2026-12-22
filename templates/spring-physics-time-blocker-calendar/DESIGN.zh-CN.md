---
name: "弹簧物理时间块日历"
name_en: "Spring Physics Time Blocker Calendar"
colors:
  warm_alabaster_paper: "#F6F5F1"
  crisp_grid_sheet: "#FFFFFF"
  graphite_ink: "#16181D"
  deep_work_cobalt: "#2563EB"
  collab_vermilion: "#EA580C"
  recovery_sage: "#059669"
  admin_violet: "#7C3AED"
typography:
  app_title_day_headings_and_block_titles: { family: "Instrument Sans", weights: [500, 600, 700] }
  inbox_task_labels_popovers_and_buttons: { family: "Inter", weights: [400, 500, 600] }
  hour_rail_07_00_20_00_snapped_durations_and_focus_metrics: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "1440x900 桌面端采用全视口应用布局（56px 顶栏 + 310px 收件箱侧栏 + 流畅可滚动日程网格）；390x844 移动端切换为响应式收件箱/日程双标签视图，零溢出。"
radius: "精密的 8px-10px 圆角时间块，配利落的 3px 左侧彩色精力条与触感拖拽握柄。"
---

# 弹簧物理时间块日历 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **温润雪花石纸** `#F6F5F1` — 外层工作区侧栏与界面框架
- **澄净网格纸** `#FFFFFF` — 主时间块排程画布
- **石墨深墨** `#16181D` — 主文字排印、小时刻度与激活态控件
- **深度专注钴蓝** `#2563EB` — 深度工作精力块色标与专注仪主进度填充
- **协同朱红** `#EA580C` — 协同沟通精力块色标与当前时间指示针
- **休整鼠尾草绿** `#059669` — 休整/恢复精力块色标
- **事务紫罗兰** `#7C3AED` — 行政/运维事务精力块色标

## 字体排版
- **应用标题、星期表头与时间块标题** — Instrument Sans（OFL），字重 500/600/700。请自托管字体文件。
- **收件箱任务标签、编辑浮层与操作按钮** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **小时标尺（07:00-20:00）、吸附时长读数与专注度指标** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端采用全视口应用布局（56px 顶栏 + 310px 收件箱侧栏 + 流畅可滚动日程网格）；390x844 移动端切换为响应式收件箱/日程双标签视图，零溢出。
- 圆角：精密的 8px-10px 圆角时间块，配利落的 3px 左侧彩色精力条与触感拖拽握柄。

## 动效语言
- 移动或缩放时间块时触发弹簧缓动日程重排、工具栏按钮具备实体按压阻尼感、专注仪进度条平滑过渡，全部遵循 prefers-reduced-motion。

## 视觉与图像风格
纯代码绘制的精密时间网格界面、SVG 精力分配环形图、触感拖拽握柄与当前时间指示细针。

## 品牌语气
富有触感、沉静克制、精密打磨——宛如瑞士制表棘轮刻度与深度专注心流的优雅融合。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/spring-physics-time-blocker-calendar · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
