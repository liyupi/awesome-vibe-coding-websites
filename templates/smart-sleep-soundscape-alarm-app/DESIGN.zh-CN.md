---
name: "智能助眠声景与晨光闹钟应用"
name_en: "Smart Sleep Soundscape Alarm App"
rounded: "full"
colors:
  deep_midnight_sky: "#060A14"
  smoked_observatory_glass: "#111A2E"
  elevated_nocturne_surface: "#192642"
  dawn_amber_glow: "#F5A547"
  moonlit_cyan_mist: "#5EEAD4"
  twilight_periwinkle: "#818CF8"
  horizon_coral: "#FB7185"
  starlight_mist: "#F1F5F9"
  lunar_slate: "#94A3B8"
typography:
  editorial_display_dream_titles: { family: "Instrument Serif", weights: [400] }
  primary_ui_headings: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  time_readouts_decibels_sleep_telemetry: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "以 4px 为基准节拍。移动端水平内边距 16px，底部预留 96px 安全间距避让固定玻璃底部标签栏；桌面端工作区在 max-w-[1440px] 流式容器内采用 28px–36px 外边距、20px–24px 卡片间距以及 20px–24px 舒展的玻璃卡片内边距。"
radius: "主玻璃工作区卡片与移动端底部抽屉为 24px (rounded-3xl)，单通道声景卡片与梦境卡片为 16px (rounded-2xl)，预设胶囊、主播放光球与环形弧盘手柄为 9999px (rounded-full)。"
---

# 智能助眠声景与晨光闹钟应用 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深夜天穹** `#060A14` — 全局视口深邃背景画布，顶部居中叠合天顶深靛蓝径向微光（#0D172E）
- **烟熏观星玻璃** `#111A2E` — 半透明磨砂玻璃卡片表面（rgba(17, 26, 46, 0.62) 配合 22px 背景模糊）与细微冷光描边（rgba(165, 200, 255, 0.14)）
- **浮层夜幕面** `#192642` — 激活态推子滑轨、悬浮抽屉面板、选中导航胶囊及交互悬停表面
- **破晓琥珀光** `#F5A547` — 主屏核心暖色光晕强调色，用于起床拖动手柄、睡眠弧日出段、全屏晨光光晕及主播放/唤醒光环
- **月光青雾** `#5EEAD4` — 主屏核心冷色声学强调色，用于实时音频频谱波形、激活声道电平条、深睡阶段曲线及清醒梦标签
- **暮光长春花蓝** `#818CF8` — 就寝月亮拖动手柄、REM 睡眠阶段色带及主声景舞台的柔和径向氛围光
- **地平线珊瑚红** `#FB7185` — 壁炉噼啪声道指示色、日出过渡中段色阶及温暖高光点缀
- **星光柔白** `#F1F5F9` — 主要高对比正文文本（暗色玻璃表面满足 WCAG AAA 对比度）
- **月影板岩灰** `#94A3B8` — 次级说明标签、辅助提示文案与未激活图标描边（满足 WCAG AA 对比度）

## 字体排版
- **衬线展示标题与梦境题目** — Instrument Serif（OFL），字重 400。请自托管字体文件。
- **核心界面正文与区块标题** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **时间刻度、电平分贝与睡眠遥测数字** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：以 4px 为基准节拍。移动端水平内边距 16px，底部预留 96px 安全间距避让固定玻璃底部标签栏；桌面端工作区在 max-w-[1440px] 流式容器内采用 28px–36px 外边距、20px–24px 卡片间距以及 20px–24px 舒展的玻璃卡片内边距。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制氛围视觉：多层发光 Canvas 声学极光波纹、带径向光晕滤镜的精密矢量 SVG 24 小时环形睡眠盘、交互式 SVG 睡眠分期图与 7 晚折线趋势图、定制几何弯月声波品牌徽标以及清晰 Lucide 图标。零外部位图照片或 CDN 媒体。

## 形状与圆角
- 圆角规范：主玻璃工作区卡片与移动端底部抽屉为 24px (rounded-3xl)，单通道声景卡片与梦境卡片为 16px (rounded-2xl)，预设胶囊、主播放光球与环形弧盘手柄为 9999px (rounded-full)。（规范档位：`full`）

## 动效语言
- 采用类物理弹簧缓动（cubic-bezier(0.22, 1, 0.36, 1)，280ms–420ms）驱动导航高亮胶囊滑动、底部抽屉入场及玻璃卡片按压回弹（active:scale-[0.985]）。
- 声景主舞台内置 60fps HTML Canvas 声学极光丝带可视化器，待机状态下轻柔呼吸波动，播放后即刻响应真实 Web Audio AnalyserNode 频谱能量。
- 24 小时环形睡眠弧盘手柄支持平滑指针捕获旋转拖拽，窗口展开时弧线光晕在暮光长春花蓝与破晓琥珀光之间实时流转。
- 日出晨光模拟期间执行全视口多色阶亮度平滑插值，在 prefers-reduced-motion: reduce 环境下自动降级为清晰即时状态切换。

## 品牌语气
宁静、富有触感、深邃夜色、从容不迫且柔和微光——如同暗室床头一台精密打磨、泛着微暖光晕的声学仪器。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/smart-sleep-soundscape-alarm-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
