---
name: "3D 模块化 Eurorack 合成器工坊"
name_en: "3D Modular Synthesizer Eurorack Lab"
rounded: "full"
colors:
  anodized_carbon_slate: "#0E1013"
  machined_gunmetal: "#171B21"
  brushed_aluminum_trim: "#262C36"
  phosphor_ivory: "#ECE9E1"
  technical_ash: "#8E96A4"
  crt_signal_amber: "#F29F3D"
  oxide_vermilion: "#E05A3F"
  phosphor_mint: "#3CE3A8"
typography:
  hardware_studio_display: { family: "Space Grotesk", weights: [500, 600, 700] }
  inspector_ui_descriptions: { family: "Inter", weights: [400, 500, 600] }
  silkscreen_legends_telemetry: { family: "JetBrains Mono", weights: [500, 600, 700] }
spacing: "桌面端（1440x900）整屏紧凑铺排：56px 顶部遥测栏、左侧约 64% 宽度 Three.js 3D 舞台（左上视角胶囊、底部 CRT 示波器与 8 步走带栏）搭配 420px 可滚动右侧配置检查器；移动端（390x844）垂直堆叠 320px 3D 舞台、示波器走带条与标签检查器，左右 14px 内边距且零横向溢出。"
radius: "精密工业倒角：检查器卡片与示波器边框 12px，模块槽位与视角胶囊 8px，步进音序键 6px，状态 LED 指示灯 9999px。"
---

# 3D 模块化 Eurorack 合成器工坊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **阳极碳岩黑** `#0E1013` — 全屏工作室主背景、WebGL 舞台底色与示波器荧光屏底层。
- **精加工枪铁灰** `#171B21` — 顶部遥测命令栏、右侧配置检查器面板、模块槽位卡片与报价抽屉表面。
- **拉丝铝边灰** `#262C36` — 1px 工程网格分割线、分段按钮底座、旋钮外环与未激活步进垫。
- **荧光象牙白** `#ECE9E1` — Space Grotesk 主标题、模块名称、面板丝印图例与高对比正文。
- **工程冷雾灰** `#8E96A4` — 次要遥测说明、HP 宽度标签、+12V/-12V 毫安读数与示波器坐标刻度。
- **CRT 信号琥珀** `#F29F3D` — 示波器主荧光波形轨迹、激活步进 LED、VCO->VCF 硅胶跳线辉光以及主报价/播放 CTA。
- **氧化朱砂红** `#E05A3F` — VCF 调制跳线配色、高谐振峰值指示、高功耗提醒以及模块替换高亮。
- **荧光薄荷绿** `#3CE3A8` — 时钟同步脉冲、电源安全余量进度条、延迟反馈跳线辉光以及音频实时运行状态指示。

## 字体排版
- **硬件工坊展示标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **检查器界面与说明** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **丝印图例与遥测读数** — JetBrains Mono（OFL），字重 500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：桌面端（1440x900）整屏紧凑铺排：56px 顶部遥测栏、左侧约 64% 宽度 Three.js 3D 舞台（左上视角胶囊、底部 CRT 示波器与 8 步走带栏）搭配 420px 可滚动右侧配置检查器；移动端（390x844）垂直堆叠 320px 3D 舞台、示波器走带条与标签检查器，左右 14px 内边距且零横向溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 Three.js 3D 几何体与清晰 CanvasTexture 丝印纹理：倒角 84HP 阳极铝机箱、导轨螺钉、滚花铝旋钮、镀铬 3.5mm 插孔、自发光 LED、发光悬垂硅胶跳线与 2D Canvas CRT 示波器，零外部模型、HDRI 或远程位图。

## 形状与圆角
- 圆角规范：精密工业倒角：检查器卡片与示波器边框 12px，模块槽位与视角胶囊 8px，步进音序键 6px，状态 LED 指示灯 9999px。（规范档位：`full`）

## 动效语言
- 60fps OrbitControls 阻尼（dampingFactor 0.06）与 480ms 缓动预设视角切换（手动拖拽立即让出控制权）。
- 3D 电位器旋钮角度随 Cutoff/Resonance/Detune/Delay 滑块实时同步转动，自发光 LED 锁定 8 步 BPM 脉动。
- 替换机架模块时 220ms 机械滑入反馈，开关 3D 发光硅胶跳线时平滑曲线插值过渡。
- 60fps CRT 荧光示波器带柔和余晖拖尾，静音或 prefers-reduced-motion 下优雅降级为清晰静态波形。
- 定制报价与规格抽屉采用 240ms cubic-bezier(0.22, 1, 0.36, 1) 右侧滑出动画。

## 品牌语气
富有机械触感的工业工程美学与磁带未来主义声学实验室气质：利落丝印标尺、精密校准的荧光遥测读数、扎实的硬件工艺细节，零浮夸噱头。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-modular-synthesizer-eurorack-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
