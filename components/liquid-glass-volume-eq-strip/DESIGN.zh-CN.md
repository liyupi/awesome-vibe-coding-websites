---
name: "液态玻璃音量与均衡器推子条"
name_en: "Liquid Glass Volume & EQ Strip"
rounded: "full"
colors:
  pure_deep_obsidian: "#060911"
  refractive_glass_chassis: "#0D1424"
  recessed_fader_well: "#070C17"
  fresnel_rim_specular: "#334155"
  optical_snow_ink: "#F1F5F9"
  cool_mist_telemetry: "#94A3B8"
  luminous_emerald_fill: "#10B981"
  prism_cyan_glow: "#22D3EE"
  ice_specular_highlight: "#A5F3FC"
  master_volume_amber: "#34D399"
typography:
  console_title_acoustic_preset_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  controls_ui_audition_button_drawer_headings: { family: "Inter", weights: [400, 500, 600] }
  frequency_labels_60hz_16khz_live_db_values_master_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性画廊舞台，将一枚折射光学玻璃 5 段 EQ 与主音量控制台卡片正中置于充裕 #060911 黑曜石留白中。桌面端宽 clamp(560px, 50vw, 680px)，内边距 24px，76px 频响视窗，6 列推子阵（210px 行程、>=44px 拖拽轨宽）；390x844 手机端宽 calc(100vw - 24px)、176px 行程且 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "光学液态玻璃机身 26px 圆角配左上菲涅尔镜面边框；凹嵌频响视窗 16px 圆角；竖向推子槽、预设胶囊、试听和弦开关与右下角控制胶囊为 9999px 全圆角；雕塑感折射玻璃推子帽为 12px 圆角。"
---

# 液态玻璃音量与均衡器推子条 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纯净深黑曜石** `#060911` — 默认 100dvh 均匀纯色画廊舞台画布
- **折射玻璃机身** `#0D1424` — 半透明光学玻璃控制台主体底面（配多层菲涅尔边光）
- **凹嵌推子槽底** `#070C17` — 下沉式竖向推子导轨槽与预设栏凹槽底色
- **菲涅尔边光框** `#334155` — 1px 折射光学边框基准配清脆 white/30 顶部高光
- **光学雪白主墨** `#F1F5F9` — 面板标题、激活预设字样、当前 dB 读数与主玻璃控件（对比度 >14:1）
- **冷雾遥测灰** `#94A3B8` — 频点标注（60Hz-16kHz）、刻度线与未激活预设文字（对比度 >6.2:1）
- **发光翡翠填充** `#10B981` — 推子柱下段发光渐变、和弦播放指示与低频能量微光
- **棱镜青光强调** `#22D3EE` — 推子柱上段发光渐变、SVG 频响曲线描边与菲涅尔极光点缀
- **冰晶镜面高光** `#A5F3FC` — 玻璃推子帽顶缘反光与频响曲线激活锚点高光
- **主音量翠绿** `#34D399` — 独立主音量推子发光填充与实时输出电平表高亮

## 字体排版
- **控制台标题与声学预设标签** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **Controls 弹层、试听按钮与代码抽屉标题** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **频点标注（60Hz-16kHz）、实时 dB 读数、主音量百分比与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，将一枚折射光学玻璃 5 段 EQ 与主音量控制台卡片正中置于充裕 #060911 黑曜石留白中。桌面端宽 clamp(560px, 50vw, 680px)，内边距 24px，76px 频响视窗，6 列推子阵（210px 行程、>=44px 拖拽轨宽）；390x844 手机端宽 calc(100vw - 24px)、176px 行程且 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码折射光学玻璃 CSS 表面、锐利内联 SVG 谐波 EQ 频响曲线、实时电平条与 Lucide 矢量图标——零外部图片、音频采样或 CDN 链接。

## 形状与圆角
- 圆角规范：光学液态玻璃机身 26px 圆角配左上菲涅尔镜面边框；凹嵌频响视窗 16px 圆角；竖向推子槽、预设胶囊、试听和弦开关与右下角控制胶囊为 9999px 全圆角；雕塑感折射玻璃推子帽为 12px 圆角。（规范档位：`full`）

## 动效语言
- 预设曲线丝滑过渡：点击「棚录」「暖声」「人声」或「超低」时，在 320ms cubic-bezier(0.22, 1, 0.36, 1) 内同步插值 5 段推子位置、发光翡翠青填充柱与 SVG 频响曲线，并平滑斜坡调节实时 Web Audio BiquadFilter 增益。
- 指针推子零延迟响应：60fps 1:1 指针跟手追踪，拖动时增强推子帽菲涅尔边光，滑过 0.0 dB 中位时触发细微定位脉冲。
- 实时电平表跃动：开启测试和弦时，主音量旁的细长分段 LED 电平表经 Web Audio AnalyserNode 以 60fps 平滑响应（暂停时呈现克制微弱呼吸）。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，预设切换直接落位目标 dB 值，环境折射微光保持静止。

## 品牌语气
光学液态玻璃质感、深黑曜石影棚克制美学、发光翡翠青极光能量与精密声学触感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/liquid-glass-volume-eq-strip · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
