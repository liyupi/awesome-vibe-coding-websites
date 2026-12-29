---
name: "太阳朋克实时清洁能源组件"
name_en: "Solarpunk Live Energy Widget"
rounded: "full"
colors:
  sunlit_parchment_canvas: "#F7F4EA"
  botanical_cream_card: "#FCFBF5"
  warm_sand_recessed_well: "#EFEAD9"
  parchment_hairline: "#DDD5BF"
  botanical_emerald_primary: "#15614C"
  deep_canopy_ink: "#142923"
  sage_moss_secondary: "#4A645B"
  solar_brass_accent: "#D99B26"
  warm_honey_glow: "#F4DFAD"
  mint_canopy_tint: "#E6F3EE"
typography:
  widget_title_calm_solarpunk_narrative_accents: { family: "Fraunces", weights: [500, 600, 700] }
  node_titles_weather_time_pills_controls_popover_ui: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  live_kw_figures_4_8_kw_92_1_6_kw_carbon_saved_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性画廊舞台，将一枚宁静的太阳朋克清洁能源组件正中置于充裕 #F7F4EA 暖阳羊皮纸留白中。桌面端宽 clamp(520px, 46vw, 620px)，内边距 24px，220px 高三节点 SVG 能量流图配底部 3 枚气象切换胶囊；390x844 手机端宽 calc(100vw - 24px)、触控 >=44px 且 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "26px 有机奶油卡片外壳配精致羊皮纸细框；18px 嵌入式能量流图画框；9999px 全圆角减碳胶囊、气象/时段胶囊、圆形节点徽章与角落控制胶囊。"
---

# 太阳朋克实时清洁能源组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖阳羊皮纸画布** `#F7F4EA` — 默认 100dvh 均匀纯色画廊舞台画布
- **植物奶油卡片** `#FCFBF5` — 居中有机清洁能源组件底面与角落控制胶囊
- **暖沙凹槽底面** `#EFEAD9` — 能源流图柔和内底、未激活气象胶囊与遥测底槽
- **羊皮纸细框线** `#DDD5BF` — 1px 建筑卡片边框、内图框描边与精致分隔线
- **植物深翡翠主色** `#15614C` — 家用电池电量环、激活气象胶囊填充、减碳徽标文字与翡翠导管（奶油底对比度 >7.2:1）
- **深林冠主墨** `#142923` — Fraunces 展示标题、等宽千瓦读数与节点主标签（对比度 >14:1）
- **鼠尾草苔次级色** `#4A645B` — 节点副标、未激活胶囊文案与遥测元数据（对比度 >5.8:1）
- **暖阳黄铜强调** `#D99B26` — 光伏天棚节点高亮、日光能量导管描边与动态能量光球
- **暖蜜日光晕** `#F4DFAD` — 光伏天棚徽章内部柔和日光晕填充与黄铜脉冲高光
- **薄荷林冠浅底** `#E6F3EE` — 植物减碳徽章底色与家用电池内部微光晕

## 字体排版
- **能源组件标题与太阳朋克叙事点缀** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **节点标题、气象/时段胶囊与 Controls 弹层界面** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **实时千瓦读数（+4.8 kW、92%、1.6 kW）、减碳量与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，将一枚宁静的太阳朋克清洁能源组件正中置于充裕 #F7F4EA 暖阳羊皮纸留白中。桌面端宽 clamp(520px, 46vw, 620px)，内边距 24px，220px 高三节点 SVG 能量流图配底部 3 枚气象切换胶囊；390x844 手机端宽 calc(100vw - 24px)、触控 >=44px 且 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码太阳朋克植物黄铜动态 SVG 能量流导管、径向电池电量环、极简日光/叶片/家居徽章与 Lucide 矢量图标——零外部图片、音频文件或 CDN 请求。

## 形状与圆角
- 圆角规范：26px 有机奶油卡片外壳配精致羊皮纸细框；18px 嵌入式能量流图画框；9999px 全圆角减碳胶囊、气象/时段胶囊、圆形节点徽章与角落控制胶囊。（规范档位：`full`）

## 动效语言
- 连续 SVG 能量导管流动：暖阳黄铜（#D99B26）与植物翡翠（#15614C）光珠沿贝塞尔弧线平滑循环滑行，速率随千瓦负载动态变化，并在暮色黄昏时物理反转由电池流向负载。
- 实时电池电量环与等宽数值过渡：切换晴空、多云与暮色时，圆形 SVG 电量弧（92% -> 84% -> 71%）与千瓦读数在 420ms cubic-bezier(0.22, 1, 0.36, 1) 内顺滑过渡。
- 气象胶囊切换木琴音：200ms 植物翡翠激活底色切换，同步触发柔和手势解锁 Web Audio 有机木琴音。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，流动脉冲光珠静止为清晰方向箭头，实时数值与电量弧仍顺滑更新。

## 品牌语气
暖阳太阳朋克乐观美学、有机植物工艺质感、典藏黄铜仪表细节与清透可读的清洁能源遥测。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/solarpunk-live-energy-widget · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
