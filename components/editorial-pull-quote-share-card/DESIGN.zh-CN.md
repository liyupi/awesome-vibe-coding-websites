---
name: "大报编辑引文分享卡"
name_en: "Editorial Pull-Quote Share Card"
rounded: "none"
colors:
  archival_newsprint_canvas: "#F3EFE4"
  broadsheet_press_sheet: "#FAF7F0"
  letterpress_obsidian_ink: "#151412"
  aged_ledger_muted_ink: "#6B655B"
  newsprint_hairline_rule: "#D8D1C2"
  broadsheet_crimson_accent: "#991B1B"
  amber_marker_highlight: "#F4D06F"
  sage_press_highlight: "#B9D4BE"
  crimson_rose_highlight: "#E9B4B2"
typography:
  classic_broadsheet_pull_quote_serif_mode_masthead_title: { family: "Playfair Display", weights: [500, 600, 700] }
  editorial_sans_pull_quote_mode_author_byline_toolbar_drawer_ui: { family: "Inter", weights: [400, 500, 600] }
  masthead_folio_index_issue_xiv_design_criticism_word_counter_tsx_code: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "全屏 100dvh 居中弹性画廊舞台，将一枚宽 clamp(540px, 48vw, 660px) 的大报引文划词与分享卡正中置于 #F3EFE4 新闻纸留白中，内边距 28px/26px、引文行高 1.42；390x844 手机端宽 calc(100vw - 24px) 且 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "2px 锐利活版纸张转角；3px 柔和记号笔高亮色块；2px 利落编辑工具栏开关；9999px 右下角控制胶囊。"
---

# 大报编辑引文分享卡 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **典藏新闻纸底** `#F3EFE4` — 100dvh 均匀纯色温润新闻纸画廊舞台画布
- **大报活版纸面** `#FAF7F0` — 精致抬升的引文印刷纸卡主体表面
- **活版铅墨黑** `#151412` — 主衬线引文铅墨、经典双细线与反白墨块高亮（对比度 >15.5:1）
- **旧账册铅灰** `#6B655B` — 报眉专栏签、划词提示与次级编辑元数据（对比度 >5.2:1）
- **新闻纸分栏线** `#D8D1C2` — 柔和内部分栏线、工具栏接缝与次要按钮描边
- **大报朱红点缀** `#991B1B` — 装饰起始大引号、专栏红点与 Crimson 高亮下划线
- **琥珀荧光标记** `#F4D06F` — 默认暖金毡头记号笔划词色板
- **鼠尾草绿标记** `#B9D4BE` — 典藏植萃浅绿毡头记号笔划词色板
- **朱砂玫瑰标记** `#E9B4B2` — 克制朱红浅绯编辑划词色板

## 字体排版
- **经典大报引文（Serif 模式）与报头标题** — Playfair Display（OFL），字重 500/600/700。请自托管字体文件。
- **编辑无衬线模式（Editorial Sans）、作者署名、工具栏与抽屉界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **报眉专栏索引（ISSUE XIV · DESIGN CRITICISM）、标词计数与 TSX 代码** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性画廊舞台，将一枚宽 clamp(540px, 48vw, 660px) 的大报引文划词与分享卡正中置于 #F3EFE4 新闻纸留白中，内边距 28px/26px、引文行高 1.42；390x844 手机端宽 calc(100vw - 24px) 且 0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯排版大报双细线、原创 SVG 编辑引号纹饰、本地 Canvas 2× PNG 渲染器与 Lucide 矢量图标——零外部图片或 CDN 链接。

## 形状与圆角
- 圆角规范：2px 锐利活版纸张转角；3px 柔和记号笔高亮色块；2px 利落编辑工具栏开关；9999px 右下角控制胶囊。（规范档位：`none`）

## 动效语言
- 单词记号笔高亮：点击单个词语时在 180ms cubic-bezier(0.22, 1, 0.36, 1) 内平滑扫入高亮底色并伴随细微上浮。
- 荧光色板切换：在 Amber、Sage、Crimson、Ink 之间切换时，全部高亮词在 220ms 内同步平滑过渡色彩。
- 内联编辑器显隐：切换「编辑引文」时在 220ms 内柔和展开高度与透明度，避免舞台整体突兀跳动。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，高亮填色与模式切换即时清晰呈现。

## 品牌语气
经典纸媒大报权威感、温润新闻纸触感、克制编辑排版与零门槛创作者实用性。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/editorial-pull-quote-share-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
