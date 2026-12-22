---
name: "阅读清单书籍追踪移动应用"
name_en: "Reading List Book Tracker Mobile App"
colors:
  warm_linen: "#F6F1E7"
  cream_paper: "#FFFDF8"
  deep_forest_cloth: "#1B4332"
  spine_vermilion: "#C84B31"
  mustard_bookmark: "#D4A017"
  charcoal_ink: "#1E2421"
  stone_muted: "#5C645E"
  bookbinder_rule: "#E3DAC9"
typography:
  book_titles_saved_quotes_welcome_display: { family: "Newsreader", weights: [400, 500, 600, 700] }
  ui_controls_shelves_session_logs: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  page_counts_percentages_streak_counters: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "三断点响应式 PWA 外壳：<768px 为满幅移动应用，配吸顶顶栏、易于触控的 64px 底部标签栏（点击热区 >=44px）与上滑抽屉；>=768px 为 240px 左侧导航栏 + 宽敞的主阅读书桌与实时书籍检视器。"
radius: "10px 利落精装卡片、4px 带细腻书脊压痕阴影的书封圆角，以及 999px 筛选胶囊。"
---

# 阅读清单书籍追踪移动应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖亚麻米白** `#F6F1E7` — 主满幅阅读画布背景
- **奶油纸白** `#FFFDF8` — 浮起书籍卡片、书摘卡片与弹窗抽屉
- **深林布面绿** `#1B4332` — 主品牌强调色、导航栏激活胶囊、主按钮与目标圆环填充
- **书脊朱砂红** `#C84B31` — 次级触感书签强调色、连续阅读火焰徽章与当前页码滑块手柄
- **芥末书签黄** `#D4A017` — 星级评分、书摘高亮竖线与里程碑点缀
- **炭墨黑** `#1E2421` — 主衬线书名与清晰正文排印
- **静石灰** `#5C645E` — 作者姓名、页码计数与阅读节奏标签
- **装帧细线** `#E3DAC9` — 发丝级边框与书架分割线

## 字体排版
- **书名、收藏书摘与欢迎标题** — Newsreader（OFL），字重 400/500/600/700。请自托管字体文件。
- **界面控件、书架与阅读记录** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **页码计数、百分比与连续天数计数器** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：三断点响应式 PWA 外壳：<768px 为满幅移动应用，配吸顶顶栏、易于触控的 64px 底部标签栏（点击热区 >=44px）与上滑抽屉；>=768px 为 240px 左侧导航栏 + 宽敞的主阅读书桌与实时书籍检视器。
- 圆角：10px 利落精装卡片、4px 带细腻书脊压痕阴影的书封圆角，以及 999px 筛选胶囊。

## 动效语言
- 记录新页数时平滑播放 SVG 环形进度条动画（在 prefers-reduced-motion 下瞬时更新）
- 悬停时 SVG 布面精装封面轻盈浮起，记录页码或添加新书时顺滑弹出上滑抽屉

## 视觉与图像风格
为每本虚构书籍量身设计的丰富 SVG 编辑精装封面（各具特色的布面色彩、烫金风格几何纹样、书脊折痕与衬线书名排印）——零外部封面 URL 或失效图库图片。

## 品牌语气
文学气韵、温暖宁静、富有触感——零喧嚣社交指标，零算法杂讯。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/reading-list-book-tracker-mobile-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
