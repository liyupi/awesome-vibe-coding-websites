---
name: "35mm 胶片接触印相片头动效"
name_en: "Film Strip Contact Sheet Reel FX"
rounded: "full"
colors:
  darkroom_obsidian: "#0A0A0C"
  celluloid_base_black: "#141418"
  silver_paper_white: "#F5F3EE"
  platinum_midtone: "#A8A49C"
  amber_rebate_stamp: "#E5A93B"
  grease_pencil_crimson: "#E11D48"
  light_table_warm_glow: "#EAE6DF"
  darkroom_graphite_hairline: "#27272C"
typography:
  editorial_hero_display_serif: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  studio_controls_clean_sans: { family: "Inter", weights: [400, 500, 600] }
  rebate_numbers_stock_code_timecode_mono: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "全视口 100vw x 100dvh 锁定零滚动工作室画布；35mm 胶片接触印相与推进揭幕画面干净占据 85%+ 视口面积，适配 16:9（默认）、1:1 与 9:16 画幅，桌面端安全边距 >= 20px、移动端 >= 12px，确保在 1440x900 与 390x844 下零裁切。"
radius: "35mm 胶片圆角矩形齿孔 3px、锐利底片画格圆角 2px、右下角紧凑悬浮控制胶囊 9999px、可折叠 Studio 抽屉 14px、色板与输入框 8px。"
---

# 35mm 胶片接触印相片头动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暗房黑曜底色** `#0A0A0C` — 默认深邃观片台外围底色与暗房底片背景
- **赛璐珞片基黑** `#141418` — 35mm 胶片条基体表面，托衬各曝光画格与齿孔轨道
- **银盐相纸纯白** `#F5F3EE` — 高对比度衬线主标 [REEL_TITLE]、建筑受光高光与清晰界面文字
- **铂金中间灰调** `#A8A49C` — 程序化画格内的单色阶调过渡、[SUBTITLE] 与柔和控件元信息
- **琥珀边码压印** `#E5A93B` — 质感通透的琥珀色胶片边码（01A–06A）、三角定位符与 [FILM_STOCK] 印字
- **暗房蜡笔绯红** `#E11D48` — 环绕核心画格 04A 的手绘油性标记蜡笔圈线与边角对勾
- **观片台暖背光** `#EAE6DF` — 透过冲孔齿孔泛出的柔和暖白背光及备选背光观片台背景预设
- **暗房石墨细线** `#27272C` — 右下角紧凑悬浮控制胶囊描边与可折叠 Studio 抽屉分隔线

## 字体排版
- **编辑首屏展示衬线体** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **工作室控件与清爽无衬线** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **边码数字、型号与时间码等宽体** — JetBrains Mono（OFL），字重 500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100vw x 100dvh 锁定零滚动工作室画布；35mm 胶片接触印相与推进揭幕画面干净占据 85%+ 视口面积，适配 16:9（默认）、1:1 与 9:16 画幅，桌面端安全边距 >= 20px、移动端 >= 12px，确保在 1440x900 与 390x844 下零裁切。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码绘制的高清 DPR HTML5 Canvas 2D 模拟单色艺术：六幅风格统一的极简建筑编辑构图、透光冲孔齿孔、琥珀色边码压印、干蜡笔肌理圆圈与确定性银盐胶片颗粒，零外部图片。

## 形状与圆角
- 圆角规范：35mm 胶片圆角矩形齿孔 3px、锐利底片画格圆角 2px、右下角紧凑悬浮控制胶囊 9999px、可折叠 Studio 抽屉 14px、色板与输入框 8px。（规范档位：`full`）

## 动效语言
- 基于 8.0 秒无缝循环的 60fps 确定性 renderAt(t) 时间轴；首次加载从 t = 3.25s 蜡笔圈选进行态流畅续播并进入光学推近揭幕（开启 prefers-reduced-motion 时定格在 t = 5.4s）。
- 胶片输送与片门微颤（0.0s 至 2.6s）：带齿孔的 35mm 接触印相胶片条按横向（或竖向胶片卷模式）携步进输片节奏与亚像素片门微颤滑过，并将核心画格 04A 锁定正中。
- 蜡笔核心画格圈选（2.6s 至 3.9s）：以 [MARKER_COLOR] 绘制干蜡笔刷粗细变化的有机双笔圆圈迅速圈住画格 04A，并在右上角轻挑审片对勾。
- 光学放大镜推近与主标揭幕（3.9s 至 6.9s）：三次缓入缓出镜头推近放大画格 04A 并保留边缘琥珀色 04A 边码与齿孔；[BRAND]、[REEL_TITLE] 与 [SUBTITLE] 在 24fps 银盐颗粒下浮现。
- 拉远过片复位（6.9s 至 8.0s）：光学拉远与利落快进过片平滑衔接循环起点，零跳剪。

## 品牌语气
克制考究的暗房单色编辑工艺——丝绒般银盐影调反差、暖琥珀赛璐珞边码压印、率性蜡笔手工圈选与博物馆级衬线排版。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/film-strip-contact-sheet-reel-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
