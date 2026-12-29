---
name: "Y2K 液态铬金合成器工作室"
name_en: "Y2K Liquid Chrome Synth Studio"
rounded: "full"
colors:
  pearl_ice_ground: "#F2F6FF"
  electric_cobalt: "#2563EB"
  cyber_cyan: "#06B6D4"
  liquid_silver_plate: "#DCE4F2"
  specular_glaze_white: "#FFFFFF"
  chrome_steel_rim: "#94A3B8"
  iridescent_prism_violet: "#818CF8"
  deep_cobalt_obsidian: "#0F172A"
  cool_slate_ink: "#334155"
typography:
  wide_futuristic_y2k_display: { family: "Syne", weights: [600, 700, 800] }
  glossy_studio_ui_narrative: { family: "Space Grotesk", weights: [400, 500, 600, 700] }
  bpm_frequency_lcd_telemetry: { family: "Space Mono", weights: [400, 700] }
spacing: "在 max-w-[1320px] 居中容器内构建利落的空气动力模块化网格，搭配金属镜面边框、20px–28px 倒角面板内边距、富有节奏感的内联 SVG 轨道星芒分隔带，以及 64px–88px 桌面端区块间距（390px 移动端 44px）。"
radius: "空气动力千禧曲线：24px–28px 倒角铬金操作台（rounded-[26px]）、带拱形顶高光的 9999px 透明凝胶胶囊，以及圆形轨道旋钮。"
---

# Y2K 液态铬金合成器工作室 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **珍珠冰白底** `#F2F6FF` — 通透明亮的冷珍珠工作室画布，为铬金倒角提供轻盈高对比承托
- **电光钴蓝** `#2563EB` — 标志性 Y2K 高饱和高亮蓝，用于激活态凝胶胶囊、铬金高光与轨道色带
- **赛博青蓝** `#06B6D4` — 冰透水光青色，用于实时琶音步进灯、菲涅耳反光与高光 LCD 电平表
- **液态银板灰** `#DCE4F2` — 抛光金属合金中间调，用于倒角铬金面板与拉丝机箱边框
- **镜面釉白** `#FFFFFF` — 胶囊顶端弧形凝胶反光带与锐利金属边缘高光描边
- **铬钢轮廓灰** `#94A3B8` — 精密金属倒角阴影、轨道线框椭圆与铬金细丝刻度
- **虹彩棱镜紫** `#818CF8` — 液态铬金流体着色器与全息贴纸内部细腻的棱镜偏光
- **深钴墨黑** `#0F172A` — 高对比度主展示标题、技术标签与深邃 LCD 视窗（在 #F2F6FF 上达 WCAG AAA）
- **冷石板灰墨** `#334155` — 清晰易读的次级说明文字、合成器音色注记与徽章控件文案（在 #F2F6FF 上达 WCAG AA）

## 字体排版
- **宽体未来感 Y2K 展示体** — Syne（OFL），字重 600/700/800。请自托管字体文件。
- **高光工作室界面与叙事体** — Space Grotesk（OFL），字重 400/500/600/700。请自托管字体文件。
- **BPM、频率与 LCD 遥测等宽体** — Space Mono（OFL），字重 400/700。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1320px] 居中容器内构建利落的空气动力模块化网格，搭配金属镜面边框、20px–28px 倒角面板内边距、富有节奏感的内联 SVG 轨道星芒分隔带，以及 64px–88px 桌面端区块间距（390px 移动端 44px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的 Y2K 铬金视觉：带菲涅耳镜面反射渐变的实时交互 HTML5 Canvas 液态铬金流体着色器、锐利内联 SVG 轨道线框环与四角铬金星芒、透明水蓝凝胶胶囊高光、实时 Canvas 合成器示波器，以及支持本地 PNG 导出的 SVG/Canvas 全息贴纸与徽章渲染器——零外部图片或付费位图生成。

## 形状与圆角
- 圆角规范：空气动力千禧曲线：24px–28px 倒角铬金操作台（rounded-[26px]）、带拱形顶高光的 9999px 透明凝胶胶囊，以及圆形轨道旋钮。（规范档位：`full`）

## 动效语言
- 清脆弹润的凝胶胶囊反馈（220ms cubic-bezier(0.34, 1.56, 0.64, 1)）：按钮轻按柔和回弹，悬停时顶部掠过流光高光扫频。
- 实时 HTML5 Canvas 液态铬金流体着色器以 60fps 计算顺滑虹彩多瓣元球法线反射，随指针坐标泛起引力涟漪，并在切换合金预设时瞬时变幻光谱。
- 矢量 Y2K 轨道线框椭圆与四角星芒图标执行细腻持续的倾转与微光循环，并在 prefers-reduced-motion 下平稳静止。
- 所有区块在首屏绘制即完整可见（严禁依赖 opacity: 0 或 clip-path 隐藏陷阱），并在 prefers-reduced-motion 环境下优雅降级。

## 品牌语气
灵动、晶莹、乐观且充满精密感——生动的音频频率读数、铬合金材质名、清晰的 BPM 遥测与轻松好玩的赛博工作室活力，严禁出现任何公历年份或怀旧套话年份。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/y2k-liquid-chrome-synth-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
