---
name: "闪卡语言学习应用"
name_en: "Flashcard Language Learning App"
colors:
  cheerful_paper: "#FAF9F5"
  card_white: "#FFFFFF"
  study_ink: "#18181B"
  cobalt_blue: "#2563EB"
  mastery_mint: "#10B981"
  warm_gold: "#F59E0B"
typography:
  editorial_vocabulary_display_headings: { family: "Fraunces", weights: [600, 700] }
  ui_controls_definitions_and_examples: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  srs_intervals_phonetic_guides_and_streak_counters: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "移动端（<768px）居中呈现触感闪卡，并在固定 64px 底部标签栏上方保留 84px 留白。桌面端（>=768px）采用 240px 左侧边栏 + 宽阔居中学习工作区，配备卡组切换器与实时学习遥测。"
radius: "3D 闪卡舞台采用 20px，卡组与测验卡片采用 14px，SRS 评级徽章与筛选胶囊采用 999px。"
---

# 闪卡语言学习应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **明朗暖纸** `#FAF9F5` — 温润有触感的纸面画布
- **卡片纯白** `#FFFFFF` — 3D 闪卡正反面、卡组卡片与测验面板
- **研墨深黑** `#18181B` — 主词汇文字与各级标题
- **钴蓝强调** `#2563EB` — 当前激活标签、翻转/良好 CTA、发音按钮与目标进度弧
- **掌握薄荷** `#10B981` — 简单评级、测验答对反馈与连续打卡热力图高亮
- **暖阳金黄** `#F59E0B` — 困难评级、连续学习火焰徽章与音标高亮

## 字体排版
- **编排感词汇与展示标题** — Fraunces（OFL），字重 600/700。请自托管字体文件。
- **界面控件、释义与例句** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **SRS 复习间隔、音标注音与连胜计数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：移动端（<768px）居中呈现触感闪卡，并在固定 64px 底部标签栏上方保留 84px 留白。桌面端（>=768px）采用 240px 左侧边栏 + 宽阔居中学习工作区，配备卡组切换器与实时学习遥测。
- 圆角：3D 闪卡舞台采用 20px，卡组与测验卡片采用 14px，SRS 评级徽章与筛选胶囊采用 999px。

## 动效语言
- 点击卡片或按空格键触发具触感的 3D rotateY(180deg) 翻转动画。
- 测验作答与 SRS 间隔更新时呈现流畅的绿/金/钴蓝视觉反馈。
- 遵循 prefers-reduced-motion；所有内容立即可见。

## 视觉与图像风格
100% 锐利代码绘制学习视觉组件：SVG 每日复习目标进度环、28 天学习连续性热力图、单卡组掌握度进度条与 Lucide 图标。

## 品牌语气
温暖、鼓舞人心、如实体纸卡般清晰利落、毫无冗余干扰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/flashcard-language-learning-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
