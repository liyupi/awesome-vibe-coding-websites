---
name: "财务顾问网站"
name_en: "Financial Advisor Website"
colors:
  warm_white: "#FBFAF6"
  mist: "#F0EEE6"
  charcoal_soft: "#33352F"
  ink: "#23251F"
  slate: "#63665C"
  green_deep: "#2F5D50"
  green_mist: "#E4EDE8"
  brass: "#A8823F"
  rule: "#E0DDD1"
typography:
  display_h1_h2_h3_fee_tiers_the_balance_figure_the_wordmark_pt_serif_humanist_and_calm: { family: "PT Serif", weights: [400, 700] }
  text_and_ui_body_eyebrows_buttons_sliders_forms_captions_tabular_numerals_for_all_money: { family: "Public Sans", weights: [400, 600, 700] }
spacing: "以 8px 为基准单位。容器最大宽度 1080px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 列网格，列间距 24px。区块垂直内边距桌面端 104px、1024px 以下 78px、640px 以下 60px。字号体系：H1 clamp(40px, 5.8vw, 72px) PT Serif 700、行高 1.08；H2 clamp(28px, 3.8vw, 46px) PT Serif 700；H3 21px PT Serif 700；测算余额数字 PT Serif 700 44px 黄铜金等宽数字；导语 Public Sans 400 17.5px / 1.65（90% 墨黑）；正文 15.5px / 1.7（max-width 62ch）；眉标 Public Sans 700 12px 大写、0.16em 字距、石板灰；图注 13px 石板灰。按钮：高度 50px，Public Sans 700 14px。主按钮：深松绿填充、暖白文字。次按钮：1px 墨黑描边、墨黑文字。输入框：高度 50px、1px 细线灰边框、暖白底色、聚焦深松绿边框。全站焦点环：2px 深松绿轮廓配 3px 偏移。"
radius: "卡片、按钮、输入框、胶囊与摄影图统一 10px；仅药丸徽章、滑块圆钮与资历圆环使用 999px。"
---

# 财务顾问网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖白** `#FBFAF6` — 全页底层画布背景。
- **晨雾灰** `#F0EEE6` — 交替区块背景（计算器、执业资历）、胶囊底色与悬停填充。
- **柔炭黑** `#33352F` — 页脚背景与图片叠层深墨色。
- **墨黑** `#23251F` — 主副标题、正文文字与图标主色。
- **石板灰** `#63665C` — 次要文字、图注、眉标与假设说明行。
- **深松绿** `#2F5D50` — 主色：标题强调、主按钮、图表曲线、已选胶囊与焦点外环。
- **雾绿** `#E4EDE8` — 选中态胶囊底色、滑块轨道与卡片淡色铺底。
- **黄铜金** `#A8823F` — 全站唯一暖色点睛：测算余额数字、资历徽章圆环、滑块圆钮与脚注标记。
- **细线灰** `#E0DDD1` — 1px 极细分割线、卡片边框、输入框边框与表格横线。

## 字体排版
- **展示字体：H1、H2、H3、费用档位、测算余额数字、文字标志 — PT Serif，人文温润且沉静从容** — PT Serif（OFL），字重 400/700。请自托管字体文件。
- **正文与界面字体：正文、眉标、按钮、滑块、表单、图注；所有金额采用等宽数字** — Public Sans（OFL），字重 400/600/700。请自托管字体文件。

## 间距与圆角
- 间距：以 8px 为基准单位。容器最大宽度 1080px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 列网格，列间距 24px。区块垂直内边距桌面端 104px、1024px 以下 78px、640px 以下 60px。字号体系：H1 clamp(40px, 5.8vw, 72px) PT Serif 700、行高 1.08；H2 clamp(28px, 3.8vw, 46px) PT Serif 700；H3 21px PT Serif 700；测算余额数字 PT Serif 700 44px 黄铜金等宽数字；导语 Public Sans 400 17.5px / 1.65（90% 墨黑）；正文 15.5px / 1.7（max-width 62ch）；眉标 Public Sans 700 12px 大写、0.16em 字距、石板灰；图注 13px 石板灰。按钮：高度 50px，Public Sans 700 14px。主按钮：深松绿填充、暖白文字。次按钮：1px 墨黑描边、墨黑文字。输入框：高度 50px、1px 细线灰边框、暖白底色、聚焦深松绿边框。全站焦点环：2px 深松绿轮廓配 3px 偏移。
- 圆角：卡片、按钮、输入框、胶囊与摄影图统一 10px；仅药丸徽章、滑块圆钮与资历圆环使用 999px。

## 动效语言
- 缓动曲线：显现与图表绘制采用 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)；计算器数值联动与表单切换采用 --ease-io cubic-bezier(0.65, 0, 0.35, 1)。节奏沉稳克制——与金钱相关的页面动作应当从容不迫。
- 显现：包裹在 <Reveal> 中的内容块初始为 opacity 0、translateY(12px)，当进入视口 15% 时通过 Motion whileInView（viewport once）以 700ms --ease-out 落位；同级元素错峰 75ms。
- 首屏：顾问人像以 1200ms 从 96%→100% 柔缓浮现；H1 上升 16px；「纯咨询费」下方一次性绘制一道黄铜色下划线。
- 计算器：拖动滑块时，图表曲线与余额以 250ms --ease-io 平滑过渡；面积填充渐变至新形态；余额数字在 500ms 内滚动计数至新值；假设说明行交叉淡化。
- 费用行：悬停时从左侧滑入一道 2px 深松绿边线，右侧价格轻抬 1px。
- 执业资历：各徽章以 60ms 错峰显现，每枚黄铜圆环仅自绘一次。
- 预约表单：日期胶囊选中时在 150ms 内由雾绿填充转为深松绿；校验未通过提交时轻晃 4px 并显示行内提示；提交后以 300ms --ease-io 切换为确认态——手绘黄铜「TALK SOON」圆章轻柔缩放显现，回显「期待与您交谈，[NAME]。」与所选日期。
- 链接：.link-draw 在悬停与 focus-visible 时用 280ms 生长出 1px currentColor 下划线。
- prefers-reduced-motion: reduce —— 关闭所有绘制、数字滚动（即时显示数值）与错峰动画；元素保持静止就位；保留色彩与边框悬停反馈。在 index.css 中使用 CSS @media 并结合组件内 Motion 的 useReducedMotion 实现。

## 视觉与图像风格
四张风格统一的沉静实拍风摄影：柔和自然窗光、温润中性色调、安静整洁的办公室。顾问人像为 AI 生成的虚构人物（五十岁出头、亲和而值得信赖——便于用户替换为本人照片）；其余照片呈现办公桌、阅读角与空白笔记本——绝无其他人物、无可读文字、无品牌标志。每张图片使用 object-fit: cover 与「素材」指定的 object-position，圆角 10px，无投影；暖白底上的图片加 1px 细线灰描边。图注采用 Public Sans 13px 石板灰。纯代码绘制元素：favicon、资历徽章、滑块、推演图表与胶囊。图标仅限 lucide-react，描边宽度 1.75。

## 品牌语气
质朴、耐心、善用数字。每当提到专业术语便在同一句话里解释清楚。关于复利的冷幽默恰到好处地只出现一次。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/financial-advisor-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
