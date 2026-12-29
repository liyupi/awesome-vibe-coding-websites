---
name: "3D 模块化播客录音桌与声学工作室定制"
name_en: "3D Modular Podcast Desk Mic Studio"
rounded: "full"
colors:
  studio_obsidian_ground: "#0B0D10"
  anodized_rack_panel: "#13171D"
  machined_gunmetal_hairline: "#262D37"
  instrument_white: "#F1F5F9"
  tactical_steel: "#8E9AAB"
  broadcast_signal_amber: "#F59E0B"
  on_air_crimson: "#EF4444"
  smoked_acoustic_oak: "#B07A49"
  telemetry_cyan: "#22D3EE"
typography:
  industrial_display: { family: "Space Grotesk", weights: [500, 600, 700] }
  technical_body_controls: { family: "Inter", weights: [400, 500, 600, 700] }
  rt60_telemetry_pricing: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "首屏分栏 3D 定制工坊采用 1380px 最大宽度，下方硬件工程区块采用 1200px 容器；桌面端垂直节律 72px–96px，移动端 44px；机架控制项采用紧凑 12px–16px 间距并以 1px #262D37 细线清晰分隔。"
radius: "精密机加工几何语言：机架面板、视口框与参数表格采用 4px–6px 微圆角；999px 全胶囊圆角仅用于 ON-AIR 状态指示、机位预设按钮与 Web Audio A/B 切换开关。"
---

# 3D 模块化播客录音桌与声学工作室定制 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **录音室黑曜底** `#0B0D10` — 深邃无反光演播室页面主背景
- **阳极氧化机架灰** `#13171D` — 抬升的硬件控制机架、规格卡片与结算抽屉表面
- **机加工枪铁细线** `#262D37` — 利落 1px 结构描边、机架分隔线与输入控件边框
- **仪表纯白** `#F1F5F9` — 主标题、实时读数与高对比度正文色
- **战术精钢灰** `#8E9AAB` — 副工程标签、声学说明与未激活状态文字
- **信号琥珀** `#F59E0B` — 标志性工业强调色，用于主行动按钮、激活旋钮、主灯色温条与配置高亮
- **直播红灯** `#EF4444` — 次级演播室强调色，用于 ON-AIR 状态指示、音频峰值 LED 与 A/B 试听激活徽章
- **烟熏声学橡木** `#B07A49` — 温润实木色调，将 3D 橡木声学格栅墙板与胡桃桌面质感呼应至界面色板
- **遥测青光** `#22D3EE` — 精密声学响应曲线强调色与冷色 RGB 背光预设

## 字体排版
- **工业展示标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **工程正文与控件** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **RT60 遥测与报价** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：首屏分栏 3D 定制工坊采用 1380px 最大宽度，下方硬件工程区块采用 1200px 容器；桌面端垂直节律 72px–96px，移动端 44px；机架控制项采用紧凑 12px–16px 间距并以 1px #262D37 细线清晰分隔。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 实时 Three.js WebGL 演播室三维可视化与高密度程序化 CanvasTexture（烟熏胡桃与原色橡木木纹、炭黑穿孔吸音毛毡、哑光碳钢、发光 DAW 时间轴屏），辅以定制工程 SVG 绘制倍频程 RT60 曲线与线框方案卡。零外部照片与远程音频文件。

## 形状与圆角
- 圆角规范：精密机加工几何语言：机架面板、视口框与参数表格采用 4px–6px 微圆角；999px 全胶囊圆角仅用于 ON-AIR 状态指示、机位预设按钮与 Web Audio A/B 切换开关。（规范档位：`full`）

## 动效语言
- 平滑阻尼 OrbitControls 与留白舒展的默认 3/4 视角，配 500ms 三次缓动机位过渡（3/4 全景、话筒与调音台、声学墙面、俯视布线）
- 拖动开尔文主灯色温滑块（2800K 至 6500K）与切换桌后 RGB 背光时，Three.js 实时插值照明与橡木格栅墙面洗光反射
- 切换单/双悬臂话筒、橡木声学墙板、低频陷阱、近场音箱与吸音云板时呈现利落机械滑入/缩放过渡
- Web Audio API 干声/混响 A/B 试听期间驱动 60fps Canvas 频谱衰减柱与调音台 LED 电平联动，全面支持 prefers-reduced-motion

## 品牌语气
精确、战术感、演播室级工业工程气质——以实测 RT60/NRC 声学参数、机械公差与直截了当的实用主义为核心。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/3d-modular-podcast-desk-mic-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
