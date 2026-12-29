---
name: "黑色电影百叶窗光影片头动效"
name_en: "Noir Venetian Blind Title Opener"
rounded: "none"
colors:
  deep_velvet_black: "#060607"
  darkroom_charcoal: "#121215"
  ivory_silver_highlight: "#F1EFEA"
  silver_halide_mist: "#B8B5AE"
  pewter_penumbra: "#52525B"
  solitary_noir_crimson: "#DC2626"
  warm_tungsten_rim: "#E7E2D8"
typography:
  stark_main_cinema_title_shadowline: { family: "Playfair Display", weights: [400, 500, 600, 700] }
  tracked_chapter_subtitle_chapter_iv_the_archive_studio_imprint_controls_popover_capsule: { family: "Inter", weights: [400, 500, 600] }
  archival_reel_stamp_reel_01_35mm_print_frame_timecode_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全出血 100vw x 100dvh 深天鹅绒黑（#060607）银幕舞台，零滚动与常驻工具栏。1440x900 桌面端 7 道 -26 度斜向百叶窗光柱照亮居中 88px–98px 衬线主标、唯一 8px 猩红圆点与章节副标；390x844 竖屏移动端主标优雅缩至约 42px 零裁边（胶囊上方预留 >= 76px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。"
radius: "0px 宽银幕细线与斜向百叶窗叶片几何；猩红圆点、浮尘与右下角悬浮胶囊 999px；控制/导出弹层 14px；预设与输入框 8px。"
---

# 黑色电影百叶窗光影片头动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深天鹅绒暗黑** `#060607` — 全出血 100dvh 经典黑色电影暗房底幕
- **暗房炭灰** `#121215` — 百叶窗阴影暗槽、细微宽银幕遮幅色调以及右下角操作胶囊底面
- **象牙银高光** `#F1EFEA` — 冷峻 Playfair Display 主标 SHADOWLINE 字母以及百叶窗体积光柱核心高光
- **银盐光雾** `#B8B5AE` — 柔和斜向百叶窗光束漫射、章节副标题字色与反光漂浮尘粒
- **锡灰半影** `#52525B` — 偏转百叶窗叶片的细腻羽化影缘、宽银幕细线与胶片卷号信息
- **孤寂电影猩红** `#DC2626` — 章节分割线中央唯一一枚手术刀般醒目的猩红圆点与激活胶囊指示
- **暖钨丝微晕** `#E7E2D8` — 斜向体积光束掠过衬线笔画时浮现的微弱银盐光晕

## 字体排版
- **冷峻电影主标题（SHADOWLINE）** — Playfair Display（OFL），字重 400/500/600/700。请自托管字体文件。
- **宽字距章节副标、制片厂微印、控制弹层与胶囊** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **胶片卷号、帧号时间码与代码抽屉** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100vw x 100dvh 深天鹅绒黑（#060607）银幕舞台，零滚动与常驻工具栏。1440x900 桌面端 7 道 -26 度斜向百叶窗光柱照亮居中 88px–98px 衬线主标、唯一 8px 猩红圆点与章节副标；390x844 竖屏移动端主标优雅缩至约 42px 零裁边（胶囊上方预留 >= 76px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 银盐黑色电影构图：斜向体积百叶窗光柱、羽化半影、冷峻 Playfair Display 衬线主标、孤寂猩红圆点、光束感应微尘与 35mm 银盐微粒。零外部照片或片名。

## 形状与圆角
- 圆角规范：0px 宽银幕细线与斜向百叶窗叶片几何；猩红圆点、浮尘与右下角悬浮胶囊 999px；控制/导出弹层 14px；预设与输入框 8px。（规范档位：`none`）

## 动效语言
- 严格由流逝秒数 t 驱动的确定性 60fps 8.0 秒无缝循环（480 帧，支持 0.5x–2.0x 变速），经由 renderNoirFrame(ctx, w, h, t, config) 计算并暴露 window.__vfSeek(t)。
- 关键第 0 帧即刻戏剧性点亮（0.00s–1.20s）：t = 0.00s 时 7 道斜向百叶窗光柱已开至 62%，明亮照出 SHADOWLINE、唯一猩红圆点、章节副标与 44 粒浮尘。
- 丝滑明暗开合渐强（0.00s–3.20s）：叶片从 62% 缓缓开至 84% 伴随微幅斜影平推，猩红圆点微脉并呼应可选低沉低音提琴拨弦。
- 光束微尘浮游与银盐呼吸（3.20s–5.60s）：44 粒大气微尘随进出光柱实时明暗闪烁，叠加克制 35mm 银盐微粒。
- 优雅回合至第 0 帧（5.60s–8.00s）：叶片缓归 62%（全程不低于 50% 确保每帧锐利可读）；遵循 prefers-reduced-motion: reduce 时静停于 t = 3.20s。

## 品牌语气
典藏级经典黑色电影明暗对照美学——深邃天鹅绒暗影、刀切般斜向银盐百叶窗光柱、冷峻优雅的象牙衬线排版、手术刀般精准的唯一猩红圆点以及从容克制的银幕气度。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/noir-venetian-blind-title-opener · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
