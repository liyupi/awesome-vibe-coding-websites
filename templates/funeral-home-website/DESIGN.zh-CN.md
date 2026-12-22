---
name: "殡仪馆网站"
name_en: "Funeral Home Website"
colors:
  soft_sage: "#7C9A87"
  sage_tint: "#E8EFE9"
  deep_slate: "#2E3A40"
  slate_deep: "#232D33"
  warm_ivory: "#FAF7F0"
  white: "#FFFFFF"
  steel: "#5E6B6E"
  hairline: "#E6E0D6"
typography:
  display_headlines_names_prices: { family: "Cormorant Garamond", weights: [500, 600] }
  body_paragraphs_checklist_guestbook: { family: "Karla", weights: [400, 500, 700] }
spacing: "全库最为宽裕舒朗的呼吸感：区块间距桌面端 112px / 移动端 72px；区块标题采用 12px 宽字距鼠尾草绿眉标，下接 Cormorant Garamond 600 clamp(30px, 3.6vw, 48px) 标题；正文最大宽度 640px，行高 1.7；卡片内边距 30px、间距 26px。"
radius: "柔和克制不尖锐：卡片与标签 4px、按钮 2px——沉静收边，绝不轻佻。"
---

# 殡仪馆网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **柔鼠尾草绿** `#7C9A87` — 宁静强调色：图标、链接、清单进度条与首字母徽章
- **浅鼠尾草** `#E8EFE9` — 静谧面板与标签底色
- **深石板灰** `#2E3A40` — 主文字、标题与静谧深色横带
- **幽石板** `#232D33` — 页脚底色
- **暖象牙白** `#FAF7F0` — 页面主底色
- **纯白** `#FFFFFF` — 卡片底色
- **灰钢色** `#5E6B6E` — 辅助文字色
- **细线** `#E6E0D6` — 细分割线与卡片边框

## 字体排版
- **展示标题：大标题、姓名与价格** — Cormorant Garamond（OFL），字重 500/600。请自托管字体文件。
- **正文：段落、规划清单与留言簿** — Karla（OFL），字重 400/500/700。请自托管字体文件。

## 间距与圆角
- 间距：全库最为宽裕舒朗的呼吸感：区块间距桌面端 112px / 移动端 72px；区块标题采用 12px 宽字距鼠尾草绿眉标，下接 Cormorant Garamond 600 clamp(30px, 3.6vw, 48px) 标题；正文最大宽度 640px，行高 1.7；卡片内边距 30px、间距 26px。
- 圆角：柔和克制不尖锐：卡片与标签 4px、按钮 2px——沉静收边，绝不轻佻。

## 动效语言
- 通过 useInView 实现缓慢淡入上浮显现（10px、700ms、错峰 90ms），仅触发一次——几乎无感而平和。
- 清单进度条 400ms 平缓填充；仅点亮状态的烛火图标以 2s 周期轻柔闪烁不透明度；其余元素皆静。
- prefers-reduced-motion 下所有动效即刻停用；无视差、无滚动劫持、无自动播放媒体、无滑入或弹跳。

## 视觉与图像风格
同一组柔光摄影：摆着鲜花与空木长椅的静谧礼堂室内、透过窗棂洒在木椅上的光影、带长椅的纪念花园小径、白花柔光特写、暖光中的家属接待室，以及柔和烛光纪念桌——绝不出现棺木特写、无人像、无清晰可读标识牌。

## 品牌语气
安静、温暖、不疾不徐的第二人称。多用短句。以「您的家人」「等您准备好」替代堆砌的委婉语；无紧迫感、无推销加价，每个区块内「挚爱亲人」类表述不超过一次。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/funeral-home-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
