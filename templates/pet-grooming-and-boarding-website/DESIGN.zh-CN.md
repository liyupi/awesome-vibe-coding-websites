---
name: "宠物美容寄养网站"
name_en: "Pet Grooming and Boarding Website"
colors:
  bubblegum: "#FF7EB6"
  bubblegum_tint: "#FFEDF5"
  sky: "#5EC2FF"
  sky_tint: "#EAF6FF"
  sunshine: "#FFD84D"
  sunshine_tint: "#FFF7D9"
  white: "#FFFFFF"
  cloud: "#F7F9FB"
  ink: "#2B2733"
  steel: "#6A6575"
  hairline: "#EAE6EF"
typography:
  display_headlines_prices_totals: { family: "Baloo 2", weights: [600, 700] }
  body_paragraphs_controls_schedule: { family: "Nunito", weights: [400, 600, 700, 800] }
spacing: "区块间距桌面端 88px / 移动端 60px；区块头部采用 13px 宽字距泡泡糖粉（寄养区块用天空蓝）眉标，下方搭配 clamp(28px, 3.2vw, 44px) 的 Baloo 2 700 标题；卡片内边距 26px，卡片间距 22px。"
radius: "既极致友好又不失成熟审美：卡片 18px，标签与输入框 12px，胶囊形 CTA 按钮；照片 18px 圆角。"
---

# 宠物美容寄养网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **泡泡糖粉** `#FF7EB6` — 主强调色：CTA 按钮、美容区块、图形标志
- **浅泡泡糖粉** `#FFEDF5` — 标签芯片与高亮面板
- **天空蓝** `#5EC2FF` — 寄养区块、信息强调与链接
- **浅天空蓝** `#EAF6FF` — 信息面板与作息时间带
- **阳光黄** `#FFD84D` — 高亮重点、标签、作息太阳图标、总价徽章
- **浅阳光黄** `#FFF7D9` — 提示说明面板
- **纯白** `#FFFFFF` — 页面主背景与卡片
- **云白** `#F7F9FB` — 交替浅色区块背景
- **墨紫黑** `#2B2733` — 标题与正文
- **钢灰** `#6A6575` — 次要文字
- **细线淡灰** `#EAE6EF` — 分隔细线与卡片边框

## 字体排版
- **展示字体：主标题、价格、总计数字** — Baloo 2（OFL），字重 600/700。请自托管字体文件。
- **正文字体：段落、表单控件、作息日程** — Nunito（OFL），字重 400/600/700/800。请自托管字体文件。

## 间距与圆角
- 间距：区块间距桌面端 88px / 移动端 60px；区块头部采用 13px 宽字距泡泡糖粉（寄养区块用天空蓝）眉标，下方搭配 clamp(28px, 3.2vw, 44px) 的 Baloo 2 700 标题；卡片内边距 26px，卡片间距 22px。
- 圆角：既极致友好又不失成熟审美：卡片 18px，标签与输入框 12px，胶囊形 CTA 按钮；照片 18px 圆角。

## 动效语言
- 借助 useInView（仅触发一次）实现淡入上浮显现（14px、500ms、60ms 错峰）。
- 美容价目选择器与寄养计算器的输出数值 200ms 平滑过渡；作息时间带的太阳图标进入视野时转动 8°。
- 宠物档案与预约关联标签挂载时 1.05× 弹跳；提交成功对勾 1.15× 弹出。
- 开启 prefers-reduced-motion 时所有动效立即关闭；禁用视差、滚动劫持和自动播放媒体。

## 视觉与图像风格
同一组实拍风格的明亮沙龙摄影：刚洗护吹蓬、解剖结构准确、健康松弛的狗狗与猫咪待在白色美容台和阳光套房里，另有整洁冒泡的洗浴台与沙龙橱窗外观——无人物人脸、无品牌标记、无惊恐焦虑的动物，每只宠物都显得平静且被细心照料。

## 品牌语气
温暖亲切的美容师口吻——发自内心喜爱小动物、交代事项利落清晰、谈到猫咪的傲娇脾气带着会心幽默。绝不甜腻做作，也绝不冷冰冰像医院。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/pet-grooming-and-boarding-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
