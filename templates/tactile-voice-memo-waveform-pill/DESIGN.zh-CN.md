---
name: "拟物触感语音备忘录波形胶囊"
name_en: "Tactile Voice Memo Waveform Pill"
rounded: "full"
colors:
  acoustic_vermilion: "#E85D3F"
  warm_amber_peak: "#F59E0B"
  studio_teal: "#14B8A6"
  velvet_slate_glass: "#0F1624"
  anodized_obsidian: "#0A0D12"
  archival_warm_paper: "#F5F3EE"
  frosted_rim: "#2A3447"
  porcelain_ink: "#F8FAFC"
  slate_whisper: "#94A3B8"
typography:
  brand_wordmark_speaker_title_studio_section_labels: { family: "Space Grotesk", weights: [500, 600, 700] }
  memo_captions_transcript_peek_lines_control_dock_labels: { family: "DM Sans", weights: [400, 500, 600] }
  tabular_elapsed_total_timers_1x_1_5x_2x_speed_badge_scrub_tooltip_tsx_code_viewer: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "视口居中原子组件工作室韵律：min-h-dvh 纵向弹性布局，顶部 56px 干练工作室栏，宽裕居中舞台（px-3 sm:px-6，py-6 sm:py-10）在首屏中央托举 max-w-[600px] w-full 语音备忘录胶囊，下方紧随 max-w-[600px] w-full 紧凑控制栏，确保在 1440x900 桌面端与 390x844 移动端下 48 柱播放器与复制 TSX 按钮均触手可及。"
radius: "主语音备忘录胶囊外框 32px（rounded-[32px]），配 9999px 正圆播放/暂停键与 9999px 倍速胶囊；波形柱默认 9999px 圆头胶囊（细针模式为 2px 锐利端点）；底部控制栏 16px，滑出代码抽屉顶部圆角 24px。"
---

# 拟物触感语音备忘录波形胶囊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **声学朱砂** `#E85D3F` — 主触感强调色（[ACCENT_HEX]），用于已播波形柱体、播放/暂停按钮光晕与主复制 TSX 按钮
- **暖琥珀峰值** `#F59E0B` — 拖拽搓动时间气泡、活跃播放头细线与谐波峰顶的温润微光点缀
- **工作室青绿** `#14B8A6` — 音频活跃状态灯、倍速切换高亮强调与代码复制成功勾选徽章
- **丝绒板岩玻璃** `#0F1624` — 默认 Glass 主题下磨砂半透明胶囊背后的静谧深邃画布底色
- **阳极黑曜石** `#0A0D12` — Obsidian 主题下的哑光深色硬件画布，搭配 #141923 精密凹槽胶囊壳体
- **档案暖白纸** `#F5F3EE` — Paper 主题下的触感日光画布，搭配纯白 #FFFFFF 胶囊表面与 #18181B 石墨深墨文字
- **磨砂棱线** `#2A3447` — 深色主题中锐利的 1px 光学边缘高光线与精致胶囊描边
- **瓷白主墨** `#F8FAFC` — Glass 与 Obsidian 主题下高对比度的发言人标题、倍速数字与当前时间读数
- **轻语板岩灰** `#94A3B8` — 辅助时长读数、未播放波形柱与低干扰工作室标签

## 字体排版
- **品牌字标、发言人标题与工作室模块标签** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **备忘录说明、同步字幕预览行与控制栏标签** — DM Sans（OFL），字重 400/500/600。请自托管字体文件。
- **等宽已播/总时长计时、1x/1.5x/2x 倍速徽章、搓动时间气泡与 TSX 代码预览器** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：视口居中原子组件工作室韵律：min-h-dvh 纵向弹性布局，顶部 56px 干练工作室栏，宽裕居中舞台（px-3 sm:px-6，py-6 sm:py-10）在首屏中央托举 max-w-[600px] w-full 语音备忘录胶囊，下方紧随 max-w-[600px] w-full 紧凑控制栏，确保在 1440x900 桌面端与 390x844 移动端下 48 柱播放器与复制 TSX 按钮均触手可及。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制的交互式 SVG 与光学 CSS 工艺：锐利的 48 柱响应式矢量波形搓动器（含渐变进度遮罩与悬停指示细线）、原创几何 [BRAND] 声波胶囊 SVG 标志、播放态声学环形呼吸脉冲以及 Glass / Obsidian / Paper 三套柔和弥散工作室光影，零外部图片或位图。

## 形状与圆角
- 圆角规范：主语音备忘录胶囊外框 32px（rounded-[32px]），配 9999px 正圆播放/暂停键与 9999px 倍速胶囊；波形柱默认 9999px 圆头胶囊（细针模式为 2px 锐利端点）；底部控制栏 16px，滑出代码抽屉顶部圆角 24px。（规范档位：`full`）

## 动效语言
- 播放/暂停键按下时具备干脆的拟物按压回弹（scale 0.92 -> 1），同时以弹簧缓动（stiffness 460, damping 28）丝滑完成播放三角与双竖杠暂停图标的形变切换。
- 全部 48 根波形柱均支持单点跳转、Pointer Capture 连续指针拖拽搓动与悬停预览——指针经过处柱体轻微抬升，并在搓动位置正上方浮现等宽时间戳提示气泡。
- 处于播放状态时，移动播放头周围的波形柱会随程序化 Web Audio 人声和弦包络产生细腻柔和的有机谐波律动（遵循 prefers-reduced-motion，开启时保持稳健干净的进度填充）。
- 点击循环切换倍速胶囊（1x -> 1.5x -> 2x）在胶囊内部触发垂直弹簧翻滚里程表动效，并实时同步调整播放时钟速率与 Web Audio 合成节奏。
- 在 Glass、Obsidian 与 Paper 三套主题间切换时，背景亮度、磨砂高光描边与柱体对比度在 260ms 内顺滑过渡，零布局抖动。
- 手势触发的 Web Audio API 合成器在播放时演奏温暖旋律和弦人声垫预览，并在波形搓动步进与倍速切换时叠加极轻的机械咔嗒声，随时可通过顶部栏静音按钮控制。

## 品牌语气
精密拟物声学硬件工艺：温润珊瑚朱砂能量点亮丝绒玻璃、阳极氧化黑曜石与档案级暖纸表面，静谧、锐利、零杂讯。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/tactile-voice-memo-waveform-pill · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
