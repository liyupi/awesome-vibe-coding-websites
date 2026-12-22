---
name: "家庭诊所网站"
name_en: "Family Medical Clinic Website"
colors:
  clinical_teal: "#0E7C7B"
  teal_deep: "#0A5D5C"
  soft_coral: "#FF7F66"
  coral_tint: "#FFEAE5"
  teal_tint: "#E4F2F1"
  soft_cream: "#FAF6EF"
  white: "#FFFFFF"
  warm_ink: "#2A3438"
  steel: "#5E6E71"
  hairline: "#E9E3D8"
typography:
  display_headlines_section_titles_wait_numbers: { family: "Quicksand", weights: [600, 700] }
  body_paragraphs_controls_provider_bios: { family: "Nunito", weights: [400, 600, 700, 800] }
spacing: "区块间距桌面端 92px / 移动端 64px；区块头部采用 13px 宽字距临床青眉标，下方搭配 clamp(28px, 3.2vw, 44px) 的 Quicksand 700 标题；卡片内边距 28px，卡片间距 24px。"
radius: "亲和力源于圆角设计：卡片 16px，标签与输入框 12px，全圆角胶囊按钮；照片同样 16px 圆角呼应。"
---

# 家庭诊所网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **临床青** `#0E7C7B` — 主色：页头重点、区块点缀、链接、激活标签
- **深青绿** `#0A5D5C` — 页脚背景与深色面板
- **柔珊瑚橘** `#FF7F66` — 暖色点缀：CTA 按钮、高亮、候诊卡片强调
- **浅珊瑚粉** `#FFEAE5` — 暖色标签与提示面板
- **浅青底** `#E4F2F1` — 信息面板与区块底色
- **柔奶油白** `#FAF6EF` — 全页背景底色
- **纯白** `#FFFFFF` — 卡片与面板
- **暖墨黑** `#2A3438` — 浅底上的标题与正文
- **钢灰** `#5E6E71` — 次要文字
- **细线米灰** `#E9E3D8` — 分隔细线与卡片边框

## 字体排版
- **展示字体：主标题、区块标题、候诊数字** — Quicksand（OFL），字重 600/700。请自托管字体文件。
- **正文字体：段落、表单控件、医师简介** — Nunito（OFL），字重 400/600/700/800。请自托管字体文件。

## 间距与圆角
- 间距：区块间距桌面端 92px / 移动端 64px；区块头部采用 13px 宽字距临床青眉标，下方搭配 clamp(28px, 3.2vw, 44px) 的 Quicksand 700 标题；卡片内边距 28px，卡片间距 24px。
- 圆角：亲和力源于圆角设计：卡片 16px，标签与输入框 12px，全圆角胶囊按钮；照片同样 16px 圆角呼应。

## 动效语言
- 借助 useInView（仅触发一次）实现轻柔淡入上浮显现（14px、550ms、70ms 错峰）。
- 候诊分钟数在进入视野时用 700ms 递增计数；清单计数器勾选时有 150ms 轻弹动效。
- 筛选与搜索切换时，医师卡片与医保条目以 180ms 交叉淡入。
- 开启 prefers-reduced-motion 时所有动效立即关闭；禁用视差、滚动劫持和自动播放媒体。

## 视觉与图像风格
同一组实拍风格的温暖诊所室内摄影：奶油白与木质调并缀以绿植的明亮候诊厅、带临床青点缀与自然采光的诊室——画面中无患者、无近景人脸、无摆拍听诊器套路。医师肖像为棚拍虚构人物，身着白大褂置于素净暖色背景前，年龄与族裔多样。

## 品牌语气
温暖舒缓的前台口吻——平实、友善、不疾不徐、零晦涩术语。谈论健康绝不带推销腔，页面的笃定来自从容而非喧嚣。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/family-medical-clinic-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
