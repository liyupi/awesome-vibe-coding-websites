---
name: "弹性看板列拖拽卡片"
name_en: "Elastic Kanban Column Drag Card"
rounded: "full"
colors:
  crisp_porcelain_canvas: "#F6F7F9"
  pure_ceramic_shell: "#FFFFFF"
  soft_mist_lane: "#F1F3F6"
  porcelain_hairline: "#E3E7EE"
  graphite_ink: "#111827"
  slate_secondary: "#5B6475"
  cobalt_progress_accent: "#2563EB"
  emerald_shipped_accent: "#059669"
  signal_coral_urgent: "#E11D48"
  amber_high_priority: "#D97706"
typography:
  board_heading_column_titles: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  task_card_titles_priority_pills_quick_task_input_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  sprint_badge_issue_keys_vlt_101_live_column_counters_effort_tags_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性画廊舞台，将一枚精炼 3 列迷你迭代看板卡片正中置于充裕 #F6F7F9 瓷白留白中。桌面端宽 clamp(700px, 62vw, 860px)，外边距 20px，列间距 14px，泳道内边距 12px，卡片间距 10px，箭头按钮热区 >=36px、主操作热区 >=44px；390x844 手机端宽 calc(100vw - 24px)，3 列纵向堆叠且 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "陶瓷主外壳 22px 圆角配 1px 瓷白细线与柔和影棚阴影；凹嵌列槽 14px 圆角；可拖拽任务卡 12px 圆角；实时列计数胶囊、优先级圆点标签与右下角控制胶囊均为 9999px 全圆角。"
---

# 弹性看板列拖拽卡片 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **清脆瓷白画布** `#F6F7F9` — 默认 100dvh 均匀纯色画廊舞台画布
- **纯白陶瓷外壳** `#FFFFFF` — 看板主容器、可拖拽任务卡片与角落控制胶囊底面
- **柔雾列槽底色** `#F1F3F6` — 三列凹嵌泳道槽体与默认计数徽章底面
- **瓷白极细边线** `#E3E7EE` — 1px 卡片外框、列分隔线与任务卡边框
- **石墨深墨** `#111827` — 看板标题、任务主标题、激活数字与主建卡按钮（对比度 >15:1）
- **岩灰次级墨** `#5B6475` — 任务编号、元信息标签、泳道文字与次级图标按钮（对比度 >5.5:1）
- **钴蓝进行中强调** `#2563EB` — 「进行中」列状态圆点、磁性落位高亮环与焦点框
- **翠绿已上线强调** `#059669` — 「已上线」列状态圆点、完成进度条与上线推进确认色
- **信号珊瑚紧急** `#E11D48` — 紧急优先级圆点芯片与柔和浅粉底晕（#FFF1F2）
- **琥珀高优强调** `#D97706` — 高优先级圆点芯片与暖琥珀底晕（#FFFBEB）

## 字体排版
- **看板主标题与列标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **任务卡标题、优先级胶囊、快速建卡输入框与 Controls 界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **迭代徽章、任务编号（VLT-101）、实时列计数、工作量标签与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，将一枚精炼 3 列迷你迭代看板卡片正中置于充裕 #F6F7F9 瓷白留白中。桌面端宽 clamp(700px, 62vw, 860px)，外边距 20px，列间距 14px，泳道内边距 12px，卡片间距 10px，箭头按钮热区 >=36px、主操作热区 >=44px；390x844 手机端宽 calc(100vw - 24px)，3 列纵向堆叠且 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码触感 UI 组件，基于 React、Tailwind CSS、语义化优先级圆点与 Lucide 矢量图标构建——零外部图片或 CDN 请求。

## 形状与圆角
- 圆角规范：陶瓷主外壳 22px 圆角配 1px 瓷白细线与柔和影棚阴影；凹嵌列槽 14px 圆角；可拖拽任务卡 12px 圆角；实时列计数胶囊、优先级圆点标签与右下角控制胶囊均为 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 指针拖拽抬升与速度倾角：拾起任务卡时以 scale(1.035) 与分层环境阴影平滑抬升，并按 60fps 实时计算阻尼水平速度倾角（钳制于 [-6deg, +6deg]）。
- 磁性落位槽与列内弹簧回弹：悬停目标列时点亮钴蓝虚线落位预览槽，松手或点击箭头推进时卡片以 260ms cubic-bezier(0.22, 1, 0.36, 1) 弹簧节奏利落归位。
- 实时列计数脉冲：任意卡片进出泳道时，列计数徽章轻快弹跳一次（200ms 内 scale 1.14 -> 1.0）。
- 内联快速建卡展开：点击「+ 快速建卡」在 180ms 内平滑展开输入框并自动聚焦，提交即刻入列。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，拖拽倾角锁定为 0deg，列间移动即时落位无弹簧过冲。

## 品牌语气
清脆瓷白精度、精致 Bento 几何结构、触感工业极简主义与利落物理反馈。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/elastic-kanban-column-drag-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
