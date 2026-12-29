---
name: "磁带未来主义轨道合成器控制台"
name_en: "Cassette Futurism Orbital Synth Deck"
rounded: "full"
colors:
  anodized_graphite_chassis: "#15181C"
  machined_steel_bay: "#1E2329"
  warm_amber_crt_phosphor: "#FFB000"
  olive_aerospace_panel: "#5C6B50"
  signal_orange_actuator: "#EA580C"
  crt_deep_phosphor_well: "#0C0F11"
  silkscreen_cream_legend: "#E8E2D5"
  brushed_pewter_muted: "#8F98A3"
  phosphor_amber_dim: "#7A5200"
typography:
  industrial_aerospace_display: { family: "Chakra Petch", weights: [500, 600, 700] }
  technical_manual_body: { family: "IBM Plex Sans", weights: [400, 500, 600] }
  crt_readouts_patchbay_legends: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "在 max-w-[1320px] 内构筑严密的 19 英寸机架模块化布局，配以 1px 精加工倒角边框、一字槽机架角螺钉、16px–20px 模块间隙，以及规整的 56px–72px 纵向机舱分隔（390px 移动端 40px）。"
radius: "精加工硬件倒角：机箱模块、按键帽与 CRT 监视器框严格限制 2px–4px 微斜倒角（rounded-sm / rounded），杜绝圆润气泡胶囊泛滥，仅微小圆形 LED 指示灯与滚花旋钮使用圆形。"
---

# 磁带未来主义轨道合成器控制台 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **阳极石墨机箱** `#15181C` — 主哑光深石板机架机箱底色
- **精加工钢舱面** `#1E2329` — 抬升的硬件模块面板、开关托盘与蓝图框体
- **暖琥珀 CRT 荧光** `#FFB000` — 标志性发光琥珀示波器轨迹、数字遥测读数、激活态 LED 与关键刻度线
- **橄榄航天面板** `#5C6B50` — 70 年代末实用主义橄榄军绿模块眉条、磁带卡壳与技术分级标牌
- **信号橙执行键** `#EA580C` — 高辨识度实体硬件拨杆帽、PLAY/POWER 物理按键与高优先警示开关
- **CRT 深荧光暗腔** `#0C0F11` — 发光琥珀示波器与磁带观测窗背后的深邃内凹玻璃腔体
- **丝印奶油铭文** `#E8E2D5` — 清晰丝网印刷机箱标识、技术标题与高对比度正文（在 #15181C 上达 WCAG AAA）
- **拉丝锡灰次色** `#8F98A3` — 次要工程元数据、刻度数字与未激活开关标识（在 #15181C 上达 WCAG AA）
- **暗琥珀荧光余晖** `#7A5200` — 内凹 CRT 刻度网格线、微弱琥珀荧光余晖与熄灭状态电平格

## 字体排版
- **工业航天展示体** — Chakra Petch（OFL），字重 500/600/700。请自托管字体文件。
- **技术手册正文** — IBM Plex Sans（OFL），字重 400/500/600。请自托管字体文件。
- **CRT 读数与跳线铭文** — JetBrains Mono（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1320px] 内构筑严密的 19 英寸机架模块化布局，配以 1px 精加工倒角边框、一字槽机架角螺钉、16px–20px 模块间隙，以及规整的 56px–72px 纵向机舱分隔（390px 移动端 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码工程绘制的模拟硬件视觉：拉丝深石墨面板倒角、一字槽 SVG 机架螺钉、带校准刻度网的发光琥珀 HTML5 Canvas CRT 矢量示波器、内置双旋转齿轮轴的精细 SVG 半透明磁带卡带、分段琥珀 VU 电平表、斜切合成器琴键与三张锐利正交 SVG 硬件规格蓝图——零外部图片或图库照片。

## 形状与圆角
- 圆角规范：精加工硬件倒角：机箱模块、按键帽与 CRT 监视器框严格限制 2px–4px 微斜倒角（rounded-sm / rounded），杜绝圆润气泡胶囊泛滥，仅微小圆形 LED 指示灯与滚花旋钮使用圆形。（规范档位：`full`）

## 动效语言
- 利落清脆的机械卡位过渡（90ms–160ms cubic-bezier(0.2, 0.9, 0.3, 1)），让斜切按键、翘板开关与跳线锁扣均具实体硬件按压段落感。
- 60fps 实时 HTML5 Canvas 琥珀矢量示波器直接从 Web Audio AnalyserNode 渲染发光荧光时域波形、李萨如 XY 相位环或分段琥珀频谱柱（静音或待机时优雅切换为实时模拟轨道载波）。
- 双磁带卷轴按真实走带速度持续旋转（PLAY 匀速正转、FF/REW 四倍高速飞转、STOP 惯性利落刹停），同时 4 位机械计米器平顺进位。
- 所有区块在首屏绘制即 100% 可见（严禁 opacity: 0 或 clip-path 陷阱），持续卷轴与示波器动画严格遵循 prefers-reduced-motion。

## 品牌语气
硬核技术感、工业精确且忠于模拟时代——丝印工程铭文、分贝与赫兹读数、实体开关编号，零现代 SaaS 废话或任何公历年份。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/cassette-futurism-orbital-synth-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
