---
name: "霓虹赛博故障片头标志动效"
name_en: "Neon Cyber Glitch Logo Sting FX"
rounded: "none"
colors:
  obsidian_arena_void: "#05070B"
  gunmetal_telemetry_surface: "#0D121B"
  electric_volt_core: "#CCFF00"
  laser_cyan_split: "#00F0FF"
  cyber_magenta_shear: "#FF2A85"
  titanium_white_ink: "#F8FAFC"
  tactical_steel_slate: "#94A3B8"
  grid_hairline: "#1E293B"
typography:
  kinetic_monogram_channel_title: { family: "Chakra Petch", weights: [600, 700] }
  studio_controls_tagline_sans: { family: "Space Grotesk", weights: [500, 700] }
  timecode_hex_code_mono: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "全视口 100vw x 100dvh 锁定零滚动工作室舞台；实时动能 Canvas 干净占据 85%+ 视口面积，覆盖 16:9（默认）、1:1 与 9:16 画幅，桌面端安全边距 >= 20px、移动端 >= 12px，确保在 1440x900 与 390x844 下零裁切。"
radius: "画布内 0px 切角战术徽章折边，右下角紧凑悬浮控制胶囊 9999px，可折叠 Studio 抽屉 14px，色板与输入框 8px。"
---

# 霓虹赛博故障片头标志动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜竞技虚空** `#05070B` — 默认深邃工作室画布背景，叠加克制的战术准星细格
- **枪灰遥测表面** `#0D121B` — 右下角悬浮控制胶囊、可折叠工作室抽屉底面与徽章内部填充色
- **电光伏特核心** `#CCFF00` — 主高压激光环弧、切角徽章边框与动能脉冲分隔条
- **激光青色散层** `#00F0FF` — 反向旋转准星弧、青色 RGB 色散偏移层与控件激活高亮
- **赛博品红错切** `#FF2A85` — 对向色差切片通道与冲击波峰值闪光边缘
- **钛白高亮字色** `#F8FAFC` — 频道主标题 [BRAND]、徽章核心单字与主要界面标签
- **战术钢灰副字** `#94A3B8` — 宽字距副标题 [TAGLINE]、校准微标与抽屉次级元信息
- **网格细线灰** `#1E293B` — 柔和背景十字准线与半透明抽屉 1px 描边

## 字体排版
- **动能徽标与频道标题体** — Chakra Petch（OFL），字重 600/700。请自托管字体文件。
- **工作室控件与副标无衬线** — Space Grotesk（OFL），字重 500/700。请自托管字体文件。
- **时间码、色值与代码等宽体** — JetBrains Mono（OFL），字重 500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100vw x 100dvh 锁定零滚动工作室舞台；实时动能 Canvas 干净占据 85%+ 视口面积，覆盖 16:9（默认）、1:1 与 9:16 画幅，桌面端安全边距 >= 20px、移动端 >= 12px，确保在 1440x900 与 390x844 下零裁切。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制的高清 DPR HTML5 Canvas 2D 矢量与像素切片艺术：同心分段战术激光弧、切角八边徽标盾、RGB 水平切片缓冲、径向能量火花、扫描线辉光与四角校准准星，零外部图片或视频贴图。

## 形状与圆角
- 圆角规范：画布内 0px 切角战术徽章折边，右下角紧凑悬浮控制胶囊 9999px，可折叠 Studio 抽屉 14px，色板与输入框 8px。（规范档位：`none`）

## 动效语言
- 基于 6.0 秒无缝循环的 60fps 确定性 renderAt(t) 时间轴；首次加载从 t = 2.6s 爆发定格段流畅开播（开启 prefers-reduced-motion 时静帧停留在 t = 2.6s）。
- 蓄能汇聚（0.0s 至 1.1s）：三道反向旋转的分段激光环按三次缓入加速向中心收缩，同时 36 道径向电火花丝线向核心牵引汇聚。
- 冲击波与色散切片爆发（1.1s 至 1.85s）：径向冲击波环伴随闪光向外爆散，水平 RGB 故障切片错切并携阻尼弹性过冲（缩放 1.28 -> 0.96 -> 1.0）将切角徽章锁入中心。
- 主标定格与战术脉冲（1.85s 至 4.7s）：[BRAND] 经 380ms 交错水平切片揭幕显现，细锐双色霓虹能量条自中心向两侧扫出，[TAGLINE] 干净就位，并在 t = 3.25s 触发微幅色散跳动。
- 利落退场循环（4.7s 至 6.0s）：水平扫描线收束与高速激光环内爆干净清屏，无突兀跳帧地衔接下一轮循环。

## 品牌语气
高压战术电竞精密感——深邃黑曜虚空、电光伏特绿与激光青几何构造、刀锋级色散错切以及干脆利落的机械爆发速度。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/neon-cyber-glitch-logo-sting-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
