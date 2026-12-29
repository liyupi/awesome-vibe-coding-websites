---
name: "移动端评分反馈底部抽屉"
name_en: "Mobile Rating Review Bottom Sheet"
rounded: "full"
colors:
  warm_ivory_stage: "#F6F3EC"
  porcelain_sheet: "#FFFFFF"
  linen_hairline: "#E6DFD3"
  espresso_ink: "#1D1A16"
  warm_stone: "#6B6257"
  burnt_terracotta: "#D95D39"
  sunburst_amber: "#F59E0B"
  blush_apricot_tint: "#FFF2EB"
  crimson_recovery: "#DC2626"
  botanical_sage: "#2F855A"
typography:
  display_sheet_heading: { family: "Plus Jakarta Sans", weights: [600, 700] }
  body_chips_controls: { family: "DM Sans", weights: [400, 500, 600] }
  order_reference_code_snippet: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "居中展台移动端 16px / 桌面端 24px 外边距；抽屉卡片最大宽度 404px（390px 移动端零横向溢出），内边距左右 24px、顶部 14px、底部 24px，区块垂直间距 18px，全部评分按钮与主按钮触摸热区均 >= 44px。"
radius: "抽屉卡片 28px 圆角，上下文标签与角落悬浮胶囊 9999px 全圆角，文本框与主提交按钮 16px 圆角，评分轨道容器 20px 圆角。"
---

# 移动端评分反馈底部抽屉 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖象牙展台** `#F6F3EC` — 独立抽屉组件背后的纯净全屏画布底色。
- **瓷白抽屉面** `#FFFFFF` — 底部抽屉主卡片表面，搭配细腻暖灰细描边。
- **亚麻细描边** `#E6DFD3` — 1px 描边线、顶部拖拽握把轨道与未选中标签边框。
- **深焙墨黑** `#1D1A16` — 主标题、激活分值与高对比度图标色。
- **暖石炭灰** `#6B6257` — 次级标签、引导文案与未激活档位文字色。
- **焦陶赤橙** `#D95D39` — 主提交按钮、聚焦描边与已选好评标签强调色。
- **晨光琥珀** `#F59E0B` — 表情头像主高光、激活星标与高分档位的温暖光晕。
- **柔杏浅底** `#FFF2EB` — 已选反馈标签填充色与柔和情绪光晕底色。
- **绯红挽回** `#DC2626` — 低分档位（1-2 分）的表情提示强调色，强化情绪区分。
- **植萃鼠尾草** `#2F855A` — 感谢态勾选徽章与已提交确认标识色。

## 字体排版
- **展示与抽屉主标题** — Plus Jakarta Sans（OFL），字重 600/700。请自托管字体文件。
- **正文、标签与控件** — DM Sans（OFL），字重 400/500/600。请自托管字体文件。
- **订单编号与代码片段** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：居中展台移动端 16px / 桌面端 24px 外边距；抽屉卡片最大宽度 404px（390px 移动端零横向溢出），内边距左右 24px、顶部 14px、底部 24px，区块垂直间距 18px，全部评分按钮与主按钮触摸热区均 >= 44px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码矢量 SVG 与 HTML5 Canvas 工艺——原创几何变形表情头像、暖色径向光晕、Lucide 图标与多形状彩带粒子；零外部照片与零外部请求。

## 形状与圆角
- 圆角规范：抽屉卡片 28px 圆角，上下文标签与角落悬浮胶囊 9999px 全圆角，文本框与主提交按钮 16px 圆角，评分轨道容器 20px 圆角。（规范档位：`full`）

## 动效语言
- 主 SVG 表情头像通过弹簧物理参数（stiffness 340, damping 24）在 1 至 5 分间平滑插值眉角、眼眸开合、腮红透明度与嘴部三次贝塞尔曲线。
- 5 档评分按钮同时支持点击与横向指针连续滑动，配弹簧缩放回弹（激活态 scale 1.12，按压态 0.94）与滑动指示胶囊。
- 快捷标签网格在低分（1-2）、中分（3）与高分（4-5）切换时以 25ms 错峰柔切，并在 prefers-reduced-motion 下即时切换。
- 抽屉顶部握把支持弹性下拉回弹，或拖收后收纳为中央恢复胶囊按钮。
- 点击提交触发内联 HTML5 Canvas 彩带绽放，并平滑切换至致谢确认卡片。

## 品牌语气
温暖、人文、富有触感且克制从容，让用户在几秒内轻松留下反馈，毫无冗长问卷压迫感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-rating-review-bottom-sheet · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
