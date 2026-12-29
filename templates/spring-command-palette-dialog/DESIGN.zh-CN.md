---
name: "弹簧物理命令面板弹窗"
name_en: "Spring Command Palette Dialog"
rounded: "full"
colors:
  carbon_obsidian: "#0B0E14"
  elevated_slate_chassis: "#131720"
  cobalt_signal: "#2563EB"
  sky_phosphor: "#60A5FA"
  teal_confirm: "#10B981"
  amber_drill_badge: "#F59E0B"
  porcelain_stone: "#F4F6FA"
  hairline_border_slate: "#262E3F"
  cloud_ink: "#F1F5F9"
  muted_telemetry_slate: "#94A3B8"
typography:
  studio_header_brand_dialog_headings_empty_state_titles: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  search_input_command_row_labels_descriptions_controls: { family: "Inter", weights: [400, 500, 600] }
  shortcut_keycap_chips_breadcrumb_counts_relative_timestamps_tsx_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "以视口为中心的原子组件工作室构图：min-h-dvh 纵向弹性布局，顶部 56px 精简工作室栏，宽裕的居中弹窗舞台（px-3 sm:px-6，py-4 sm:py-8）承载 max-w-[640px] w-full 默认展开的命令面板弹窗，下方紧贴 max-w-[640px] w-full 精简参数控制栏，确保 1440x900 桌面端与 390x844 移动端均能轻松操作弹窗并一键复制 TSX。"
radius: "命令面板外框 20px（rounded-2xl），滑动选中高亮行 12px（rounded-xl），面包屑与筛选标签 9999px 全圆胶囊，快捷键键帽 6px（rounded-md），底部控制栏 16px，滑出代码抽屉顶部圆角 24px。"
---

# 弹簧物理命令面板弹窗 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜碳黑** `#0B0E14` — 默认 Obsidian 工作室模式的静谧哑光画布底色
- **悬浮板岩面板** `#131720` — Obsidian 模式下带 1px 顶部精细高光线的命令面板主体表面
- **信号钴蓝** `#2563EB` — 主强调色（[ACCENT_HEX]），用于选中行左侧高亮导轨、模糊匹配字符高亮与主复制 TSX 按钮
- **晴空磷蓝** `#60A5FA` — 深色模式下的高对比度模糊匹配字符着色与柔和环境暗角辉光
- **确认青绿** `#10B981` — 命令执行成功提示圆点、当前生效主题勾选标记与音效开启状态灯
- **琥珀钻取徽章** `#F59E0B` — 子页面导航右箭头徽章、最近记录点缀圆点与快捷键测试脉冲提示
- **瓷白浅石** `#F4F6FA` — Porcelain 浅色工作室背景，搭配纯白 #FFFFFF 弹窗主体与 #0F172A 石墨深墨文字
- **细线板岩边框** `#262E3F` — 深色表面上锐利的 1px 结构描边、搜索栏分割线与键帽外框
- **云端浅墨** `#F1F5F9` — 深色与玻璃表面上符合 WCAG AA 对比度标准的主命令标签文字
- **静谧遥测灰** `#94A3B8` — 命令副标题描述、分组表头、匹配数量统计与低干扰辅助标签

## 字体排版
- **工作室顶部品牌、弹窗标题与空态提示标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **搜索输入、命令列表标签、辅助说明与参数控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **快捷键帽徽章、面包屑计数、相对时间标签与 TSX 代码预览器** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：以视口为中心的原子组件工作室构图：min-h-dvh 纵向弹性布局，顶部 56px 精简工作室栏，宽裕的居中弹窗舞台（px-3 sm:px-6，py-4 sm:py-8）承载 max-w-[640px] w-full 默认展开的命令面板弹窗，下方紧贴 max-w-[640px] w-full 精简参数控制栏，确保 1440x900 桌面端与 390x844 移动端均能轻松操作弹窗并一键复制 TSX。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制的矢量图形与 CSS 光学表面：几何风格 [BRAND] 棱镜命令内联 SVG 标志、锐利 Lucide 图标、丝绒低对比度径向工作室景深（严禁硬边渐变色带或斜条纹）、24px 细腻微点阵底纹以及纯 TS 语法高亮代码抽屉，零外部图片或位图素材。

## 形状与圆角
- 圆角规范：命令面板外框 20px（rounded-2xl），滑动选中高亮行 12px（rounded-xl），面包屑与筛选标签 9999px 全圆胶囊，快捷键键帽 6px（rounded-md），底部控制栏 16px，滑出代码抽屉顶部圆角 24px。（规范档位：`full`）

## 动效语言
- 弹窗开关采用经过精细调校的弹簧缩放与不透明度物理曲线（首屏初始状态直接完全展开；按 Cmd+K 或 Esc 在 scale 0.96 / y 8px 与稳定 scale 1 之间顺滑切换）。
- 共享布局滑动选中高亮行（layoutId="palette-active-row"）配 2px 信号钴蓝左侧导轨，随 ArrowUp、ArrowDown、Home、End 键盘导航与鼠标悬停丝滑滑行，支持三档可选弹簧参数：疾速（stiffness 520, damping 36）、轻弹（360, 22）与丝滑（260, 28）。
- 嵌套子页面钻取（根节点 -> 主题 / 快捷键 / 最近记录）触发细腻的方向性水平滑动过渡（推入时 x: +16px -> 0，返回时 -16px -> 0），同时动态面包屑胶囊弹入搜索栏。
- 执行任意命令时触发 140ms 干脆的行确认微闪，可选播放柔和 Web Audio 确认和弦音，并在控制栏上方平滑滑出精致的执行确认吐司提示。
- 可选 Web Audio API 合成引擎在方向键切换时生成极轻的机械微咔嗒声、在子页面进出时发出克制双敲音、在命令执行时响起轻柔谐波提示音——严格仅在首次用户点击后初始化，并在顶部栏提供显眼的静音/开启开关。
- 完整遵循 prefers-reduced-motion，开启减少动态效果时将位移与弹簧过渡替换为干净利落的即时高亮与透明度切换。

## 品牌语气
精密瑞士仪器工艺：克制、锐利、丝绒般柔和的工作室景深、灵敏的物理弹簧反馈、零视觉杂讯。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/spring-command-palette-dialog · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
