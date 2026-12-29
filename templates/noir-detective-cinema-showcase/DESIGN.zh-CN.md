---
name: "黑色电影侦探影展与剧本档案馆"
name_en: "Noir Detective Cinema Showcase"
rounded: "none"
colors:
  velvet_theater_black: "#060607"
  nitrate_shadow_slate: "#111215"
  sprocket_rule_gray: "#27272A"
  stark_silver_white: "#F4F4F5"
  halide_ash: "#A1A1AA"
  solitary_crimson: "#DC2626"
  carbon_dossier_paper: "#E4DFD3"
typography:
  condensed_cinema_poster_display: { family: "Oswald", weights: [500, 600, 700] }
  detective_dossier_screenplay_typewriter: { family: "Courier Prime", weights: [400, 700] }
  archival_editorial_notes: { family: "Libre Franklin", weights: [400, 500, 600] }
spacing: "在 max-w-[1320px] 内构筑如画幅裁切般利落的影院网格，以 1px #27272A 档案细线与 35mm 胶片齿孔带分隔，卷宗内边距 24px–32px，桌面端区块节奏 72px–96px（390px 移动端 48px）。"
radius: "冷峻银盐胶片直角：案卷与放映舱采用 0px–2px 锐利画幅切边，搭配 2px 矩形影票式按钮与极简放映提示圆点。"
---

# 黑色电影侦探影展与剧本档案馆 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **丝绒影院黑** `#060607` — 深邃暗房银盐主底色，构筑极致戏剧化明暗纵深
- **硝酸片暗岩灰** `#111215` — 略微抬升的侦探卷宗夹、剧本纸板与 35mm 放映控制台面板
- **齿孔细线灰** `#27272A` — 锐利 1px 档案边框、胶片齿孔分隔带与凹陷滑轨
- **锐利银盐白** `#F4F4F5` — 高对比度电影海报展示标题、聚光灯亮部与激活标签（在 #060607 上达 WCAG AAA）
- **卤化银灰** `#A1A1AA` — 清晰易读的次级档案注记、镜头调度说明与拷贝元数据（在 #060607 上达 WCAG AA）
- **孤红警示色** `#DC2626` — 全站唯一高饱和点缀色，专用于机密卷宗红章、放映提示红点与选中物证大头针
- **暖钨丝档案纸** `#E4DFD3` — 克制的暖钨丝高光色，仅用于聚光灯亮部点缀与核心打字机提示条

## 字体排版
- **窄体电影海报展示体** — Oswald（OFL），字重 500/600/700。请自托管字体文件。
- **侦探卷宗与剧本打字机等宽体** — Courier Prime（OFL），字重 400/700。请自托管字体文件。
- **档案馆编辑说明正文体** — Libre Franklin（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：在 max-w-[1320px] 内构筑如画幅裁切般利落的影院网格，以 1px #27272A 档案细线与 35mm 胶片齿孔带分隔，卷宗内边距 24px–32px，桌面端区块节奏 72px–96px（390px 移动端 48px）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码雕琢的银盐单色电影视觉：HTML5 Canvas 斜向百叶窗聚光灯与微雨/银盐颗粒引擎、高反差单色内联 SVG 侦探办公室窗格剪影与夜港几何、利落 SVG 物证平面示意图以及 35mm 胶片齿孔边框——零外部图片或付费位图生成。

## 形状与圆角
- 圆角规范：冷峻银盐胶片直角：案卷与放映舱采用 0px–2px 锐利画幅切边，搭配 2px 矩形影票式按钮与极简放映提示圆点。（规范档位：`none`）

## 动效语言
- 实时斜向百叶窗光束旋转：拖动聚光灯角度滑杆（-40° 至 +40°）即可让 HTML5 Canvas 与 CSS 光轴平滑扫过单色侦探办公室窗影与首屏主标题。
- 实时银盐胶片颗粒强度切换，可在纯净拷贝（0%）、银盐 400（细腻颗粒）与高感 1600（胶片粗颗粒）间无缝切换，且绝不干扰正文阅读清晰度。
- 猩红物证标点点选与机密涂黑行揭示过渡（200ms 干脆显影），并可配合低沉的 Web Audio 爵士倍大提琴单音拨弦反馈。
- 所有区块在首屏绘制即完整可见（严禁依赖 opacity: 0 或 clip-path 隐藏陷阱），在 prefers-reduced-motion 下定格颗粒闪烁与雨丝微尘飘动，保留锐利静态百叶窗光影。

## 品牌语气
凌厉、沉郁、凝练且具文学电影感——如雨夜码头、复写纸卷宗与 35mm 硝酸片拷贝，严禁出现任何公历年份或真实经典电影名称。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/noir-detective-cinema-showcase · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
