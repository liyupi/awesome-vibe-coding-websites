---
name: "茶馆网站"
name_en: "Tea Shop Website"
colors:
  paper: "#F4EDDE"
  kraft: "#EAE0C9"
  ink: "#2F2A22"
  olive: "#6F7A4F"
  clay: "#B26840"
  clay_deep: "#96532F"
  stone: "#8B8171"
  rule: "#D9CCB0"
typography:
  display_wordmark_h1_h2_tea_names_set_names_lora_serif_sentence_case_line_height_1_25_flavor_notes_use_the_italic: { family: "Lora", weights: [400, 600] }
  text_body_buttons_500_0_04em_tracking_captions_faq_answers: { family: "Alegreya Sans", weights: [400, 500, 700] }
  figures_the_steep_timer_digits_brewing_numbers_prices: { family: "Spline Sans Mono", weights: [400, 500] }
spacing: "舒缓宽裕：桌面端区块垂直节奏 128px（移动端 80px），容器宽 1120px，内边距 32px，正文行高 1.7。网格间距 24px；商品页采用 6/6 分栏，栏间距 56px。"
radius: "柔和而不圆胖：卡片与面板 10px，芯片与按钮 999px，图片 8px。"
---

# 茶馆网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **宣纸白** `#F4EDDE` — 全站页面底色——带着一缕纸纹呼吸感的暖纸色。
- **牛皮纸** `#EAE0C9` — 交替区块色带、茶品卡片、冲泡指南面板。
- **墨褐** `#2F2A22` — 主文字：标题、正文、价格、浅底按钮。
- **橄榄绿** `#6F7A4F` — 低饱和绿：眉标、茶类芯片、链接、静止态计时环。
- **陶土色** `#B26840` — 点缀色：主行动按钮、运行中计时环、激活筛选态、风味芯片边框、焦点环。
- **深陶土** `#96532F` — 陶土色的悬停与按压态。
- **砾石灰** `#8B8171` — 辅助文字：图注、冲泡标签、轻声脚注。
- **细线棕** `#D9CCB0` — 1px 细线：卡片边框、礼盒分隔行、页脚底线。

## 字体排版
- **展示字体 — 字标、H1、H2、茶名、礼盒名。Lora 衬线体，句首大写，行高 1.25；风味笔记使用斜体** — Lora（OFL），字重 400/600。请自托管字体文件。
- **正文字体 — 正文、按钮（500 字重、0.04em 字距）、图注、问答说明** — Alegreya Sans（OFL），字重 400/500/700。请自托管字体文件。
- **数字字体 — 冲泡计时器数字、冲泡参数、价格** — Spline Sans Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：舒缓宽裕：桌面端区块垂直节奏 128px（移动端 80px），容器宽 1120px，内边距 32px，正文行高 1.7。网格间距 24px；商品页采用 6/6 分栏，栏间距 56px。
- 圆角：柔和而不圆胖：卡片与面板 10px，芯片与按钮 999px，图片 8px。

## 动效语言
- 如茶烟般缓升：入场淡入并上浮 14px，时长 550ms，交错 80ms；绝不弹跳。
- 筛选时通过 Motion layout 动画在 380ms 内平滑重排茶品网格。
- 首屏照片底缘有一缕纤细茶烟——单条 SVG 路径以 4s 周期缓缓升腾；在 prefers-reduced-motion 下定格为静态曲线。
- 冲泡计时器进度环平滑消退（SVG stroke-dashoffset），运行时数字每秒轻柔呼吸一次（4% 不透明度微幅起伏）；点击暂停即刻定格。
- 风味芯片与色卡式茶类芯片在切换时 220ms 交叉淡入淡出；开启减少动态效果后所有过渡转为即时变化。

## 视觉与图像风格
同一组暖调拍摄：每张照片都是茶——热气袅袅的倾注茶汤、麻布或深胡桃木上的干茶、粗陶茶壶与茶荷——在柔和温暖的侧窗光下呈现琥珀与陶土色调，浅景深、50-85mm 微距质感。无人像、无可读包装字样、无商标。

## 品牌语气
安静而富有感官画面：蜜香、松烟、幽兰——先谈滋味，再讲信息，绝不推销。文字从不催促读者。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/tea-shop-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
