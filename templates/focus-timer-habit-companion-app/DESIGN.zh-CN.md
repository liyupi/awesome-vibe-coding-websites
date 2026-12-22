---
name: "专注计时器与习惯伴侣应用"
name_en: "Focus Timer & Habit Companion App"
colors:
  warm_stone: "#F5F3EF"
  paper_white: "#FFFFFF"
  deep_charcoal: "#1C1917"
  terracotta: "#D95D39"
  calm_sage: "#4D7C6F"
  muted_pebble: "#78716C"
typography:
  warm_editorial_headings: { family: "Fraunces", weights: [600, 700] }
  habits_journal_reflections_and_ui_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  countdown_clock_durations_and_focus_totals: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "移动端（<768px）采用舒适的 16px 水平内边距，并在固定 64px 底部标签栏上方保留 84px 底部留白。桌面端（>=1024px）呈现通高 236px 左侧导航栏 + 均衡的双栏专注与习惯 / 数据统计工作区。"
radius: "计时器主卡片 20px、习惯与调音台卡片 14px、模式胶囊与任务标签 999px。"
---

# 专注计时器与习惯伴侣应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **温润石面** `#F5F3EF` — 宁静的日间应用主画布
- **素纸纯白** `#FFFFFF` — 悬浮计时器、环境音调音台与习惯卡片
- **深炭墨黑** `#1C1917` — 主倒计时大数字、标题与深色模式背景
- **赤陶暖橙** `#D95D39` — 活跃专注圆弧进度、开始计时主按钮与连续打卡高亮
- **静谧鼠尾草绿** `#4D7C6F` — 休息计时模式、已完成习惯勾选与周统计柱状图
- **柔和鹅卵石灰** `#78716C` — 次要标签、时长说明与日记相对时间戳

## 字体排版
- **温暖出版物风标题** — Fraunces（OFL），字重 600/700。请自托管字体文件。
- **习惯项、日记复盘与界面控件** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **倒计时时钟、时长与专注总计** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：移动端（<768px）采用舒适的 16px 水平内边距，并在固定 64px 底部标签栏上方保留 84px 底部留白。桌面端（>=1024px）呈现通高 236px 左侧导航栏 + 均衡的双栏专注与习惯 / 数据统计工作区。
- 圆角：计时器主卡片 20px、习惯与调音台卡片 14px、模式胶囊与任务标签 999px。

## 动效语言
- 平滑的 SVG 圆形倒计时弧线随每秒走时逆时针扫动。
- 勾选每日微习惯时呈现富有触感的鼠尾草绿完成过渡动效。
- 尊重 prefers-reduced-motion 设置；所有内容首屏立即可见。

## 视觉与图像风格
100% 纯代码绘制的静谧视觉元素：动态 SVG 圆形倒计时环、环境声通道电平指示条、每周专注分钟数 SVG 柱状图、28 天鼠尾草绿坚持度热力图，以及 Lucide 图标。

## 品牌语气
沉静、踏实、有机的温暖极简主义，彻底远离焦虑内卷的喧嚣感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/focus-timer-habit-companion-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
