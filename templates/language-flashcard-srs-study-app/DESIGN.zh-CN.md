---
name: "间隔重复语言闪卡学习应用"
name_en: "Spaced-Repetition Language Study App"
rounded: "full"
colors:
  warm_parchment: "#F5F1E8"
  linen_card: "#FBF9F4"
  archival_cream: "#EBE4D5"
  letterpress_rule: "#D6CCBA"
  sumi_ink: "#1B1917"
  slate_graphite: "#5C574F"
  vermilion_stamp: "#C8402C"
  prussian_cobalt: "#1F4B7A"
  forest_sage: "#2D6A4F"
  ochre_ink: "#B87314"
typography:
  vocabulary_headwords_editorial_headings_book_titles: { family: "Newsreader", weights: [400, 500, 600, 700] }
  ui_navigation_controls_translations_notes: { family: "DM Sans", weights: [400, 500, 600, 700] }
  sm_2_intervals_ipa_phonetics_shortcuts_chart_axes: { family: "IBM Plex Mono", weights: [400, 500, 600] }
spacing: "8px 编辑排版节律；移动端使用 16px 外边距、舒展的 16px 纵向间距，并在底部固定标签栏上方预留 84px 安全留白；平板与桌面端采用固定 252px 典藏米霜左侧栏搭配 28px–36px 内边距的 max-w-[1220px] 流式学习工作区，分栏槽距 24px。"
radius: "居中 3D 词汇闪卡 18px，主面板与抽屉 14px，SM-2 评分按钮与输入框 10px，热力图小方格 6px，词库标签与音节胶囊采用 9999px 全圆角。"
---

# 间隔重复语言闪卡学习应用 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖纸羊皮** `#F5F1E8` — 全视口典藏纸面主画布背景色
- **亚麻卡纸** `#FBF9F4` — 抬升的 3D 闪卡正反面、编辑面板与阅读卡片表面色
- **典藏米霜** `#EBE4D5` — 左侧编辑导航栏、卡叠底层边沿、内嵌控件槽及零复习热力图格子
- **凸版细线** `#D6CCBA` — 1px 书籍装帧边框、表格分隔线、图表网格线与细腻卡边
- **墨韵炭黑** `#1B1917` — 主词条、标题与高清晰正文墨色（在暖纸与亚麻卡纸上达 WCAG AAA 对比度）
- **石板暖灰** `#5C574F` — 次级标签、IPA 音标、例句译文、坐标刻度与未激活图标（WCAG AA 对比度 >= 6.2:1）
- **朱砂印泥** `#C8402C` — 核心编辑强调色：品牌印章、连续学习徽章、SM-2 重来评分按钮与未复习遗忘衰减曲线
- **普鲁士钴蓝** `#1F4B7A` — 第二编辑强调色：激活导航条、SM-2 良好评分按钮、发音朗读按钮与 SM-2 强化保持曲线
- **森林鼠尾草** `#2D6A4F` — SM-2 简单评分按钮、已掌握状态徽章与高强度每日复习热力图峰值色
- **赭石墨色** `#B87314` — SM-2 困难评分按钮、学习队列徽章与重音音节高亮

## 字体排版
- **词汇主词条、编辑标题与书卷题头** — Newsreader（OFL），字重 400/500/600/700。请自托管字体文件。
- **界面导航、控件、释义与注释** — DM Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **SM-2 间隔、IPA 音标、快捷键与坐标刻度** — IBM Plex Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：8px 编辑排版节律；移动端使用 16px 外边距、舒展的 16px 纵向间距，并在底部固定标签栏上方预留 84px 安全留白；平板与桌面端采用固定 252px 典藏米霜左侧栏搭配 28px–36px 内边距的 max-w-[1220px] 流式学习工作区，分栏槽距 24px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的编辑级矢量图形与精致排版——无摄影照片、无卡通吉祥物、无假手机硬件外壳。标志性视觉锚点包括带角标编号的立体 3D 亚麻卡纸卡叠、朱砂与钴蓝双色内联 SVG 折卡藏书票徽标、内联 SVG 音高曲线与发音律动条、交互式 SVG 艾宾浩斯遗忘与保持曲线，以及 10 周典藏米霜至森林鼠尾草复习热力图。

## 形状与圆角
- 圆角规范：居中 3D 词汇闪卡 18px，主面板与抽屉 14px，SM-2 评分按钮与输入框 10px，热力图小方格 6px，词库标签与音节胶囊采用 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 使用 CSS perspective(1200px) 与 rotateY(180deg) 实现 520ms cubic-bezier(0.22, 1, 0.36, 1) 触觉 3D 翻卡动效，配合 backface-visibility: hidden 与细腻纸张投影层次变化。
- 评分后当前卡片以 240ms ease-out 顺滑离场，下方叠放的典藏米霜纸卡随之抬升进入主焦点。
- SM-2 评分按钮与音标开关具备微按压反馈（translateY(1px) scale(0.985)，110ms），可选配轻柔翻纸与木质轻敲 Web Audio 音效。
- 交互式 SVG 保持曲线支持在 Day 0–Day 60 区间顺滑拖动指针查看十字准线读数，调节简易度模拟滑块时虚实曲线实时重绘过渡。
- 全部内容首屏即刻可见（严禁 clip-path 隐藏）；在 prefers-reduced-motion: reduce 下，3D 翻卡自动平滑切换为 150ms 透明度交替。

## 品牌语气
沉静、书卷气、专注且典藏感——清晰的凸版印刷质感与纸张层次，零卡通吉祥物，零游戏化噪音。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/language-flashcard-srs-study-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
