---
name: "复古机械 OKLCH 调色器组件"
name_en: "Retro Analog OKLCH Color Picker"
rounded: "full"
colors:
  warm_archival_linen: "#F4EFE6"
  press_ivory_stock: "#FAF6EE"
  recessed_rag_well: "#EFE8DA"
  archival_rule_border: "#D2C6B2"
  espresso_letterpress_ink: "#1F1A17"
  warm_sepia_graphite: "#6B5F52"
  vermilion_press_accent: "#D95134"
  aged_brass_detent: "#B0823E"
  litho_pine_pass: "#1F7A52"
  oxblood_caution: "#B83A2D"
typography:
  instrument_specimen_title_studio_wordmark: { family: "Fraunces", weights: [500, 600, 700] }
  harmony_tabs_controls_popover_wcag_badges: { family: "Inter", weights: [400, 500, 600] }
  oklch_hex_tailwind_tokens_ruler_ticks_contrast_ratios_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #F4EFE6 上将复古印坊 OKLCH 调色卡严格居中并保留充裕暖亚麻画廊边距。1440x900 桌面端仪器卡片宽 512px、高约 635px（20px 内边距、64px 色样与 WCAG 顶栏、192px 2D OKLCH 色度画布、三行 44px 刻度滑块、86px 配色色带与 46px 一键复制条）。390x844 移动端自适应至 calc(100vw - 24px)，16px 紧凑内边距、触控目标 >=44px 且 0px 横向溢出。右下角舞台控件容器严格距边 16px（bottom-4 right-4）。"
radius: "外层复古印坊卡片 18px 圆角配精致内细线，2D 色度画布槽与色样方块 12px，模拟滑块轨道与 WCAG 状态胶囊 9999px，机加工游标与配色色卡 8px，一键令牌复制按钮 10px，右下角舞台控件条 9999px，Controls 浮层 16px，Code 抽屉左侧 14px。"
---

# 复古机械 OKLCH 调色器组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖调档案亚麻** `#F4EFE6` — 满屏 100dvh 均一纯色摄影棚画布底色，零背景渐变或图案干扰
- **活版象牙纸基** `#FAF6EE` — 复古印坊 OKLCH 仪器卡片主体底面与亮色纸面参考色
- **内凹棉纸浅槽** `#EFE8DA` — 内嵌控件托盘、配色分段开关轨道与令牌复制按钮静息底色
- **档案线规描边** `#D2C6B2` — 1.5px 卡片结构外框线、细分隔线与机械标尺刻度线
- **浓缩活版墨黑** `#1F1A17` — 高对比度主仪器排版文字、激活分段标签填充与暗色 WCAG 参考墨色
- **暖棕石墨次级字** `#6B5F52` — 次级标尺刻度数字、大写通道标签（LIGHTNESS、CHROMA、HUE）与辅助标签
- **朱砂活版主色** `#D95134` — 默认初始油墨色样、滑块游标中心指示细线与活跃状态圆点
- **陈化黄铜定位** `#B0823E` — 暖金属悬停边框、机械聚焦光环与色域边界强调色
- **石印松绿通过** `#1F7A52` — WCAG AA / AAA 通过徽章色（配 #E6F4EC 浅底）与一键复制勾选确认
- **牛血赤褐警示** `#B83A2D` — WCAG 未通过警示徽章与超出 sRGB 色域 P3 提示微标

## 字体排版
- **仪器色样标题与印坊铭文** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **配色分段标签、控制浮层与 WCAG 徽章** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **OKLCH/HEX/Tailwind 令牌、标尺刻度、对比度读数与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #F4EFE6 上将复古印坊 OKLCH 调色卡严格居中并保留充裕暖亚麻画廊边距。1440x900 桌面端仪器卡片宽 512px、高约 635px（20px 内边距、64px 色样与 WCAG 顶栏、192px 2D OKLCH 色度画布、三行 44px 刻度滑块、86px 配色色带与 46px 一键复制条）。390x844 移动端自适应至 calc(100vw - 24px)，16px 紧凑内边距、触控目标 >=44px 且 0px 横向溢出。右下角舞台控件容器严格距边 16px（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码复古印坊画布与矢量工艺：数学绘制 HiDPI 2D OKLCH 色度画布与蚀刻虚线 sRGB 色域边界、三组模拟滑块通道下方的 SVG 机械刻度尺、卡片内精致纸纹细线与黄铜套印角标以及 Lucide 图标（零照片、零位图、零外部网络资源）。

## 形状与圆角
- 圆角规范：外层复古印坊卡片 18px 圆角配精致内细线，2D 色度画布槽与色样方块 12px，模拟滑块轨道与 WCAG 状态胶囊 9999px，机加工游标与配色色卡 8px，一键令牌复制按钮 10px，右下角舞台控件条 9999px，Controls 浮层 16px，Code 抽屉左侧 14px。（规范档位：`full`）

## 动效语言
- 60fps 2D 色度平面拖选：拖动明度×彩度画布十字准星时，色样、滑块、WCAG 对比度、和谐色带与复制令牌零延迟同步刷新且无布局抖动。
- 实时 OKLCH 滑块刻度联动：拖动明度、彩度或色相实时重绘渐变轨道与 2D 色域平面，跨过标尺刻度时触发 10ms Web Audio 机械棘轮轻响。
- 配色模式丝滑切换：邻近色、三分色与互补色切换时，墨黑激活块 180ms 平滑滑动并交叉淡入色卡；点击任意色卡即刻载入主调色器。
- 实时 WCAG 徽章跃迁：明度跨过 3.0:1、4.5:1 与 7.0:1 阈值时，AA/AAA 徽章在石印松绿（#1F7A52）与牛血赤褐（#B83A2D）间利落过渡并刷新等宽读数。
- 一键令牌复制确认：点击 HEX、OKLCH 或 Tailwind 触发 140ms 按压回弹、机械快门轻响及 1.5s 松绿「已复制」反馈。
- 角落 Controls 浮层与右侧 Code 抽屉在 180ms-240ms 内启闭并支持 Escape 或点击遮罩关闭，全面遵循 prefers-reduced-motion。

## 品牌语气
复古印坊暖意、档案亚麻纸感、精密机械刻度与清晰克制的字体排版。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/retro-analog-oklch-color-picker · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
