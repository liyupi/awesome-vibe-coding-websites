---
name: "交互式路线图甘特里程碑条"
name_en: "Interactive Roadmap Gantt Milestone Bar"
rounded: "full"
colors:
  calm_studio_canvas: "#FBFBF9"
  porcelain_surface: "#FFFFFF"
  warm_stone_well: "#F3F2EE"
  quiet_graphite: "#1C1F22"
  slate_muted: "#636A71"
  hairline_stone: "#E4E3DD"
  sage_on_track: "#3D7A5F"
  calm_indigo: "#455EB5"
  warm_amber: "#C47F17"
  slate_planned: "#6E7885"
typography:
  widget_heading_milestone_labels: { family: "DM Sans", weights: [400, 500, 600, 700] }
  timeline_ticks_spans_percentages: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "工作室画布桌面端内边距 24px、移动端 16px；居中甘特卡片最大宽度 800px，内部卡片内边距 20px–24px，桌面端泳道行高 48px，配精密 12 列时间网格，使全部 5 条里程碑完整安放于 1440x900 桌面视口之中。"
radius: "外层卡片外壳 18px，缩放分段控件与里程碑条 10px，状态筛选胶囊与进度擦洗旋钮 9999px，可复制 TSX 代码抽屉 16px。"
---

# 交互式路线图甘特里程碑条 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **静谧画布白** `#FBFBF9` — 围绕居中路线图卡片的纯色零干扰工作室背景
- **净瓷白** `#FFFFFF` — 主独立甘特小组件外壳与悬停详情卡片背景
- **暖石浅槽** `#F3F2EE` — 缩放分段槽、时间刻度表头与柔和泳道悬停底色
- **静谧石墨** `#1C1F22` — 卡片标题、里程碑名称、激活缩放标签及主文字色
- **雾岩次灰** `#636A71` — 负责团队标签、时间轴刻度、工期跨度计数及辅助操作提示
- **细石描边** `#E4E3DD` — 1px 卡片外框、纵向网格参考线与精致泳道分隔线
- **鼠尾草绿** `#3D7A5F` — 按计划推进里程碑进度填充、状态圆点及汇总完成度进度条
- **静谧靛蓝** `#455EB5` — 开发中里程碑进度填充、当前选中泳道高亮及进度擦洗手柄描边
- **暖琥珀** `#C47F17` — 存在风险里程碑进度填充与纵向当前周期基准线
- **岩板灰** `#6E7885` — 待启动未来里程碑条填充与中性状态标签底色

## 字体排版
- **组件标题与里程碑标签** — DM Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **时间刻度、工期跨度与百分比** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：工作室画布桌面端内边距 24px、移动端 16px；居中甘特卡片最大宽度 800px，内部卡片内边距 20px–24px，桌面端泳道行高 48px，配精密 12 列时间网格，使全部 5 条里程碑完整安放于 1440x900 桌面视口之中。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：纯代码绘制的交互时间线几何工艺，包含精致细线网格参考、清晰状态进度填充、触感拖拽握点与 Lucide 图标，零位图照片或外部资源。

## 形状与圆角
- 圆角规范：外层卡片外壳 18px，缩放分段控件与里程碑条 10px，状态筛选胶囊与进度擦洗旋钮 9999px，可复制 TSX 代码抽屉 16px。（规范档位：`full`）

## 动效语言
- 切换缩放刻度（季度 / 月度）时，共享 layoutId 滑块丝滑平移，里程碑条宽度与水平偏移通过 Framer Motion 弹簧（stiffness: 380, damping: 34）流畅过渡；指针捕获拖拽期间保持 0ms 零延迟。
- 按状态筛选里程碑时，泳道显隐以 220ms ease-out 布局过渡优雅重排。
- 抓取里程碑条时浮现利落焦点阴影与细微轮廓环；拖拽纵向进度填充手柄时旋钮微幅放大，并在上方实时浮现等宽百分比读数胶囊。
- 全部动效严格遵循 prefers-reduced-motion。

## 品牌语气
静谧、有序、具编辑感与触感——将淡雅纸墨层次与精准物理网格段落感融为一体。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/interactive-roadmap-gantt-milestone-bar · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
