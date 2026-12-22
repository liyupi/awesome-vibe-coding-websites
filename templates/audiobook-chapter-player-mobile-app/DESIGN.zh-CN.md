---
name: "有声书章节播放器移动应用"
name_en: "Audiobook Chapter Player Mobile App"
colors:
  deep_espresso_walnut: "#151210"
  warm_vellum_slate: "#211C18"
  burnished_amber_bookmark: "#DF9A4C"
  soft_ivory_ink: "#F4EFE6"
  muted_parchment_gray: "#A99F93"
  sage_completion: "#6CA689"
typography:
  book_titles_chapter_headings_warm_literary_display_accents: { family: "Fraunces", weights: [400, 500, 600] }
  player_controls_library_tabs_notes_browse_cards: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  chapter_timestamps_14_22_38_10_speed_1_25x_sleep_timer_countdown: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "视口原生应用外壳：移动端（<768px）将当前播放器/书架整洁堆叠于持久化迷你播放器 + 64px 底部标签栏之上；桌面端（>=768px）采用 228px 左侧导航栏 + 流式分栏「正在播放」与「章节/笔记」工作区。"
radius: "精致 14px 书籍封面画框、12px 播放器卡片、全圆角胶囊倍速/定时芯片。"
---

# 有声书章节播放器移动应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深浓缩胡桃棕** `#151210` — 温暖晚间深色听书主画布
- **暖羊皮纸岩灰** `#211C18` — 章节抽屉、书架卡片与持久化迷你播放器浮层
- **抛光琥珀书签** `#DF9A4C` — 主播放按钮、激活进度填充条、倍速胶囊与书签标记
- **柔象牙墨白** `#F4EFE6` — 高对比书名、章节标签与清晰易读的摘录正文
- **静谧羊皮纸灰** `#A99F93` — 演播者署名、时间戳与次级元数据
- **鼠尾草完成绿** `#6CA689` — 已听完书架徽章、睡眠定时激活指示与连续收听天数

## 字体排版
- **书名、章节标题与温润文学展示点缀** — Fraunces（OFL），字重 400/500/600。请自托管字体文件。
- **播放器控件、书架标签、笔记与发现卡片** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **章节时间戳（14:22 / 38:10）、倍速（1.25x）与睡眠定时倒计时** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：视口原生应用外壳：移动端（<768px）将当前播放器/书架整洁堆叠于持久化迷你播放器 + 64px 底部标签栏之上；桌面端（>=768px）采用 228px 左侧导航栏 + 流式分栏「正在播放」与「章节/笔记」工作区。
- 圆角：精致 14px 书籍封面画框、12px 播放器卡片、全圆角胶囊倍速/定时芯片。

## 动效语言
- Web Audio 播放时同步呈现柔和均衡器/波形柱动画、顺滑进度条拖移与利落弹层切换；严格遵循 prefers-reduced-motion。

## 视觉与图像风格
六幅来自同一暖调工作室拍摄的极简精品出版封面摄影——哑光布面封面上的亚麻、陶器、植物、建筑、海事与天文极简静物，封面本身完全无字，便于书名与作者名叠加或清爽排布于下方。

## 品牌语气
温暖烛光书房、雅致文学静谧、触感细腻的高保真音频工艺。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/audiobook-chapter-player-mobile-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
