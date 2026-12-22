---
name: "摆波复节奏音频实验室"
name_en: "Pendulum Wave Polyrhythm Audio Lab"
colors:
  obsidian_brass_chamber: "#0B0D12"
  horology_slate: "#141821"
  burnished_gold_bob: "#E5A94C"
  harmonic_cyan_trail: "#38BDF8"
  celesta_violet: "#A78BFA"
  ivory_scale_marker: "#E7E5E0"
typography:
  refined_horological_serif_title_phase_state_label: { family: "Fraunces", weights: [500, 600] }
  control_deck_labels_scale_buttons_pattern_jump_chips: { family: "Inter", weights: [400, 500, 600, 700] }
  cycle_progress_50_0_hz_frequencies_note_names_active_bpm: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "以画布为核心的 12 列天文台舞台，在 1440×900 桌面端完整容纳摆波暗室与紧凑的侧边/下方控制台；在 390×844 移动端以利落的上下堆叠触控画布呈现。"
radius: "利落的 10px 暗室画框与胶囊形图样跳转芯片。"
---

# 摆波复节奏音频实验室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜暗室** `#0B0D12` — 夜间天文台主 Canvas 画布底色
- **钟表岩灰** `#141821` — 控制台面板、相位滑条栏与单摆音符轨底色
- **抛光黄铜** `#E5A94C` — 发光黄铜摆锤、激活态中轴闪光与播放主按钮
- **谐波青迹** `#38BDF8` — 发光相位波连线脊线与运动尾迹
- **钢片琴紫** `#A78BFA` — 高音区谐波涟漪与螺旋视图高亮
- **象牙刻度** `#E7E5E0` — 清晰的角度刻度、音名标签（`C4..E6`）与 Fraunces 标题

## 字体排版
- **典雅精密钟表风衬线标题与相位状态标签** — Fraunces（OFL），字重 500/600。请自托管字体文件。
- **控制台标签、音阶按钮与图样跳转芯片** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **周期进度 `50.0%`、Hz 频率、音名与实时 BPM** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：以画布为核心的 12 列天文台舞台，在 1440×900 桌面端完整容纳摆波暗室与紧凑的侧边/下方控制台；在 390×844 移动端以利落的上下堆叠触控画布呈现。
- 圆角：利落的 10px 暗室画框与胶囊形图样跳转芯片。

## 动效语言
- 丝滑 60fps HTML5 Canvas 摆弧动画，支持可选发光相位连接样条线、每次过零点音符触发时绽放的中轴闪光涟漪，以及零削波音频输出
- 顺滑的周期相位滑条，让用户可直接暂停或拖动至迷人的双螺旋（`50%`）与三股编织（`33.3%`）几何阵型

## 视觉与图像风格
100% 纯代码生成的 60fps HTML5 Canvas 钟表物理渲染（零外部图片）。

## 品牌语气
精密钟表天文台般的静谧——深邃黑曜石暗室、温润抛光黄铜摆锤、荧光相位尾迹，以及零冗余装饰的界面。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/pendulum-wave-polyrhythm-audio-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
