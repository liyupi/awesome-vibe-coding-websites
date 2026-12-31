---
name: "35mm 胶片烧灼与半调网点转场特效"
name_en: "Film Burn Halftone Transition FX"
rounded: "full"
colors:
  darkroom_void: "#070606"
  noir_indigo_plate_a: "#0B101B"
  archival_ivory_plate_b: "#F3ECE1"
  sepia_print_ink: "#16110E"
  tungsten_amber_burn: "#F59E0B"
  halation_crimson: "#E11D48"
  filament_gold_core: "#FDE68A"
  optical_silver_ivory: "#F8FAFC"
  sprocket_charcoal: "#191514"
typography:
  editorial_showcase_plate_display_headlines_scene_a_scene_b: { family: "Cormorant Garamond Variable", weights: [600, 700] }
  editorial_kickers_scene_subtitles_curve_badges_studio_drawer_ui: { family: "Space Grotesk Variable", weights: [500, 600, 700] }
  35mm_sprocket_edge_stamp_frame_counter_timecode_code_export: { family: "JetBrains Mono Variable", weights: [500, 600, 700] }
spacing: "全视口锁定无滚动暗房舞台（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`），在 1440x900 桌面端与 390x844 移动端均与右下角悬浮控制胶囊保留 >= 72px 安全间距；画布左右预留 5.5% 外缘齿孔轨（9:16 为 4.5%），标题严格居中于内侧 76% 安全区并自动适配字号。"
radius: "35mm 光学片门外框 10px 圆角，4px 圆角胶片齿孔，9999px 磨砂暗房控制胶囊，16px 折叠式工作台抽屉。"
---

# 35mm 胶片烧灼与半调网点转场特效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暗房虚空黑** `#070606` — 全视口纯净无冗余工作室舞台底色，衬托居中的 35mm 电影片门画幅
- **午夜靛蓝画幅 A** `#0B101B` — 画面 A 展示板的深邃冷调午夜底色，与温暖胶片烧灼形成强烈冷暖对冲
- **档案象牙白画幅 B** `#F3ECE1` — 画面 B 展示板的温润印刷纸感底色，随半调溶解接缝清晰揭晓
- **深棕褐印墨** `#16110E` — 画面 B 上的高对比标题排版、几何光学环线与清晰编辑分隔线
- **钨丝琥珀烧灼** `#F59E0B` — 默认 [BURN_ACCENT]，点亮 35mm 漏光中间层辉光与当前转场进度高亮
- **晕影绯红** `#E11D48` — 35mm 胶片烧灼外缘与齿孔漫射光晕的有机深红光学乳剂渗色
- **灯丝浅金高光** `#FDE68A` — 紧贴半调溶解波峰边缘的细腻明亮高光光带
- **光学银白** `#F8FAFC` — 清晰的画面 A 展示标题、取景器遥测索引与暗房控制胶囊文字
- **齿孔炭黑** `#191514` — 外缘 35mm 片门边框轨道与右下角磨砂悬浮控制胶囊底色

## 字体排版
- **画面 A 与画面 B 编辑展示板大标题** — Cormorant Garamond Variable（OFL），字重 600/700。请自托管字体文件。
- **编辑眉标、场景副标、曲线徽章与工作台抽屉界面** — Space Grotesk Variable（OFL），字重 500/600/700。请自托管字体文件。
- **35mm 齿孔边缘印记、帧计数器、时间码与代码导出** — JetBrains Mono Variable（OFL），字重 500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：全视口锁定无滚动暗房舞台（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`），在 1440x900 桌面端与 390x844 移动端均与右下角悬浮控制胶囊保留 >= 72px 安全间距；画布左右预留 5.5% 外缘齿孔轨（9:16 为 4.5%），标题严格居中于内侧 76% 安全区并自动适配字号。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 模拟电影图形：冷暖对比双编辑画幅、离屏遮罩斜向半调点阵溶解接缝、多层 35mm 琥珀-绯红漏光耀斑、35mm 齿孔轨、片门微抖动与种子化银盐胶片颗粒，零外部图片或视频。

## 形状与圆角
- 圆角规范：35mm 光学片门外框 10px 圆角，4px 圆角胶片齿孔，9999px 磨砂暗房控制胶囊，16px 折叠式工作台抽屉。（规范档位：`full`）

## 动效语言
- 确定性 60fps renderAt(ctx, width, height, tSeconds, config) 6.0 秒无缝循环并挂载 window.__VF_RENDER_AT__(t)，初始加载从半程溶解峰值主帧 t = 2.40s 起播（prefers-reduced-motion 下定格于 t = 2.40s）。
- 阶段 1（t = 0.00s 至 1.25s）：呈现午夜靛蓝画面 A，右侧齿孔边轨伴随流动的暖琥珀-绯红 35mm 边缘漏光与半调角点质感。
- 阶段 2（t = 1.25s 至 3.15s）：按所选转场曲线在 1.90s 内自右下向左上方扫出 32 度斜向半调点阵溶解波浪与多层琥珀-绯红漏光耀斑，叠加 ±1.8px 确定性片门微抖动，顺滑揭晓象牙白画面 B。
- 阶段 3（t = 3.15s 至 4.25s）：稳定呈现温润档案象牙白画面 B，左缘保留柔和呼吸的琥珀-绯红残余晕影与银盐微颗粒。
- 阶段 4（t = 4.25s 至 6.00s）：反向斜向半调点阵与漏光回扫，于 t = 6.00s === 0.00s 无缝回归午夜画面 A，全程零黑屏空帧。

## 品牌语气
富有触感的 35mm 模拟编辑电影美学：温润钨丝琥珀光学晕影、深绯红乳剂渗色、瑞士印刷级锐利半调网点几何、建筑感暗房克制与画廊级排版对比。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/film-burn-halftone-transition-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
