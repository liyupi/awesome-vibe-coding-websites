---
name: "暖通空调冷暖网站"
name_en: "HVAC Heating and Cooling Website"
colors:
  deep_navy: "#0B1F3A"
  navy_deep: "#081729"
  ember_red: "#FF4D2E"
  ember_tint: "#FFE7E2"
  ice_cyan: "#3DD6F5"
  ice_tint: "#E2F6FC"
  warm_white: "#F6F8FA"
  white: "#FFFFFF"
  ink: "#10233F"
  steel: "#54627A"
  hairline: "#DCE4EC"
typography:
  display_headlines_section_titles_stats_nav: { family: "Barlow Condensed", weights: [500, 600, 700] }
  body_paragraphs_controls_table_cells: { family: "Barlow", weights: [400, 500, 600, 700] }
spacing: "区块间距桌面端 96px / 移动端 64px；区块头部采用 14px 宽字距眉标（随区块冷暖属性取余烬红或冰晶青）配 Barlow Condensed 700 标题（clamp(30px, 3.4vw, 46px)）；卡片内边距 28px，网格间距 24px。"
radius: "硬朗工程风格：卡片与标签芯片 2px，按钮 0px，照片与表盘面板 6px。"
---

# 暖通空调冷暖网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深海军蓝** `#0B1F3A` — 首屏底色、深色区块、顶栏与页脚
- **极深海蓝** `#081729` — 页脚与急修横幅底色
- **余烬红** `#FF4D2E` — 采暖区块、紧急提示、主行动按钮与表盘左弧
- **余烬浅粉** `#FFE7E2` — 浅色背景上的采暖标签与高亮
- **冰晶青** `#3DD6F5` — 制冷区块、数据指标、链接与表盘右弧
- **冰晶浅蓝** `#E2F6FC` — 信息说明面板与制冷标签
- **暖浅灰白** `#F6F8FA` — 浅色区块交替底色
- **纯白** `#FFFFFF` — 卡片与表单面板
- **墨蓝** `#10233F` — 浅色背景上的标题与正文
- **钢青灰** `#54627A` — 浅色背景上的次要文字；深色背景上使用 #9FB0C6
- **细线灰蓝** `#DCE4EC` — 细分隔线与卡片边框

## 字体排版
- **展示标题、区块标题、统计数字与导航** — Barlow Condensed（OFL），字重 500/600/700。请自托管字体文件。
- **正文段落、表单控件与表格单元格** — Barlow（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与圆角
- 间距：区块间距桌面端 96px / 移动端 64px；区块头部采用 14px 宽字距眉标（随区块冷暖属性取余烬红或冰晶青）配 Barlow Condensed 700 标题（clamp(30px, 3.4vw, 46px)）；卡片内边距 28px，网格间距 24px。
- 圆角：硬朗工程风格：卡片与标签芯片 2px，按钮 0px，照片与表盘面板 6px。

## 动效语言
- 区块进入视口时通过 useInView 触发一次性淡入上升（16px、500ms、错峰 60–90ms）。
- 首屏表盘指针以 4s 循环空闲摆动 ±4°；选型结果表盘指针以 600ms 补间指向对应冷吨位置；统计数字以 900ms 递增滚数。
- 维保套餐卡片带 200ms 悬停轻抬；急修横幅仅对背景做 3s 循环微弱明暗脉动。
- 在 prefers-reduced-motion 下全部动效立即关闭；不使用视差、滚动劫持或自动播放媒体。

## 视觉与图像风格
同一拍摄调性的专业工程摄影：深蓝暮色建筑外立面与空调外机及暖色窗灯、明亮洁净的室内设备间与风管工艺，以及三张棚拍技师肖像（虚构人物、年龄与形象多样、工装无任何 Logo）。所有设备均为通用造型，机身不得出现可读型号、品牌标志或文字。

## 品牌语气
朴实自信的技师口吻——用短句讲清数字、承诺与原理。读起来像一位乐于科普的老师傅，绝不像背话术的销售。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/hvac-heating-and-cooling-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
