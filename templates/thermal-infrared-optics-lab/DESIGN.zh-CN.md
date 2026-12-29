---
name: "热成像红外光学实验室"
name_en: "Thermal Infrared Optics Lab"
rounded: "none"
colors:
  ultraviolet_obsidian: "#07061A"
  indigo_cold_floor: "#2E1065"
  thermal_magenta: "#C026D3"
  radiant_infrared_orange: "#F97316"
  incandescent_kelvin_yellow: "#FEF08A"
  deep_lab_surface: "#110E2E"
  spectral_ice_ink: "#F4F3FF"
  telemetry_mist: "#B7B3D6"
typography:
  optical_instrument_display: { family: "Chakra Petch", weights: [500, 600, 700] }
  scientific_prose_controls: { family: "Inter", weights: [400, 500, 600, 700] }
  kelvin_telemetry_spectral_axes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "在 max-w-[1280px] 居中容器内排布精密校准仪器网格，配 1px #2E1065 光学细线、20px–32px 实验面板内边距以及 68px–92px 桌面端纵向节律（390px 移动端 48px）。"
radius: "精密光学硬件几何语言：利落 8px 仪器视口、6px 控件按钮与遥测槽、2px 锐利开尔文色标条以及圆形准星靶环（9999px）。"
---

# 热成像红外光学实验室 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深紫外曜石黑** `#07061A` — 主深空热像仪基底，最大化伪彩热谱色阶对比度
- **靛蓝低温底阶** `#2E1065` — 低温热场底噪、仪器边框细线与光学深邃层级
- **热谱洋红** `#C026D3` — 中段红外过渡波段、动态准星高亮与次级控件点缀
- **辐射红外橙** `#F97316` — 高热辐射特征带、主行动按钮与高温曲线描边
- **白炽开尔文黄** `#FEF08A` — 峰值热源核心、实时点温读数与校准温标顶端亮点
- **深空实验面板** `#110E2E` — 抬升光学遥测卡片、校准工作台容器与收尾实验室页脚
- **光谱冰白墨** `#F4F3FF` — 高对比主展示标题与核心工程正文（在 #07061A 上达 WCAG AAA）
- **遥测雾紫灰** `#B7B3D6` — 清晰易读的次级技术注释、微米波段标识与坐标轴刻度（在 #07061A 上达 WCAG AA）

## 字体排版
- **光学仪器展示标题体** — Chakra Petch（OFL），字重 500/600/700。请自托管字体文件。
- **科学正文与控件界面体** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **开尔文遥测与光谱轴等宽体** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1280px] 居中容器内排布精密校准仪器网格，配 1px #2E1065 光学细线、20px–32px 实验面板内边距以及 68px–92px 桌面端纵向节律（390px 移动端 48px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的科学热成像视觉：带建筑热轮廓与校准开尔文温标侧栏的实时 HTML5 Canvas 二维热扩散成像舱、动态 SVG 普朗克黑体光谱辐射曲线绘图仪、4 幅内联 SVG 红外镜头/传感器光学剖面图以及 3 幅热成像语法图解——零外部图片或图库照片。

## 形状与圆角
- 圆角规范：精密光学硬件几何语言：利落 8px 仪器视口、6px 控件按钮与遥测槽、2px 锐利开尔文色标条以及圆形准星靶环（9999px）。（规范档位：`none`）

## 动效语言
- HTML5 Canvas 60fps 实时二维热扩散物理模拟，丝滑响应指针滑动与点击热脉冲爆发，在 prefers-reduced-motion 下优雅呈现高解析校准静态热图。
- 利落 240ms 光学仪器过渡（cubic-bezier(0.16, 1, 0.3, 1)），驱动调色板切换（Ironbow、Inferno、Arctic）、普朗克辐射曲线形变与技术规格抽屉展开。
- 点击热成像舱时显现细腻光学十字准星追踪与声呐脉冲环，开启声呐音频时伴随轻柔 Web Audio 提示音。
- 所有区块在首屏绘制即完整可见（严禁依赖 opacity: 0 或 clip-path IntersectionObserver 隐藏陷阱），并严格尊重 prefers-reduced-motion。

## 品牌语气
科学严谨、仪器级精密、通透发光且克制克重——扎根于开尔文温标校准、LWIR 长波微米波段、材料发射率系数与热光学工程，严禁出现任何公历年份或日期。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/thermal-infrared-optics-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
