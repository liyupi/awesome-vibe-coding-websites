---
name: "物理手势任务工作台"
name_en: "Physics Gesture Task Workspace"
colors:
  warm_studio_paper: "#F6F4EF"
  porcelain_surface: "#FFFFFF"
  obsidian_ink: "#16181D"
  signal_vermilion: "#EA580C"
  forest_chime: "#16A34A"
  cobalt_focus: "#2563EB"
  stone_hairline: "#E4E0D8"
typography:
  workspace_headings_focus_clock_and_sprint_title: { family: "Plus Jakarta Sans", weights: [600, 700] }
  task_titles_notes_command_items_and_view_filters: { family: "Inter", weights: [400, 500, 600] }
  shortcuts_k_sprint_timer_24_18_duration_estimates_and_priority_tags: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "在 max-w-[1260px] 容器内呈现均衡的三栏桌面工作台：左侧 236px 导航与冲刺栏、中间宽敞的交互式物理任务栈，以及右侧 336px 触感专注工作室（每日动能 SVG 圆环 + 实时 25 分钟冲刺计时器 + 交互式刻度优先级旋钮与当前选中任务检视器）。在 390x844 移动端优雅堆叠，保留紧凑顶栏与完整手势支持。"
radius: "柔和工业触感曲率：主面板与专注计时卡片 16px、可拖拽任务行 12px、旋转优先级拨盘/动能环与视图胶囊 999px。"
---

# 物理手势任务工作台 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖调工作室纸白** `#F6F4EF` — 主沉静日光画布（可切换为 #111317 暗色工作室模式）
- **瓷白表面** `#FFFFFF` — 任务卡片、专注计时器组件与 ⌘K 命令弹窗底色
- **曜石墨色** `#16181D` — 主任务标题、数字与利落触感控件
- **信号朱红** `#EA580C` — 专注计时环激活态、P1 紧急刻度与主快速记录按钮
- **森林和声** `#16A34A` — 弹弓完成展开底带、动能进度弧与已完成徽标
- **钴蓝聚焦** `#2563EB` — 拖拽激活高亮、⌘K 聚焦环与 P2 优先级标记
- **石材细线** `#E4E0D8` — 利落的 1px 结构卡片边框与旋钮刻度线

## 字体排版
- **工作台标题、专注时钟与冲刺名称** — Plus Jakarta Sans（OFL），字重 600/700。请自托管字体文件。
- **任务标题、备注、命令项与视图筛选器** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **快捷键（⌘K）、冲刺计时（24:18）、耗时预估与优先级标签** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：在 max-w-[1260px] 容器内呈现均衡的三栏桌面工作台：左侧 236px 导航与冲刺栏、中间宽敞的交互式物理任务栈，以及右侧 336px 触感专注工作室（每日动能 SVG 圆环 + 实时 25 分钟冲刺计时器 + 交互式刻度优先级旋钮与当前选中任务检视器）。在 390x844 移动端优雅堆叠，保留紧凑顶栏与完整手势支持。
- 圆角：柔和工业触感曲率：主面板与专注计时卡片 16px、可拖拽任务行 12px、旋转优先级拨盘/动能环与视图胶囊 999px。

## 动效语言
- 任务卡片拖拽排序具备顺滑弹簧物理效果；向右水平拉动触发弹弓完成手势（底层拉出森林绿弹性勾选条，超过阈值利落弹入完成）；优先级旋钮具备机械刻度顿挫动效。
- 严谨遵循 prefers-reduced-motion，在减弱动态模式下提供利落即时过渡，并始终在手势之外保留直接点击完成与上下移动排序按钮。

## 视觉与图像风格
100% 精密交互式 UI 工艺：带实时动画弧线与完成刻度的定制 SVG 每日动能环、带径向角度刻度的机械加工质感优先级拨盘、交互式弹弓张力指示条，以及为 [WORKSPACE_OWNER] 定制的极简编辑风 SVG 肖像头像。

## 品牌语气
沉静工作室工艺、精密触感、愉悦而无干扰。

---
灵感来源：Physics Gesture Task Workspace — https://bencho.dev/
— VibeFather 原创提示词 · https://vibefather.ai/t/physics-gesture-task-workspace · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
