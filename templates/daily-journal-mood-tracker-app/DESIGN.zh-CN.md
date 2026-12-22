---
name: "每日心情记录日记应用"
name_en: "Daily Journal Mood Tracker App"
colors:
  linen_paper: "#F7F4EE"
  card_cream: "#FFFFFF"
  espresso_ink: "#1E1B18"
  taupe_muted: "#6B645B"
  mood_sage: "#4A7C59"
  mood_ochre: "#C88A3B"
  mood_slate: "#64748B"
typography:
  greeting_prompts_reflection_entry_titles: { family: "Fraunces", weights: [400, 500, 600] }
  journal_prose_mood_chips_navigation: { family: "Plus Jakarta Sans", weights: [400, 500, 600] }
  streak_counts_word_counters_relative_day_stamps: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "真正的无边框移动优先 PWA，在 390x844 屏幕铺满全宽，在 1440x900 桌面端以 max-w-[440px] 沉静居中（绝不画假 iPhone 边框或刘海），搭配 64px 底部标签栏与 >= 44px 触控热区。"
radius: "16px 柔和纸面卡片，全圆角胶囊式心情与习惯标签。"
---

# 每日心情记录日记应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **亚麻纸底** `#F7F4EE` — 温暖的档案文具风移动端画布
- **奶油卡片白** `#FFFFFF` — 浮起的反思卡片、编辑器与底部导航栏
- **浓缩咖啡墨** `#1E1B18` — 主日记标题与正文排版
- **灰褐柔字** `#6B645B` — 时间戳、字数统计与次级提示
- **植物鼠尾草绿** `#4A7C59` — 「明朗」与「笃定」正向植物心情标记
- **暮色赭黄** `#C88A3B` — 「沉思」与温暖日落高亮色
- **雾岩灰蓝** `#64748B` — 「紧绷」与「疲惫」柔和冷色调标记

## 字体排版
- **问候语、写作提示与反思条目主标题** — Fraunces（OFL），字重 400/500/600。请自托管字体文件。
- **日记正文、心情胶囊与导航栏** — Plus Jakarta Sans（OFL），字重 400/500/600。请自托管字体文件。
- **连续打卡天数、字数统计与相对日期标签** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：真正的无边框移动优先 PWA，在 390x844 屏幕铺满全宽，在 1440x900 桌面端以 max-w-[440px] 沉静居中（绝不画假 iPhone 边框或刘海），搭配 64px 底部标签栏与 >= 44px 触控热区。
- 圆角：16px 柔和纸面卡片，全圆角胶囊式心情与习惯标签。

## 动效语言
- 轻点植物心情标记时的柔和弹簧高亮动效
- 点击 12 周 SVG 心情热力图中任意日期方格时的平滑选中预览过渡

## 视觉与图像风格
纯粹精致的植物编辑风 UI：5 枚自定义锐利 SVG 植物心情图标、交互式 12 周 SVG 心情马赛克网格（84 格预置 + 实时数据）及简洁的横向习惯关联柱状图。零外部照片。

## 品牌语气
温润的档案级文具纸质感——从容、有人情味、沉静的植物色调，彻底摒弃冰冷的临床仪表盘气息。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/daily-journal-mood-tracker-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
