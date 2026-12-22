---
name: "功夫茶冲泡计时器应用"
name_en: "Gongfu Tea Brewing Timer App"
colors:
  washi_linen_paper: "#F7F4EE"
  porcelain_glaze_white: "#FFFFFF"
  tea_leaf_charcoal: "#1F211E"
  celadon_jade_accent: "#3F6A58"
  yixing_clay_terracotta: "#B35D3B"
  linen_hairline: "#E5E0D6"
typography:
  cultivar_titles_app_nameplate_calm_ritual_headings: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  tasting_notes_vessel_guide_gentle_control_labels: { family: "Inter", weights: [400, 500, 600] }
  steep_countdown_00_25_ratio_6_5_g_120_ml_water_temp_95_c_infusion_3: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "舒缓从容的单列移动端布局（`max-w-[430px]`），配备适合拇指操作的宽大开始/暂停/下一泡控制键，以及极简的底部三标签栏（`冲泡`、`茶录`、`手记`）。"
radius: "柔和自然的 14px–18px 白瓷卡片与圆形陶瓷表盘环。"
---

# 功夫茶冲泡计时器应用 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **和纸亚麻** `#F7F4EE` — 温润日光茶席 PWA 主画布
- **白瓷釉面** `#FFFFFF` — 茶品卡片、茶水比面板与品茗笔记卡片
- **茶叶炭墨** `#1F211E` — 静雅的衬线体茶品标题与核心数字
- **青瓷玉绿** `#3F6A58` — 圆形出汤进度弧、「开始冲泡」主按钮与当前激活标签
- **宜兴紫砂陶** `#B35D3B` — 水温胶囊、洗茶/温润泡提示与温润茶汤点缀
- **麻纸细线** `#E5E0D6` — 细腻的 1px 陶瓷器面分隔线

## 字体排版
- **茶品名称、应用铭牌与静谧仪式感标题** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **品茗笔记、茶器指南与柔和控件标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **出汤倒计时（`00:25`）、投茶比（`6.5 g / 120 ml`）、水温（`95 °C`）与泡数 `#3`** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：舒缓从容的单列移动端布局（`max-w-[430px]`），配备适合拇指操作的宽大开始/暂停/下一泡控制键，以及极简的底部三标签栏（`冲泡`、`茶录`、`手记`）。
- 圆角：柔和自然的 14px–18px 白瓷卡片与圆形陶瓷表盘环。

## 动效语言
- 随着倒计时流逝，60fps 丝滑流动的 SVG 圆形茶汤进度弧缓缓充盈
- 出汤完成时泛起轻柔的呼吸光环涟漪，并奏响泛音丰盈的 Web Audio 铜颂钵清音

## 视觉与图像风格
100% 纯粹陶瓷编辑风排版、圆形 SVG 出汤表盘与茶汤色板（零外部图片）。

## 品牌语气
京都/台北陶艺茶室般的静谧气韵——温润手工和纸底色、素雅青瓷釉色、素烧陶土点缀、充裕留白与平和的编辑风排版。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/gongfu-tea-brewing-timer-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
