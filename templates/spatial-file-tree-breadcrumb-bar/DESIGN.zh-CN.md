---
name: "空间文件树面包屑导航栏"
name_en: "Spatial File Tree Breadcrumb Bar"
rounded: "full"
colors:
  warm_paper_canvas: "#FBFBF9"
  crisp_sheet: "#FFFFFF"
  warm_charcoal: "#1C1917"
  quiet_indigo: "#4338CA"
  indigo_whisper: "#EEF2FF"
  forest_sage: "#15803D"
  terracotta_ink: "#C2410C"
  stone_well: "#F5F4F0"
  stone_muted: "#57534E"
  hairline_stone: "#E7E5E0"
typography:
  workspace_ui_folder_labels: { family: "Inter", weights: [400, 500, 600, 700] }
  paths_file_badges_keycaps_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口居中舞台（min-h-[100dvh] flex items-center justify-center p-4 sm:p-8），承载约束在 max-w-[660px] w-full 的单一完整组件组合；52px 高的面包屑横轨与下方锚定目录树面板（内部列表 max-h-[440px]）以 8px 空间间隙衔接，右下角控制胶囊距视口边缘 16px。"
radius: "外层面包屑横轨与目录树卡片圆角 16px，搜索输入框与激活目录行圆角 10px，文件类型徽章与按键帽圆角 6px，状态圆点胶囊与右下角舞台控制胶囊采用全圆角（9999px）。"
---

# 空间文件树面包屑导航栏 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖纸画布** `#FBFBF9` — 平整均匀的全视口日光棚拍暖白画布底色，无纹理、无外围界面装饰
- **澄澈纸面** `#FFFFFF` — 主面包屑横轨与下方锚定式空间目录树面板表面
- **暖炭墨黑** `#1C1917` — 主文件名、当前激活面包屑路径段文字与清晰标题标签
- **静谧靛蓝** `#4338CA` — 当前选中目录树节点左侧强调竖条、键盘焦点高亮与 TSX 徽章文字色
- **靛蓝轻雾** `#EEF2FF` — 当前激活目录树行与 TSX 文件类型徽章的柔和底色
- **森林鼠尾草** `#15803D` — 路径已复制确认徽章、已同步状态圆点与 SVG 文件徽章文字色
- **陶土赤褐** `#C2410C` — MDX 文档类型徽章强调色，搭配暖杏柔底（#FFF7ED）
- **暖石浅槽** `#F5F4F0` — 快捷跳转筛选框底槽、列表行悬停轻底色及快捷键帽胶囊底色
- **暖岩柔灰** `#57534E` — 上级面包屑路径段、文件大小元数据与键盘提示文字（保持 >= 7:1 WCAG AA 对比度）
- **细石描边** `#E7E5E0` — 利落的 1px 外层卡片边框、嵌套目录纵向缩进引导线与柔和分割线

## 字体排版
- **工作区界面与目录标签** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **路径、文件徽章、快捷键帽与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口居中舞台（min-h-[100dvh] flex items-center justify-center p-4 sm:p-8），承载约束在 max-w-[660px] w-full 的单一完整组件组合；52px 高的面包屑横轨与下方锚定目录树面板（内部列表 max-h-[440px]）以 8px 空间间隙衔接，右下角控制胶囊距视口边缘 16px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：纯代码矢量界面工艺——为 [BRAND] 定制内联 SVG 几何工作区徽标，搭配 lucide-react 1.5px 精细线性图标与语义化配色等宽扩展名徽章（MDX、TSX、JSON、SVG、SQL），零外部位图。

## 形状与圆角
- 圆角规范：外层面包屑横轨与目录树卡片圆角 16px，搜索输入框与激活目录行圆角 10px，文件类型徽章与按键帽圆角 6px，状态圆点胶囊与右下角舞台控制胶囊采用全圆角（9999px）。（规范档位：`full`）

## 动效语言
- 目录展开/收起采用平滑高度与透明度弹簧过渡（220ms cubic-bezier(0.22, 1, 0.36, 1)），配合指示箭头 90 度平滑旋转。
- 当前选中目录树高亮指示层使用 Framer Motion 共享元素 layoutId 在节点间丝滑滑行（stiffness 480、damping 36）。
- 每当导航进入更深层级或切换同级文件时，面包屑路径段从右侧轻柔滑入（x: 8 至 0，180ms）。
- 复制路径按钮在 1800ms 内伴随干脆的微缩放弹簧，从 Copy 图标切换为森林鼠尾草 Check 确认徽章。
- 在 prefers-reduced-motion 环境下，所有弹簧过渡自动降级为干净利落的即时切换。

## 品牌语气
宁静、编排严谨、零冗余干扰的现代工作台工艺美学，融合温润克制的微交互与锐利清晰的排版层级。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/spatial-file-tree-breadcrumb-bar · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
