---
name: "电影宣传网站"
name_en: "Movie Promo Website"
colors:
  near_black_theater: "#080B0E"
  night_teal: "#0E2A33"
  sodium_orange: "#FF8C3A"
  anamorphic_silver: "#CFD6DC"
typography:
  film_title_title_cards: { family: "Cinzel", weights: [500, 600, 700] }
  synopsis_cast_showtimes: { family: "Inter", weights: [400, 500, 600] }
  timecodes_cue_lengths_specs: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全出血宽银幕预告式首屏之后，承接严谨的宽画幅信箱式分段布局，以深邃夜青细框与充裕留白营造电影呼吸感。"
radius: "14px 影院剧照画框圆角，配细腻冷银色细线描边。"
---

# 电影宣传网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **影院近黑** `#080B0E` — 宽银幕主背景底色
- **深邃夜青** `#0E2A33` — 氛围阴影、内容卡片与午夜冷钢色调
- **钠灯暖橙** `#FF8C3A` — 变形宽银幕眩光、购票/查场次行动按钮与当前曲目强调色
- **银幕冷银** `#CFD6DC` — 利落的银幕主文字排版与精细画框细线

## 字体排版
- **电影片名与字幕卡** — Cinzel（OFL），字重 500/600/700。请自托管字体文件。
- **剧情简介、演职员表与场次列表** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **时间码、曲目时长与技术规格** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：全出血宽银幕预告式首屏之后，承接严谨的宽画幅信箱式分段布局，以深邃夜青细框与充裕留白营造电影呼吸感。
- 圆角：14px 影院剧照画框圆角，配细腻冷银色细线描边。

## 动效语言
- 首屏预告序列在 4 张剧照间平缓循环，施以柔和的 Ken Burns 视差缓移与温暖钠灯眩光扫过效果（遵循 prefers-reduced-motion）。
- 与当前 Web Audio 原声曲目实时同步的动态音频均衡器频谱柱。
- 每张剧照均支持平滑开启全屏灯箱大图品鉴。

## 视觉与图像风格
来自同一场午夜拍摄的 4 张 16:9 宽银幕剧照，统一采用深邃夜青（#0E2A33）与温暖钠灯橙（#FF8C3A）影调：雨湿月台剪影、空荡卧铺走廊、午夜蒸汽山谷高架桥，以及幽暗观景车厢——零面部特写、零文字。

## 品牌语气
氛围感新黑色电影美学——严谨的宽银幕构图、利落的银幕演职员表排版、零视觉冗余。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/movie-promo-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
