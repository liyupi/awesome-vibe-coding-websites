---
name: "赛博朋克神经遥测胶囊"
name_en: "Cyberpunk Neural Telemetry Pill"
rounded: "full"
colors:
  pure_deep_carbon: "#07080D"
  obsidian_chassis_plate: "#0D101A"
  recessed_scope_bay: "#090B12"
  tactical_slate_hairline: "#1E2638"
  electric_cyan_beam: "#00F0FF"
  signal_magenta_surge: "#FF2A85"
  cyber_amber_caution: "#FACC15"
  frost_hud_white: "#F1F5F9"
  cool_signal_slate: "#94A3B8"
  cyan_glow_wash: "#082936"
typography:
  hud_heading_node_buttons_chamfered_display_badges: { family: "Chakra Petch", weights: [500, 600, 700] }
  tabular_telemetry_metrics_scope_axes_cipher_tags_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性画廊舞台，将一枚 45° 切角遥测胶囊正中置于充裕的 #07080D 纯深碳黑空间。桌面端宽 clamp(520px, 46vw, 620px)，内边距 22px/20px，双踪 Canvas 示波窗高 148px，3 列 10px 间距遥测带与 3 列节点按钮（触控热区 >=44px）；390x844 手机端宽 calc(100vw - 24px)、内边距 16px、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "严格 45° 八边形斜切几何轮廓（外框主切角 18px / 次切角 10px clip-path，节点键与超频键 8px 斜角）配精准 SVG 矢量描边——零柔和气泡圆角。"
---

# 赛博朋克神经遥测胶囊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纯深碳黑** `#07080D` — 默认 100dvh 均匀纯色画廊舞台画布
- **黑曜机壳底** `#0D101A` — 居中 45° 切角 HUD 遥测胶囊主体外壳
- **内凹示波槽** `#090B12` — Canvas 示波器视窗与遥测数值内凹槽底
- **战术板岩线** `#1E2638` — 未激活节点边框、示波器网格细线与内部分割线
- **电光青光束** `#00F0FF` — 常规主波形轨迹、激活节点边框、瞄准角标与同步指示灯
- **信号品红冲** `#FF2A85` — 副谐波轨迹、Overclock 激活告警态与热力峰值强调
- **赛博琥珀警** `#FACC15` — 超频模式副轨迹高亮与高负载警戒刻度
- **霜白遥测字** `#F1F5F9` — 主遥测数字读数、HUD 标题与激活节点标签（对比度 >15:1）
- **冷灰信号字** `#94A3B8` — 指标说明、坐标刻度与未激活节点文字（对比度 >6.5:1）
- **深青光晕底** `#082936` — 常规态激活节点按钮与超频待机槽微光底色

## 字体排版
- **HUD 主标题、节点选择键与切角展示徽章** — Chakra Petch（OFL），字重 500/600/700。请自托管字体文件。
- **等宽遥测数值、示波坐标、状态编码与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，将一枚 45° 切角遥测胶囊正中置于充裕的 #07080D 纯深碳黑空间。桌面端宽 clamp(520px, 46vw, 620px)，内边距 22px/20px，双踪 Canvas 示波窗高 148px，3 列 10px 间距遥测带与 3 列节点按钮（触控热区 >=44px）；390x844 手机端宽 calc(100vw - 24px)、内边距 16px、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码 HTML5 Canvas 双踪示波器、SVG 45° 切角矢量边框与瞄准刻度及 Lucide 矢量图标——零位图或外部 URL。

## 形状与圆角
- 圆角规范：严格 45° 八边形斜切几何轮廓（外框主切角 18px / 次切角 10px clip-path，节点键与超频键 8px 斜角）配精准 SVG 矢量描边——零柔和气泡圆角。（规范档位：`full`）

## 动效语言
- 双踪 Canvas 示波器：持续 60fps requestAnimationFrame 谐波合成，带荧光辉光、各节点专属频谱与 Overclock 动态振幅跃升。
- Overclock 光谱切换：220ms cubic-bezier(0.22, 1, 0.36, 1) 边框、瞄准刻度与热力条由 #00F0FF 切换为 #FF2A85 + #FACC15。
- 遥测数值插值：切换 CORE-01、EDGE-04 与 VAULT 时，延迟、通量与温度数值 240ms 平滑缓动过渡。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，示波器绘制清晰静态双踪波形帧，不持续循环动画。

## 品牌语气
高对比度暗夜赛博朋克、战术级 HUD 精准秩序、利落等宽遥测排版与克制电光青/品红能量感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/cyberpunk-neural-telemetry-pill · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
