---
name: "哥特尖拱玫瑰花窗片头动效"
name_en: "Gothic Cathedral Arch Title Sting"
rounded: "none"
colors:
  pitch_obsidian_vault: "#09080A"
  carved_basalt_depth: "#151318"
  bone_parchment_ink: "#EAE4D7"
  oxblood_crimson_glass: "#8C1D2C"
  pewter_stone_filigree: "#6B6670"
  warm_amber_candlelight: "#D99A4E"
  tarnished_ash_silver: "#9A939E"
  sanctuary_gold_confirm: "#C89B54"
typography:
  stately_engraved_gothic_display_title_nocturne_volume_ix: { family: "Cinzel", weights: [500, 600, 700] }
  poetic_italic_sanctuary_epigraph_imprint_stamp: { family: "Cormorant Garamond", weights: [400, 500, 600] }
  controls_popover_inputs_sanctuary_palettes_capsule_labels: { family: "Inter", weights: [400, 500, 600] }
  frame_counter_slide_over_code_drawer: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全出血 100vw x 100dvh 极黑曜石（#09080A）教堂圣殿舞台，零滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端双模压尖拱与旋转 12 瓣玫瑰花窗居中占据约 86% 宽 × 84% 高；9:16 与 390x844 竖屏移动端拉升为高耸教堂尖窗构图（约 90% 宽 × 80% 高，胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。"
radius: "哥特尖拱顶点、三叶石尖与倒角石格严格采用 0px 锐利石雕棱角；右下角悬浮操作胶囊采用 999px 全胶囊圆角；控制/导出弹层采用 14px 圆角；输入框、预设与色板芯片采用 8px 圆角。"
---

# 哥特尖拱玫瑰花窗片头动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **极黑曜石穹底** `#09080A` — 全出血 100dvh 教堂黑曜石背景与中央高对比标题圣殿托底
- **雕凿玄武石影** `#151318` — 教堂尖拱内凹石雕倒角、外侧石柱暗影与深景暗角
- **骨白羊皮纸墨** `#EAE4D7` — 庄严高对比雕版 Cinzel 展示标题（NOCTURNE · VOLUME IX）与受烛光轻拂的拱肋高光
- **牛血猩红彩窗** `#8C1D2C` — 深沉彩绘玻璃猩红内光、中央纹章菱饰与玫瑰花窗瓣晕
- **锡灰石雕花丝** `#6B6670` — 精密哥特尖拱双模压线脚、三叶石尖与缓速旋转的几何玫瑰花窗石格
- **暖琥珀烛光** `#D99A4E` — 自下拱台轻柔呼吸升腾的暖烛晕光，映照拱肋、字缘与飘浮香灰余烬
- **暗银石灰丝线** `#9A939E` — 纤细建筑括弧标线、题词副标字色与四角四叶饰角花
- **圣殿鎏金确认色** `#C89B54` — 激活态悬浮胶囊高亮、播放指示点与代码抽屉复制确认色

## 字体排版
- **庄严雕版哥特展示主标题（NOCTURNE · VOLUME IX）** — Cinzel（OFL），字重 500/600/700。请自托管字体文件。
- **诗意斜体圣殿题词与印记铭文** — Cormorant Garamond（OFL），字重 400/500/600。请自托管字体文件。
- **控制弹层输入框、圣殿色板与胶囊标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **帧数计与右侧滑出代码抽屉** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全出血 100vw x 100dvh 极黑曜石（#09080A）教堂圣殿舞台，零滚动、零常驻顶栏/侧栏/底栏。1440x900 桌面端双模压尖拱与旋转 12 瓣玫瑰花窗居中占据约 86% 宽 × 84% 高；9:16 与 390x844 竖屏移动端拉升为高耸教堂尖窗构图（约 90% 宽 × 80% 高，胶囊上方预留 >= 72px 安全净空）。右下角唯一折叠胶囊距边缘 16px（高度 <= 40px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 极黑曜石教堂石雕建筑（#09080A）：双锡灰花丝尖拱（#6B6670）、12 瓣缓转玫瑰花窗配牛血猩红（#8C1D2C）彩窗光晕、暖琥珀烛光呼吸（#D99A4E）与骨白羊皮纸（#EAE4D7）Cinzel 雕版大字。零外部贴图或商标。

## 形状与圆角
- 圆角规范：哥特尖拱顶点、三叶石尖与倒角石格严格采用 0px 锐利石雕棱角；右下角悬浮操作胶囊采用 999px 全胶囊圆角；控制/导出弹层采用 14px 圆角；输入框、预设与色板芯片采用 8px 圆角。（规范档位：`none`）

## 动效语言
- 严格由流逝秒数 t 驱动的确定性 60fps 8.0 秒无缝循环（480 帧，支持 0.5x–2.0x 变速），经由 renderGothicFrame(ctx, w, h, t, config) 纯函数计算并对外暴露 window.__vfSeek(t)，依托 12 重对称保证首尾一致。
- 关键第 0 帧即刻炽然点亮（0.00s–1.20s）：哥特尖拱、三叶石尖、牛血猩红与暖烛光照亮的玫瑰花窗及 NOCTURNE · VOLUME IX 大字在 t = 0.00s 即清晰呈现。
- 12 重对称玫瑰花窗连续缓转（0.00s–8.00s）：双层同心玫瑰花窗石格在黑曜对比核心后方恒速缓转（每循环 30°），主标题始终清晰。
- 暖琥珀烛光呼吸与猩红彩窗微芒（0.00s–8.00s）：暖琥珀烛光（#D99A4E）沿拱肋呼吸起伏并于 t = 2.00s 与 t = 6.00s 点亮牛血猩红（#8C1D2C）彩窗棱芒。
- 飘浮香灰余烬与减弱动效回退：36 颗香灰余烬沿周期气流缓升；遵循 prefers-reduced-motion: reduce 时确定性定格于 t = 2.00s 烛光呼吸峰值帧。

## 品牌语气
庄严新哥特教堂戏剧美学——极黑曜石殿墙、骨白羊皮纸铭刻大字、深沉牛血猩红彩窗微光、锡灰石雕花丝与静谧暖琥珀烛影。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/gothic-cathedral-arch-title-sting · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
