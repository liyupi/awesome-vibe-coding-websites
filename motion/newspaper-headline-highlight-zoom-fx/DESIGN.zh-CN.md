---
name: "报纸头条荧光划重点推进动效"
name_en: "Newspaper Headline Highlight Zoom FX"
rounded: "none"
colors:
  warm_rag_newsprint: "#F2E9DA"
  darkroom_studio_desk: "#14110E"
  pressroom_carbon_ink: "#181512"
  fluorescent_canary_marker: "#FACC15"
  vermilion_signal_stamp: "#EF4444"
  fold_crease_ochre: "#DFD1B8"
  lead_column_charcoal: "#4A423A"
  aged_ledger_rule: "#8B7E6E"
typography:
  broadsheet_masthead_highlighted_focal_headline: { family: "Playfair Display Variable", weights: [600, 700, 800] }
  editorial_deck_subhead_pull_stat_broadsheet_body_columns: { family: "Newsreader Variable", weights: [400, 500, 600] }
  edition_ledger_stamp_diagram_telemetry_timecode_code_export: { family: "JetBrains Mono Variable", weights: [500, 600] }
spacing: "全视口锁定零滚动影棚画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-2 sm:p-5 bg-[#14110E]`），居中锁定 16:9 或 9:16 比例且零横向溢出。16:9 桌面端顶部 9%-18% 排布报头、居中偏左双栏区（22%-84%）展示主标题/副题/高亮数据，右侧呈现网点示意图；9:16 竖屏裁切为微距专题专栏，报头居 10%-17%、大号主标题居 21%-42%、副题居 44%-53%、高亮核心数据居 56%-66%、正文居 69%-86%，为右下角小胶囊留足净空。"
radius: "活版分栏线与报头细线 0px 直角，斜头荧光笔触 2px 有机微倒角，右下角控制胶囊 9999px 全圆角，弹出抽屉 16px 圆角。"
---

# 报纸头条荧光划重点推进动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖调棉质新闻纸** `#F2E9DA` — 核心复古大报纸面底色，叠加确定性棉纤维细微纸张颗粒
- **暗房影棚桌台** `#14110E` — 零边框纪录片舞台外框底色与微距镜头四角暗角基调
- **铅印碳黑油墨** `#181512` — 高对比度活版黑墨色，用于报头、Playfair Display 主标题、核心数据与分栏线
- **荧光金丝雀黄** `#FACC15` — 默认 [HIGHLIGHT_COLOR]，用于划过焦点主标题与核心数据的半透明发光斜头荧光笔迹
- **信号朱红印记** `#EF4444` — 辅助醒目调查报道强调色，用于专题报道旗标、引言竖线以及可选朱红荧光笔预设
- **折痕暖赭影** `#DFD1B8` — 柔和的大报中缝纸折阴影渐变与复古示意图淡赭底衬
- **正文铅灰炭** `#4A423A` — 清晰易读的次级印墨色，用于正文栏、记者署名与示意图注记
- **典藏细线灰** `#8B7E6E` — 精细分栏毛细线、报头版次等宽印记以及网点示意图网格线

## 字体排版
- **报头刊名与荧光焦点主标题** — Playfair Display Variable（OFL），字重 600/700/800。请自托管字体文件。
- **报道导语副题、核心数据提要与大报正文栏** — Newsreader Variable（OFL），字重 400/500/600。请自托管字体文件。
- **版次印记、示意图遥测标注、时间码与代码导出** — JetBrains Mono Variable（OFL），字重 500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口锁定零滚动影棚画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-2 sm:p-5 bg-[#14110E]`），居中锁定 16:9 或 9:16 比例且零横向溢出。16:9 桌面端顶部 9%-18% 排布报头、居中偏左双栏区（22%-84%）展示主标题/副题/高亮数据，右侧呈现网点示意图；9:16 竖屏裁切为微距专题专栏，报头居 10%-17%、大号主标题居 21%-42%、副题居 44%-53%、高亮核心数据居 56%-66%、正文居 69%-86%，为右下角小胶囊留足净空。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高 DPI HTML5 Canvas 2D 暖调新闻纸大报：确定性棉纤维纹理贴片、中缝折痕阴影、双线报头、朱红专题旗标、虚构调查正文栏、网点版画微电网示意图、斜头半透明荧光笔迹与光学微距暗角，零外部图片。

## 形状与圆角
- 圆角规范：活版分栏线与报头细线 0px 直角，斜头荧光笔触 2px 有机微倒角，右下角控制胶囊 9999px 全圆角，弹出抽屉 16px 圆角。（规范档位：`none`）

## 动效语言
- 确定性 60fps renderAt(ctx, width, height, tSeconds, config) 6.0 秒无缝循环，同步挂载 window.__VF_RENDER_AT__(t)。默认加载与 prefers-reduced-motion 均直接定格/起播于 t = 2.40s 纪录片高潮帧（1.16x 微距推进、-2.8deg 倾角、双道荧光划重点已完整点亮）。
- 阶段 1（t = 0.00s 至 1.05s — 微距镜头推进与主标题荧光划过）：从清晰可读的大报全景（scale 1.03、倾角 -1.0deg）沿 cubic-bezier(0.22, 1, 0.36, 1) 推近主标题，第一道斜头荧光笔自左向右划过标题各行。
- 阶段 2（t = 1.05s 至 2.10s — 核心数据划重点与浅景深锁定）：镜头继续推进锁定焦点（scale 1.12 -> 1.18、倾角 -2.2deg -> -3.0deg），第二道发光荧光笔划过 [KEY_STAT]，上下边缘渐入浅景深暗化。
- 阶段 3（t = 2.10s 至 4.85s — 纪录片定格审视与手持微呼吸）：维持微距高潮景别（scale 1.18 -> 1.21），伴随确定性多谐波手持呼吸漂移（+/- 3px、+/- 0.25deg）与细微纸纹呼吸感，印刷数据全程恒定。
- 阶段 4（t = 4.85s 至 6.00s — 顺滑光学回拉复位）：镜头从 scale 1.21 平滑回拉至 1.03、倾角回至 -1.0deg，荧光笔迹柔和退隐，无缝衔接 t = 6.00s === 0.00s。

## 品牌语气
富有触感的深度调查纪录片电影感：暖调典藏新闻纸、锐利铅印碳墨、醒目的荧光黄与朱红马克笔重点标记、浅景深微距镜头层次与沉稳的传统大报排版权威感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/newspaper-headline-highlight-zoom-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
