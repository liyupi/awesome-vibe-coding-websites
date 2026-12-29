---
name: "触感双滑块价格区间筛选器"
name_en: "Tactile Dual-Thumb Price Range"
rounded: "full"
colors:
  warm_archival_linen: "#F7F4EE"
  matte_ceramic_surface: "#FDFBF7"
  recessed_instrument_well: "#EFEAE0"
  brushed_sand_hairline: "#DDD5C7"
  machined_obsidian_ink: "#1F1D1A"
  warm_graphite_ink: "#6E685E"
  kiln_terracotta_accent: "#C85A32"
  sunlit_clay_highlight: "#E27A53"
  anodized_aluminum_cap: "#EAE4D9"
  botanical_verdigris_dot: "#2E7D5B"
typography:
  widget_title_budget_preset_pills_drawer_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  collection_subtitle_tooltip_details_controls_ui: { family: "Inter", weights: [400, 500, 600] }
  tabular_120_640_currency_inputs_histogram_counts_ticks_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性舞台，将一枚紧凑触感价格筛选卡正中置于充裕的 #F7F4EE 典藏亚麻留白之中。桌面端宽 clamp(440px, 38vw, 504px)，内边距 24px，直方图区高 112px 紧接滑轨，垂直间距 16px，触控热区 >=44px；390x844 手机端宽 calc(100vw - 24px)、内边距 18px、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "哑光陶瓷外壳 22px 圆角配 1px 极细边线；内嵌直方图与货币输入凹槽 14px 圆角；悬浮分桶提示卡 10px 圆角；机加工圆形触感手柄、预算预设胶囊、匹配库存徽章与右下角控制胶囊均为 9999px 全圆角。"
---

# 触感双滑块价格区间筛选器 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖调典藏亚麻** `#F7F4EE` — 默认 100dvh 均匀纯色舞台背景
- **哑光陶瓷卡面** `#FDFBF7` — 居中触感筛选卡片外壳与可编辑货币输入胶囊
- **凹槽仪表井** `#EFEAE0` — 滑块凹槽轨道、直方图托盘底面与未选预设胶囊
- **拉丝细砂边线** `#DDD5C7` — 1px 卡片边框、未选中直方图柱与磁吸刻度线
- **机加工墨黑** `#1F1D1A` — 控件主标题、货币读数、选中预设文字与金属手柄外环（对比度 >14:1）
- **暖石墨副色** `#6E685E` — 品类说明、最小/最大标签、标尺数字与分桶说明（对比度 >5.1:1）
- **窑烧陶土强调色** `#C85A32` — 选中滑块区间填充、区间内高亮直方图柱与焦点外环
- **暖阳陶釉高光** `#E27A53` — 悬停直方图柱峰值高亮与选中轨道顶缘柔光
- **阳极氧化铝帽** `#EAE4D9` — 机加工双触感手柄表面与细腻倒角高光
- **植物铜绿状态点** `#2E7D5B` — 实时匹配库存数指示圆点与复制成功确认反馈

## 字体排版
- **控件标题、预算预设胶囊与抽屉标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **品类副标、悬浮分桶详情与 Controls 界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **等宽 $120-$640 货币输入、直方图计数、标尺刻度与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性舞台，将一枚紧凑触感价格筛选卡正中置于充裕的 #F7F4EE 典藏亚麻留白之中。桌面端宽 clamp(440px, 38vw, 504px)，内边距 24px，直方图区高 112px 紧接滑轨，垂直间距 16px，触控热区 >=44px；390x844 手机端宽 calc(100vw - 24px)、内边距 18px、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制机加工触感旋钮手柄、28 柱交互式 SVG/CSS 直方图、凹槽机械刻度尺与 Lucide 矢量图标——零位图图片、外部字体或远程 URL。

## 形状与圆角
- 圆角规范：哑光陶瓷外壳 22px 圆角配 1px 极细边线；内嵌直方图与货币输入凹槽 14px 圆角；悬浮分桶提示卡 10px 圆角；机加工圆形触感手柄、预算预设胶囊、匹配库存徽章与右下角控制胶囊均为 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 28 柱直方图区间高亮：160ms 清脆色相与微亮度抬升，随柱条进出 [min, max] 区间即时点亮或隐退。
- 机加工双滑块拖拽与磁吸刻度：指针捕获丝滑水平跟随配精准刻度吸附、120ms 按压微缩（scale 0.95）与柔和陶土焦点光环。
- 快捷预设弹性滑行：点击入门/工作室/旗舰时以 280ms cubic-bezier(0.22, 1, 0.36, 1) 同步驱动双滑块、选中轨与直方图高亮。
- 分桶悬停提示卡：130ms 平滑水平位移并淡入悬停柱条正上方。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，预设切换与柱条高亮即时更新无弹性过冲。

## 品牌语气
暖调典藏亚麻、机加工工业极简主义、触感模拟仪表精密感与沉静编排清晰度。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/tactile-dual-thumb-price-range · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
