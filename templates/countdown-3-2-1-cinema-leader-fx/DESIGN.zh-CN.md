---
name: "电影级 3-2-1 片头倒计时动效"
name_en: "Countdown 3-2-1 Cinema Leader FX"
rounded: "none"
colors:
  silver_halide_obsidian: "#09090B"
  darkroom_matte_slate: "#141417"
  optical_silver_white: "#F4F4F0"
  cinema_tally_red: "#EF4444"
  tungsten_neutral_ash: "#A1A1AA"
  precision_hairline_zinc: "#3F3F46"
  negative_print_paper: "#F3F2EC"
  carbon_ink_print: "#111113"
typography:
  monumental_3_2_1_countdown_numerals_finale_headline: { family: "Space Grotesk Variable", weights: [600, 700] }
  editorial_finale_serif_accent_studio_kicker: { family: "Cormorant Garamond Variable", weights: [500, 600, 700] }
  viewfinder_telemetry_reel_stamp_live_frame_counter_timecode_code_export: { family: "JetBrains Mono Variable", weights: [500, 600, 700] }
spacing: "全视口锁定零滚动展台画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`）。在 `16:9`、`1:1` 与 `9:16` 间无缝自适应，确保在 1440x900 桌面端与 390x844 移动端均与右下角控制胶囊保持 >= 72px 底部净空。在 `renderAt()` 内，外围四角 L 形取景框稳健内缩（桌面端 `5.5%`，窄屏 390px 移动端 `6%`），同心校准环严格光学居中（`outerR = min(width, height) * 0.30`），四角遥测徽标（左上 `[BRAND]`、右上 `[REEL_CODE]`、左下实时帧计数器）紧凑克制，在各种画幅下严格零重叠。"
radius: "锐利 9999px 同心光学校准环、零圆角 0px 精密十字刻度与取景器 L 形角标、9999px 暗房磨砂浮动控制胶囊、16px Studio 弹层抽屉。"
---

# 电影级 3-2-1 片头倒计时动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **银盐黑曜暗房** `#09090B` — 默认深邃暗房展台底色，以强烈影院对比度衬托锐利单色准线与雷达扫掠弧线
- **暗房哑光岩灰** `#141417` — 克制的暗角压边层次、机械快门叶片表面与磨砂右下角控制胶囊底面
- **光学银白高光** `#F4F4F0` — 默认 [ACCENT_COLOR]，驱动超大 3-2-1 数字、压轴主标题、十字准星与流光雷达扫掠指针
- **影棚讯号红** `#EF4444` — 可选经典广电讯号红点缀色片与精致录制状态提示点
- **钨丝中性灰** `#A1A1AA` — 宽字距杂志感副标题、外环 60 格刻度盘、取景角标与时间码读数
- **精密锌灰发丝** `#3F3F46` — 贯穿全幅的光学十字轴线、次级同心校准环与细腻快门片门分隔线
- **负片印纸象牙** `#F3F2EC` — 可选反色单色杂志印纸展台预设，强烈反衬纯黑十字准星与倒计时数字
- **炭黑油墨印字** `#111113` — 负片印纸模式启用时的核心数字与光学准线主色

## 字体排版
- **纪念碑式 3-2-1 倒计时数字与压轴主标题** — Space Grotesk Variable（OFL），字重 600/700。请自托管字体文件。
- **杂志感压轴衬线点缀与工作室眉标** — Cormorant Garamond Variable（OFL），字重 500/600/700。请自托管字体文件。
- **取景器遥测、卷号标识、实时帧计数器、时间码与代码导出** — JetBrains Mono Variable（OFL），字重 500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：全视口锁定零滚动展台画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-3 pb-20 sm:p-6`）。在 `16:9`、`1:1` 与 `9:16` 间无缝自适应，确保在 1440x900 桌面端与 390x844 移动端均与右下角控制胶囊保持 >= 72px 底部净空。在 `renderAt()` 内，外围四角 L 形取景框稳健内缩（桌面端 `5.5%`，窄屏 390px 移动端 `6%`），同心校准环严格光学居中（`outerR = min(width, height) * 0.30`），四角遥测徽标（左上 `[BRAND]`、右上 `[REEL_CODE]`、左下实时帧计数器）紧凑克制，在各种画幅下严格零重叠。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高清 HTML5 Canvas 2D 单色影院片头视觉：精密光学十字准线、四角取景 L 形角标、带 60 格刻度盘的双层同心校准环、顺时针发光圆锥雷达扫掠扇区、超大等宽 3-2-1 数字、双叶片机械快门光圈转场、杂志感压轴标题卡以及确定性银盐微颗粒，零外部图片。

## 形状与圆角
- 圆角规范：锐利 9999px 同心光学校准环、零圆角 0px 精密十字刻度与取景器 L 形角标、9999px 暗房磨砂浮动控制胶囊、16px Studio 弹层抽屉。（规范档位：`none`）

## 动效语言
- 确定性 60fps renderAt(ctx, width, height, tSeconds, config) 无缝 5.5 秒循环并挂载至 window.__VF_RENDER_AT__(t)。实时加载自 t = 0.45s 平滑起播，确保精密十字准线、双校准环、顺时针扫掠雷达扇区与超大等宽数字「3」开屏即清晰璀璨、光学居中（绝无空白或黑屏首帧！）。启用 prefers-reduced-motion 时静态定格于 t = 0.45s（经典数字「3」倒计时主视构图）。
- 阶段 1（t = 0.00s 至 3.00s — 3-2-1 雷达扫掠倒计时）：均分为三段利落的 1.0 秒节拍（0.00s-1.00s 为 `3`，1.00s-2.00s 为 `2`，2.00s-3.00s 为 `1`）。每拍内发光雷达指针自 12 点钟方向顺时针完整扫掠 360 度并拖曳柔和渐变半透圆锥光扇；每个整秒节点闪耀一圈利落同心提示光环（`120ms` 衰减）、触发数字微弹缩放（`1.07 -> 1.00`）、推进等宽取景帧计数器，并在用户解除静音后同步奏响经典 1000Hz Web Audio 同步滴声。
- 阶段 2（t = 3.00s 至 3.42s — 机械快门光圈揭幕）：精密哑黑水平对开闸门（或多边形光圈）快门叶片在 `t = 3.00s -> 3.12s` 利落瞬闭并闪出锐利光学狭缝高光，随即沿 `t = 3.12s -> 3.42s`（`cubic-bezier(0.22, 1, 0.36, 1)`）流畅向两侧弹开，揭晓下方纪念碑式杂志感压轴主标题。
- 阶段 3（t = 3.42s 至 5.05s — 杂志感压轴主标驻留）：呈现 `[BRAND]` 宽字距大写眉标、伴随细微字距收敛（`+0.06em -> +0.02em`）的自适应 `[FINALE_HEADLINE]`、自中央向两侧伸展的精致发丝分隔线以及 `[SUBTITLE]`，外框辅以克制取景角标与鲜活的银盐细微颗粒。
- 阶段 4（t = 5.05s 至 5.50s — 无缝机械快门复位）：精密快门叶片在 `t = 5.05s -> 5.50s` 干脆掠过并顺滑露出已点亮的数字「3」十字准星画面，无缝衔接回 `t = 5.50s === 0.00s`，绝无黑屏停顿或空白断层。

## 品牌语气
锐利单色杂志感现代影院：深邃银盐黑曜暗房层次、瑞士建筑级光学取景十字线、纪念碑式高对比排版、精密机械快门节奏与克制克己的影棚秩序感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/countdown-3-2-1-cinema-leader-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
