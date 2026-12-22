---
name: "海洋深度滚动讲解页"
name_en: "Ocean Depth Scroll Explainer"
colors:
  surface: "#9fe0e8"
  sky: "#e8f6f3"
  shallows: "#3fa9c6"
  lagoon: "#1b6e9a"
  dusk: "#0f3e6b"
  indigo: "#0a2546"
  midnight: "#04132a"
  abyssal: "#020914"
  floor: "#010407"
  ink: "#07293b"
  foam: "#e9f5f4"
  mist: "rgba(233,245,244,0.62)"
  hairline: "rgba(233,245,244,0.18)"
  lume: "#79f2d0"
  lure: "#ffcf7a"
typography:
  display_intro_title_chapter_headlines_zone_name_in_gauge_wordmark: { family: "Fraunces", weights: [300, 400] }
  text_lead_chapter_body_lines_buttons_finale_copy: { family: "Manrope", weights: [400, 500, 600] }
  mono_hud_eyebrows_depth_readout_gauge_labels_plate_captions_hints: { family: "DM Mono", weights: [400, 500] }
spacing: "固定 HUD 在 ≥ 900px 宽时距边缘内缩 32px，以下为 18px。章节位于 6vw 侧边距内；左右章节最大宽 560px，居中章节最大宽 760px。眉标→标题间距 20px，标题→正文间距 22px。等宽标签 11px 大写，字距 0.18em。图版宽 clamp(260px, 30vw, 460px)，内边距 10px，说明位于下方 12px。垂直节奏以 8px 为倍数。"
radius: "图版、边框与面板圆角均为 0。胶囊按钮 999px。光标环、深度仪标记与光晕为正圆形。"
---

# 海洋深度滚动讲解页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **表层青** `#9fe0e8` — 0 m 深度色标；首屏水线附近的海水色
- **天空雾** `#e8f6f3` — 首屏水线以上的天空色（渐变顶部）
- **浅水青** `#3fa9c6` — 60 m 深度色标
- **潟湖蓝** `#1b6e9a` — 200 m 深度色标
- **暮色蓝** `#0f3e6b` — 600 m 深度色标
- **靛蓝** `#0a2546` — 1000 m 深度色标
- **午夜蓝** `#04132a` — 0.4 × MAX 深度色标
- **深渊暗蓝** `#020914` — 0.7 × MAX 深度色标
- **海底玄黑** `#010407` — MAX 深度色标与终章背景；海床填充色 #03090e
- **深墨蓝** `#07293b` — 明亮海面文字色（首屏及 0–20 m）
- **浪沫白** `#e9f5f4` — 80 m 以下文字色、海雪、光标环；20 m 至 80 m 间 --fg 由 Ink 插值过渡至 Foam
- **浅雾灰** `rgba(233,245,244,0.62)` — 次级文本、正文、图版说明、深度仪标签（--fg 为 Ink 时改用 70% 透明度的 Ink）
- **细线白** `rgba(233,245,244,0.18)` — 深度仪轨道、图版边框、分隔线
- **生物荧光青** `#79f2d0` — 生物发光强调色：深度仪标记、水母与发光器光晕、终章生物、焦点环、按钮圆点。严禁用于文本块或大面积填充。
- **诱饵暖金** `#ffcf7a` — 仅用于鮟鱇鱼诱饵灯泡及其光晕

## 字体排版
- **展示字体（首屏主标题、章节标题、深度仪分带名、品牌字标）** — Fraunces（OFL），字重 300/400。请自托管字体文件。
- **正文字体（导语、章节正文、按钮、终章文案）** — Manrope（OFL），字重 400/500/600。请自托管字体文件。
- **等宽仪表字体（眉标、深度读数、深度仪标签、图版说明、提示语）** — DM Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：固定 HUD 在 ≥ 900px 宽时距边缘内缩 32px，以下为 18px。章节位于 6vw 侧边距内；左右章节最大宽 560px，居中章节最大宽 760px。眉标→标题间距 20px，标题→正文间距 22px。等宽标签 11px 大写，字距 0.18em。图版宽 clamp(260px, 30vw, 460px)，内边距 10px，说明位于下方 12px。垂直节奏以 8px 为倍数。
- 圆角：图版、边框与面板圆角均为 0。胶囊按钮 999px。光标环、深度仪标记与光晕为正圆形。

## 动效语言
- 全局缓动：入场使用 cubic-bezier(.2,.8,.2,1)；所有滚动关联效果由深度值直接 scrub 驱动，而非按时间播放。光标、生物互动与光晕使用阻尼函数 damp(a, b, λ, dt) = a + (b − a)(1 − e^(−λ·dt))。
- 深度映射：#dive 绑定 ScrollTrigger（start 'top top'，end 'bottom top'）输出 p ∈ [0, 1]。分带 i = min(floor(p·N), N−1)，带内进度 u = p·N − i，深度 depth = start_i + u·(end_i − start_i)。#dive 前为 0，#finale 中为 MAX，每帧所有视觉读取同一深度值。
- 背景色：每帧在线性 RGB 空间插值各深度色标（0 m Surface、60 m Shallows、200 m Lagoon、600 m Dusk、1000 m Indigo、0.4·MAX Midnight、0.7·MAX Abyssal、MAX Floor），对自定义 ZONES 中不严格递增的色标予以剔除。
- 章节按带内位置 u 淡入淡出：opacity = smoothstep(c−0.16, c−0.08, u) × (1 − smoothstep(c+0.08, c+0.16, u))；translateY = (c − u) × 180px；标题第二行相对第一行滞后 0.025 u。
- 图版顶部经过视口 100% 至 60% 时以 clip-path inset(100% 0 0 0) → inset(0) 滚动揭示，内部图片缩放 1.12 → 1 并纵向位移 −6% → 6%（视差）。滤镜：t = clamp(depth / 1200, 0, 1)，saturate(1 − 0.7t) brightness(1 − 0.5t)。
- 画布循环（requestAnimationFrame，标签页隐藏时暂停）：海雪随滚速向上流逝，光柱摇曳并在 220 m 前消散，生物搏动并响应光标，终章光晕在长按时持续蓄能。
- 读数数字每帧以等宽数字更新；分带名切换通过单行遮罩在 0.45s 内向上滑入。
- prefers-reduced-motion：启用原生滚动（关闭 Lenis），章节仅透明度淡入淡出（无位移），取消图版视差与裁切揭示（直接淡入），海雪静态绘 40 颗，关闭光柱摇曳，生物静止常亮，终章文案直接显示无需长按，关闭自定义光标。

## 视觉与图像风格
前三个分带使用六张来自 NOAA（经 Wikimedia Commons）的公有领域实拍照片：仰望巨藻、巨藻与鱼群、大眼鲹鱼群、深海冷水珊瑚丘、管水母与北极栉水母。保留原始比例，仅按深度通过 CSS 滤镜降饱和与压暗。其余视觉全部由代码绘制：水线、太阳、光柱、海雪、水母、灯笼鱼、鮟鱇鱼、海床、终章生物、颗粒、暗角、光标与网站图标。无人物、无潜水员面孔、无商业标志。

## 品牌语气
克制、精准、略带诗意。使用简短的陈述句和真实数据，不用感叹号，不做夸张渲染。标题如优秀博物馆的展签，正文则是平实准确的一两句科普。

---
灵感来源：Descent — an interactive scroll journey from the ocean surface to the abyss（作者 @ohmiler） — https://ohmiler.github.io/opus-5.5/underwater-journey/
— VibeFather 原创提示词 · https://vibefather.ai/t/ocean-depth-scroll-explainer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
