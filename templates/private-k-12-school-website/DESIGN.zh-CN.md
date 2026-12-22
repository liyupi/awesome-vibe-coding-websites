---
name: "私立 K-12 学校网站"
name_en: "Private K-12 School Website"
colors:
  school_red: "#C62E2E"
  navy: "#16325C"
  navy_deep: "#0F2440"
  red_tint: "#FAE8E8"
  chalk_white: "#FBFBF8"
  white: "#FFFFFF"
  steel: "#5A6474"
  hairline: "#E5E6E1"
typography:
  display_headlines_division_names_prices: { family: "Source Serif 4", weights: [600, 700] }
  body_paragraphs_timelines_forms: { family: "Inter", weights: [400, 500, 600, 700] }
spacing: "典雅疏朗：区块垂直间距桌面端 96px / 移动端 64px；区块头部为 13px 加宽字距校徽红眉标，下方配 Source Serif 700 标题（字号 clamp(30px, 3.4vw, 46px)）；卡片内边距 26px，网格间距 22px。"
radius: "克制的学院风：卡片 6px、标签 4px、按钮 2px；照片 6px 圆角配 1px 深海蓝边框。"
---

# 私立 K-12 学校网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **校徽红** `#C62E2E` — 强调色：眉标、主按钮 CTA 与时间轴节点
- **深海蓝** `#16325C` — 主文字色、深色通栏背景与文字标志
- **极深蓝** `#0F2440` — 页脚底色
- **淡绯红** `#FAE8E8` — 标签芯片与高亮面板底色
- **粉笔白** `#FBFBF8` — 页面主底色
- **纯白** `#FFFFFF` — 卡片底色
- **钢板灰** `#5A6474` — 次要文字色
- **细线灰** `#E5E6E1` — 分割细线与卡片边框

## 字体排版
- **展示字体：标题、学部名称、学费金额** — Source Serif 4（OFL），字重 600/700。请自托管字体文件。
- **正文字体：段落、时间轴、表单** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与圆角
- 间距：典雅疏朗：区块垂直间距桌面端 96px / 移动端 64px；区块头部为 13px 加宽字距校徽红眉标，下方配 Source Serif 700 标题（字号 clamp(30px, 3.4vw, 46px)）；卡片内边距 26px，网格间距 22px。
- 圆角：克制的学院风：卡片 6px、标签 4px、按钮 2px；照片 6px 圆角配 1px 深海蓝边框。

## 动效语言
- 使用 useInView（仅触发一次）实现淡入上浮显现（位移 14px，550ms，70ms 交错）。
- 切换学部标签时时间轴以 200ms 交叉淡变；深海蓝轴线用 700ms 绘制展开，校徽红节点交错弹跳 1.1×。
- 估算器数值变化时以 200ms 平滑过渡；新闻卡片以 50ms 交错入场。
- 在 prefers-reduced-motion 下立即禁用所有动效；严禁视差滚动、滚动劫持或自动播放媒体。

## 视觉与图像风格
同一组拍摄风格的沐浴阳光校园摄影：草坪与红砖校舍、背影呈现儿童的明亮小学教室、背影呈现实验台前初中生的科学实验室、远景学生穿行书架间的温暖图书馆、远景校队身影的运动场，以及点亮的礼堂舞台——严禁出现可辨识面部、未成年人近景特写或可读标识牌。

## 品牌语气
温润的学院派笔调——具体、从容、带着克制的自豪。听起来像真正认识每个孩子的老师与校长在说话，而不是营销委员会的通稿。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/private-k-12-school-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
