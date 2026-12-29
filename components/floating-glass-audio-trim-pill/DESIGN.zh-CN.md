---
name: "悬浮玻璃音频剪辑胶囊"
name_en: "Floating Glass Audio Trim Pill"
rounded: "full"
colors:
  pure_deep_obsidian: "#070A10"
  refractive_glass_body: "#0E1525"
  waveform_well_abyss: "#080D18"
  muted_slate_bar: "#2A364B"
  fresnel_glass_rim: "#334155"
  optical_white_ink: "#F1F5F9"
  cool_slate_telemetry: "#94A3B8"
  luminous_emerald_trim: "#10B981"
  prism_cyan_edge: "#22D3EE"
  ice_specular_beam: "#A5F3FC"
typography:
  clip_title_pill_header_accent: { family: "Space Grotesk", weights: [500, 600, 700] }
  fade_in_out_toggles_controls_popover_code_drawer_ui: { family: "Inter", weights: [400, 500, 600] }
  tabular_start_end_duration_pills_01_2s_06_0s_4_8s_format_tag_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性画廊舞台，将一枚悬浮光学玻璃音频剪辑胶囊正中置于充裕 #070A10 黑曜石留白中。桌面端宽 clamp(560px, 52vw, 680px)，内边距 22px，104px 高 64 柱波形凹槽配左右 >=20px 宽磁吸手柄，底栏集成播放键与淡入/淡出开关；390x844 手机端宽 calc(100vw - 24px)、触控 >=44px 且 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "28px 折射玻璃胶囊外壳配顶部菲涅尔高光边框；16px 嵌入式 64 柱波形轨道；9999px 圆形播放/暂停键、等宽时间码胶囊、淡入/淡出开关与右下角控制胶囊；8px 雕琢感磁吸裁剪手柄。"
---

# 悬浮玻璃音频剪辑胶囊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深邃黑曜石画布** `#070A10` — 默认 100dvh 均匀纯色画廊舞台画布
- **折射光学玻璃本体** `#0E1525` — 半透明折射玻璃剪辑胶囊表面，配细腻顶部菲涅尔高光
- **声波凹槽深渊** `#080D18` — 嵌入式 64 柱水平波形轨道凹槽与时间码胶囊底面
- **选区外静谧灰蓝** `#2A364B` — 裁剪起止手柄之外的未选中声波柱底色
- **菲涅尔玻璃细框** `#334155` — 1px 光学玻璃外壳基准描边，叠加顶部白色微高光
- **光学纯白文字** `#F1F5F9` — 片段标题、等宽时间码、激活开关文字与播放图标（对比度 >14:1）
- **冷岩灰数据次级色** `#94A3B8` — 格式徽标、未激活开关文案与波形标尺刻度（对比度 >6.4:1）
- **发光翡翠绿选区** `#10B981` — 激活裁剪波形下端渐变、淡入淡出激活指示与播放头光晕
- **棱镜青光边缘** `#22D3EE` — 激活波形峰值、磁吸裁剪手柄、扫频播放头光束与淡变曲线描边
- **冰晶高光束** `#A5F3FC` — 发光播放头核心光针与激活裁剪手柄顶部镜面高光

## 字体排版
- **音频片段标题与胶囊顶栏强调** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **淡入/淡出开关、Controls 弹层与 Code 抽屉界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **等宽起止/时长数字胶囊（01.2s – 06.0s · 4.8s）、格式徽标与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，将一枚悬浮光学玻璃音频剪辑胶囊正中置于充裕 #070A10 黑曜石留白中。桌面端宽 clamp(560px, 52vw, 680px)，内边距 22px，104px 高 64 柱波形凹槽配左右 >=20px 宽磁吸手柄，底栏集成播放键与淡入/淡出开关；390x844 手机端宽 calc(100vw - 24px)、触控 >=44px 且 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码折射玻璃 CSS 光学层、定制 SVG/DOM 64 柱音频波形与淡变包络覆盖层、发光播放头光束及 Lucide 矢量图标——零外部图片、音频文件或 CDN 请求。

## 形状与圆角
- 圆角规范：28px 折射玻璃胶囊外壳配顶部菲涅尔高光边框；16px 嵌入式 64 柱波形轨道；9999px 圆形播放/暂停键、等宽时间码胶囊、淡入/淡出开关与右下角控制胶囊；8px 雕琢感磁吸裁剪手柄。（规范档位：`full`）

## 动效语言
- 磁吸裁剪手柄拖拽：零延迟 1:1 60fps 指针追踪，激活态棱镜青边缘提亮，伴随 0.2s 磁吸微棘轮触感音与实时等宽时间码刷新。
- 实时播放头扫频：requestAnimationFrame 驱动 60fps 发光棱镜青竖直光束在 startSec 与 endSec 之间无缝循环扫过，柔和点亮途经声波柱。
- 淡入与淡出包络形变：220ms 顺滑 SVG 斜向曲线渐显/隐去，与真实 Web Audio 音量包络渐变实时同步。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，移除装饰光晕脉动同时完整保留清晰播放头移动与顺滑手柄拖拽。

## 品牌语气
折射光学玻璃精密感、深邃黑曜石克制美学、翡翠青音频微光与精密机械磁吸触感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/floating-glass-audio-trim-pill · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
