---
name: "排序算法可视化"
name_en: "Sorting Algorithms Visualizer"
colors:
  graphite_950: "#0D0F12"
  graphite_900: "#14171C"
  graphite_800: "#1C2027"
  hairline: "#2B3038"
  grid: "#1E232A"
  text: "#E8EAED"
  muted: "#8C94A1"
  compare: "#F5A524"
  swap: "#3CC8E0"
  bar_idle: "#515967"
  bar_range: "#7C8694"
  bar_pivot: "#F4EFE1"
  bar_sorted: "#B9C3CF"
typography:
  display_logo_wordmark_h1_and_section_headings_h1_28px_on_desktop_and_22px_on_mobile_h2_36px_on_desktop_and_26px_on_mobile_letter_spacing_0_02em: { family: "Bricolage Grotesque", weights: [600, 700] }
  text_body_at_15px_with_1_55_line_height_control_labels_at_13px_card_explanations_at_14px: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  mono_all_live_numerals_step_readouts_complexity_notation_axis_numbers_and_small_uppercase_eyebrow_labels_at_11px_with_0_08em_tracking_counter_numerals_at_36px_on_desktop_and_22px_on_mobile_with_tabular_figures: { family: "JetBrains Mono", weights: [400, 500, 700] }
spacing: "4px 基准单位。页面最大宽度 1360px，桌面端两侧留白 24px，移动端 16px。可视化主舞台下方的区块上下内边距桌面端 96px、移动端 64px。面板内边距 16px、1px hairline 边框，无阴影。"
radius: "面板、卡片与按钮 4px；滑块圆钮 2px；柱条为无圆角直角矩形；播放按钮是页面唯一的正圆形。"
---

# 排序算法可视化 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **石墨深底** `#0D0F12` — 页面背景与舞台背景
- **石墨面板** `#14171C` — 面板、卡片与播控栏底色
- **石墨浮层** `#1C2027` — 凸起控件以及卡片与按钮的悬停态
- **细线灰** `#2B3038` — 全部 1px 边框与滑块轨道
- **网格灰** `#1E232A` — 画布舞台内的浅色网格线
- **主文字白** `#E8EAED` — 主要文字与计数器数字
- **辅助灰** `#8C94A1` — 次级文案、标签与坐标轴刻度
- **比较琥珀** `#F5A524` — 唯一暖强调色：正在比较的柱条、播放按钮与当前选中标签高亮
- **交换青蓝** `#3CC8E0` — 唯一冷强调色：正在交换或写入的柱条与聚焦外环
- **非活跃柱灰** `#515967` — 当前活动区间之外的柱条
- **区间柱灰** `#7C8694` — 当前活动区间内的柱条
- **枢轴米白** `#F4EFE1` — 枢轴柱条，顶部始终配一枚小琥珀色倒三角标
- **已就位柱灰** `#B9C3CF` — 已落定最终位置的柱条

## 字体排版
- **展示体：Logo 字标、H1 与区块标题；H1 桌面端 28px、移动端 22px；H2 桌面端 36px、移动端 26px；字距 -0.02em** — Bricolage Grotesque（OFL），字重 600/700。请自托管字体文件。
- **正文：正文 15px 行高 1.55，控件标签 13px，卡片解说 14px** — IBM Plex Sans（OFL），字重 400/500/600。请自托管字体文件。
- **等宽体：全部实时数字、步骤读数、复杂度记号、坐标轴数字以及 11px 大写字距 0.08em 眉题；计数器数字桌面端 36px、移动端 22px 并启用等宽数字** — JetBrains Mono（OFL），字重 400/500/700。请自托管字体文件。

## 间距与圆角
- 间距：4px 基准单位。页面最大宽度 1360px，桌面端两侧留白 24px，移动端 16px。可视化主舞台下方的区块上下内边距桌面端 96px、移动端 64px。面板内边距 16px、1px hairline 边框，无阴影。
- 圆角：面板、卡片与按钮 4px；滑块圆钮 2px；柱条为无圆角直角矩形；播放按钮是页面唯一的正圆形。

## 动效语言
- 自动播放：页面加载 400ms 后，主舞台以 50 步/秒自动开始演示快速排序（开启 prefers-reduced-motion 时除外）。
- 柱条在步骤间干脆切换；仅当速率 ≤ 12 步/秒时，交换中的柱条在步长 90% 时长内以 ease-out 滑动互换，高于该速率则直接切换。
- 完成扫光：最后一步落地后，一道纯白（#FFFFFF）高光在 700ms 内自左向右掠过柱条，每根点亮 120ms，随后回落为 bar-sorted；播放按钮切换为重播图标。
- 控件悬停与按压采用 120ms 色彩过渡；卡片悬停仅将边框由 hairline 提亮至 muted，不发生位移。
- 页内锚点平滑滚动；减弱动态效果下直接跳转。
- prefers-reduced-motion 模式下：两个舞台均暂停在第 0 步，跳过扫光与滑动过渡，竞速不自动启动，主舞台下方提示「已开启减弱动态效果，播放默认暂停。请手动单步或点击播放。」

## 视觉与图像风格
不使用照片或位图。首屏视觉锚点即 Canvas 2D 绘制的实时可视化舞台：浅网格上利落排布的柱条配等宽刻度。Logo 图标与 favicon 为手写三根递增柱条 SVG。界面图标统一采用 18px、1.75 描边的 Lucide 图标。

## 品牌语气
精确、冷静、富有精密仪器感。标签简练、语言直白，不用感叹号，不吹嘘学习人数、成绩或流行度。页面上每一项数字均由引擎实时计算得出。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/sorting-algorithms-visualizer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
