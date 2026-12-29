---
name: "音频播放器与波形 UI 组件套件"
name_en: "Audio Player & Waveform UI Kit"
rounded: "full"
colors:
  studio_obsidian: "#0A0C10"
  braun_alabaster: "#F3F2EE"
  anodized_panel: "#141820"
  signal_amber: "#F59E0B"
  studio_mint: "#10B981"
typography:
  display: { family: "Space Grotesk", weights: [600, 700] }
  body: { family: "Inter", weights: [400, 500] }
  mono: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "24px 机架网格间距与 24px 播放器机身内部留白。"
radius: "播放器模块圆角 18px，播控按钮与推子滑块圆角 999px。"
---

# 音频播放器与波形 UI 组件套件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **录音室曜黑** `#0A0C10` — 暗色硬件机架画布背景
- **温润石膏白** `#F3F2EE` — 浅色触感硬件面板主题背景
- **阳极氧化深灰** `#141820` — 抬升层级的暗色播放器机身面板
- **信号琥珀橙** `#F59E0B` — 已播放波形条与 VU 峰值 LED 指示灯
- **监听薄荷绿** `#10B981` — 活跃声道指示灯与实时脉冲反馈

## 字体排版
- **展示标题** — Space Grotesk（OFL），字重 600/700。请自托管字体文件。
- **正文内容** — Inter（OFL），字重 400/500。请自托管字体文件。
- **等宽数据** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：24px 机架网格间距与 24px 播放器机身内部留白。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：锐利的程序化 Canvas 波形、频谱图、几何专辑封面与 LED 状态灯点；零外部图片或 MP3 音频文件。

## 形状与圆角
- 圆角规范：播放器模块圆角 18px，播控按钮与推子滑块圆角 999px。（规范档位：`full`）

## 动效语言
- 60fps Canvas 频谱条平滑插值与峰值保持衰减
- 倍速胶囊与静音开关的触感弹簧阻尼档位反馈

## 品牌语气
精密录音室音频硬件与利落现代 Web UI 的交汇：迪特·拉姆斯式克制美学、清晰 LED 状态指示灯与丝滑波形拖拽体验。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/audio-player-waveform-ui-kit · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
