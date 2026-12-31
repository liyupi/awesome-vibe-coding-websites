---
name: "动态歌词音乐视频创作工作台"
name_en: "Kinetic Lyrics Music Video Maker"
rounded: "full"
colors:
  theater_void: "#06070B"
  mastering_console: "#0F121A"
  anodized_surface: "#171C28"
  silver_screen_ivory: "#F3EFE6"
  studio_slate_ink: "#A6B0C6"
  vermilion_flare: "#FF4D3D"
  anamorphic_cyan: "#38D9F5"
  tungsten_gold: "#F4B860"
  signal_mint: "#34D399"
typography:
  sculptural_bold_display_for_swiss_impact_and_shatter_beat_kinetic_lyrics: { family: "Syne", weights: [600, 700, 800] }
  filmic_editorial_serif_roman_and_italic_for_analog_editorial_and_minimal_whisper_kinetic_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  precision_geometric_sans_for_mastering_console_ui_controls_and_neon_horizon_lyric_display: { family: "Space Grotesk", weights: [400, 500, 600, 700] }
  monospace_for_smpte_timecodes_lrc_timestamp_badges_bpm_fft_meters_and_frame_counters: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 母带级单屏工作站网格：顶部 56px 磨砂播控与导出栏、左侧 296px 音频与视觉导演面板、中央宽敞 60fps 影院画布（20px–28px 影院留白）、右侧 328px 时间戳歌词与 LRC 面板，以及底部 112px 交互式波形时间轴与 32px 页脚条。移动端（< 1024px）将紧凑 16:9 实时电影画布与播控条吸顶固定在 52px 顶栏下方（约 220px 高），下方切换风格与编辑歌词始终即时可见，触控热区 >= 44px 且零水平溢出。"
radius: "阳极氧化电影硬件圆角：主影院视口框与弹窗 14px，动态风格瓷砖、曲目卡与主导出按钮 10px，歌词行与分段开关 8px，画幅切换、BPM 徽章与 REC 指示灯 999px 全圆角。"
---

# 动态歌词音乐视频创作工作台 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **影院墨夜** `#06070B` — 全屏影院画布主底色与深邃曜石舞台背景
- **母带控制台** `#0F121A` — 阳极氧化深色顶栏、左右工作室面板与底部波形播控栏，配 1px rgba(255,255,255,0.09) 细边框
- **阳极氧化浮层** `#171C28` — 激活态歌词卡点行、动态风格选择卡片、分段胶囊与输入框底色
- **银幕象牙白** `#F3EFE6` — 动态歌词主体墨色、主标题文字与高对比度工作室控件
- **棚拍冷灰墨** `#A6B0C6` — 次级标签、SMPTE 时间码、BPM/调式遥测与非当前行歌词，全不透明度且 >= 12px
- **朱红光焰** `#FF4D3D` — 主电影强调色，用于高亮词块、录制 60fps WebM 主按钮、实时 REC 呼吸灯与 Shatter Beat 冲击波
- **变形宽银幕青** `#38D9F5` — 次级流光强调色，用于 Neon Horizon 镜头光晕、播放头指针、FFT 频谱柱与音轨徽章
- **钨丝电影金** `#F4B860` — 编辑电影强调色，用于 Analog Editorial 衬线标题、当前歌词高亮边框与导出 2x PNG 按钮
- **信号薄荷绿** `#34D399` — Web Audio 就绪指示灯、LRC 同步确认与视频导出成功提示

## 字体排版
- **雕塑感粗体展示体（Swiss Impact 与 Shatter Beat 动态歌词）** — Syne（OFL），字重 600/700/800。请自托管字体文件。
- **电影编辑衬线体（Analog Editorial 与 Minimal Whisper 正斜体标题）** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **精密几何无衬线体（母带控制台 UI 与 Neon Horizon 歌词展示）** — Space Grotesk（OFL），字重 400/500/600/700。请自托管字体文件。
- **等宽数据体（SMPTE 时间码、LRC 时间戳、BPM/FFT 电平表与帧计数）** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：1440x900 母带级单屏工作站网格：顶部 56px 磨砂播控与导出栏、左侧 296px 音频与视觉导演面板、中央宽敞 60fps 影院画布（20px–28px 影院留白）、右侧 328px 时间戳歌词与 LRC 面板，以及底部 112px 交互式波形时间轴与 32px 页脚条。移动端（< 1024px）将紧凑 16:9 实时电影画布与播控条吸顶固定在 52px 顶栏下方（约 220px 高），下方切换风格与编辑歌词始终即时可见，触控热区 >= 44px 且零水平溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码确定性 60fps HTML5 Canvas 2D 电影画面与内联 SVG 矢量徽标。零外部音频、零远程图片与视频文件。每套风格均分层绘制体积光渐变、受实时 Web Audio FFT 低/中/高频驱动的粒子场、变形宽银幕水平光晕、声学频谱丝带、瑞士定位网格、程序化 35mm 颗粒与可选电影遮幅。

## 形状与圆角
- 圆角规范：阳极氧化电影硬件圆角：主影院视口框与弹窗 14px，动态风格瓷砖、曲目卡与主导出按钮 10px，歌词行与分段开关 8px，画幅切换、BPM 徽章与 REC 指示灯 999px 全圆角。（规范档位：`full`）

## 动效语言
- 恒定 60fps Canvas 渲染循环：实时呈现逐词动态排版编舞、弹性插值缩放与位移包络、64 段 FFT 频谱、低音驱动粒子发射器、体积径向光晕与细腻 35mm 胶片颗粒。
- 首次点击播放前的实时预览律动：打开即停驻律动于首句核心歌词中段（如 t = 4.6s），呈现自主节拍粒子漂浮与频谱微动；点击播放或按 Space 后平滑切换至真实 Web Audio AnalyserNode FFT 驱动。
- 画幅变形过渡：在 16:9 宽屏、9:16 竖屏与 1:1 方形间切换时，视口外框以 220ms cubic-bezier(0.22, 1, 0.36, 1) 平滑缩放并即时重算排版构图。
- 实时 REC 录制遥测：点击录制 60fps WebM 后朱红录制圆点脉冲跳动，实时展示帧时间码与一键停止下载控件。
- 完整尊重 prefers-reduced-motion: reduce：缓和高频镜头抖动、粒子速度与界面过渡，同时保留清晰的歌词切换与完整导出功能。

## 品牌语气
电影级深色编辑母带工作台：变形宽银幕工作室秩序感、雕塑般的动态排版、朱红与青蓝电影级光影、富有触感的硬件播控精度。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/browser-kinetic-lyrics-music-video-maker · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
