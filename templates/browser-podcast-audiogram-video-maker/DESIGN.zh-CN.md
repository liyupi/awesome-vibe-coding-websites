---
name: "浏览器播客声波视频制作工作室"
name_en: "Browser Podcast Audiogram Video Maker"
rounded: "full"
colors:
  deep_vinyl_charcoal: "#09080C"
  warm_broadcast_obsidian: "#131118"
  smoked_velvet_surface: "#1C1924"
  ivory_editorial_paper: "#F6F1EA"
  warm_stone_mist: "#9C94A8"
  signal_vermilion: "#FF5436"
  studio_amber_gold: "#F5A623"
  acoustic_teal: "#2DD4BF"
typography:
  editorial_display_episode_titles: { family: "Fraunces", weights: [500, 600, 700] }
  studio_ui_kinetic_karaoke_captions: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  broadcast_timecodes_frequencies_export_specs: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "播音调音台网格布局：顶部 56px 工作室顶栏，中央留白充裕的深色哑光实时 Canvas 电影舞台（桌面端 24px 舞台内边距），下方紧接 116px 交互式波形时间轴与裁切坞，右侧搭配 360px 编辑部检查器栏（内部 16px 内边距、12px 控件组间距）。工作台下方衔接 64px 上下留白的一键起步配方陈列带。"
radius: "温润触感的广播硬件几何圆角：声波视频舞台画框与配方卡片 16px，检查器模块与音频拖放区 12px，波形样式胶囊与卡拉 OK 词汇高亮块 8px，播放控制圆钮与实时状态灯 9999px。"
---

# 浏览器播客声波视频制作工作室 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深黑胶炭黑** `#09080C` — 主工作室底色、电影舞台外框与深邃编辑部对比基石
- **暖播音室曜石黑** `#131118` — 顶部控制台、右侧检查器栏与底部音频时间轴底座，辅以 1px rgba(246,241,234,0.09) 细描边
- **烟熏天鹅绒表层** `#1C1924` — 参数卡片、波形样式切换瓷砖、字幕编辑区块与激活态分段胶囊
- **象牙编辑部纸白** `#F6F1EA` — Fraunces 展示标题、当前高亮卡拉 OK 文字与主标签（深色背景达 WCAG AAA 对比度）
- **暖石微雾灰** `#9C94A8` — 时间码、主播副标、待读卡拉 OK 词汇与次级控件说明（符合 WCAG AA 对比度）
- **信号朱红** `#FF5436` — 标志性广播主强调色：激活词汇高亮胶囊、播放头指针、实时声波能量与导出 WebM 按钮
- **演播室琥珀金** `#F5A623` — 次级编辑部强调色：波形峰值谐波顶端、单集期号徽章与封面边缘暖光
- **声学青绿** `#2DD4BF` — 辅助频谱高光、裁切区间手柄与导出完成确认状态

## 字体排版
- **编辑部展示标题与单集抬头** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **工作室界面控件与动态卡拉 OK 字幕** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **广播时间码、频段数值与导出规格** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：播音调音台网格布局：顶部 56px 工作室顶栏，中央留白充裕的深色哑光实时 Canvas 电影舞台（桌面端 24px 舞台内边距），下方紧接 116px 交互式波形时间轴与裁切坞，右侧搭配 360px 编辑部检查器栏（内部 16px 内边距、12px 控件组间距）。工作台下方衔接 64px 上下留白的一键起步配方陈列带。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化 HTML5 Canvas2D 声波视频渲染、4 套高清晰 2x 程序化编辑部封面艺术（黑胶纹路、包豪斯旭日、声学等高线、夜曲单字母徽章）、5 种代码绘制响应波形可视化器与细腻模拟胶片颗粒叠层，同时支持用户本地 FileReader 上传自定义节目封面与 MP3/WAV/M4A/OGG 音频。零外部图库图片与远程音频链接。

## 形状与圆角
- 圆角规范：温润触感的广播硬件几何圆角：声波视频舞台画框与配方卡片 16px，检查器模块与音频拖放区 12px，波形样式胶囊与卡拉 OK 词汇高亮块 8px，播放控制圆钮与实时状态灯 9999px。（规范档位：`full`）

## 动效语言
- 60fps 持续运行的 HTML5 Canvas 响应波形动效——有声播放时由真实 AnalyserNode FFT 频段实时驱动，静音预览态则由确定性语音语流合成算法平滑驱动。
- 逐词动态卡拉 OK 高亮过渡（90ms 弹簧微缩放/胶囊滑移贴合当前发声词并散发柔和暖光）。
- 在 16:9 横屏、9:16 竖屏与 1:1 方形画幅间切换时，画布外框执行 280ms 平滑比例形变，且不中断或闪烁当前播放进度。
- 信号朱红 ON-AIR 指示灯柔和脉动，离线录制 60fps WebM 视频期间呈现平滑线性进度条，并全程遵循 prefers-reduced-motion。

## 品牌语气
深邃电影感编辑部广播美学——杂志级衬线字体优雅气质结合精密音频调音台仪表感，暖朱红与琥珀金舞台打光，视觉零冗余。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/browser-podcast-audiogram-video-maker · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
