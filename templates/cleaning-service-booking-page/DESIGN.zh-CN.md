---
name: "保洁服务预约页"
name_en: "Cleaning Service Booking Page"
colors:
  white_page: "#FBFDFF"
  mist: "#EFF4F8"
  card: "#FFFFFF"
  sky_ink: "#1F5FA8"
  sky_deep: "#174A85"
  sky_mist: "#E3EFFA"
  slate: "#5A6B7A"
  citrus: "#F2A93B"
  citrus_deep: "#D98F1F"
  good: "#2E9E6B"
  rule: "#DDE6EC"
typography:
  display_h1_h2_h3_section_labels_the_price_figure_the_wordmark: { family: "Poppins", weights: [500, 700] }
  text_and_ui_body_buttons_checklist_form_fields_captions_tabular_numerals_for_all_prices: { family: "Plus Jakarta Sans", weights: [400, 600, 700] }
spacing: "8px 基准单位。容器最大宽度 1140px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 栏网格，栏间距 24px。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号阶梯：H1 clamp(40px, 5.8vw, 72px) Poppins 700、行高 1.06；H2 clamp(28px, 3.8vw, 44px) Poppins 700；H3 20px Poppins 500；实时总价 Poppins 700 40px 柑橘暖黄等宽数字；导语 Plus Jakarta 400 17px / 1.65；正文 15.5px / 1.7（最大行宽 64ch）；眉标 Plus Jakarta 700 12px 大写风格、字距 0.14em 石板灰；图注 13px 石板灰。按钮：高 50px，Plus Jakarta 700 14.5px；主按钮天空墨蓝底配纯白字，次按钮 1px 天空墨蓝描边配天空墨蓝字。输入框：高 50px，1px 细线灰边框、纯白底，聚焦切换天空墨蓝边框。全局焦点环：2px 天空墨蓝外框、偏移 3px。"
radius: "卡片、计算器、按钮、输入框、附加项磁贴与汇总面板统一 16px。仅胶囊按钮、步进器按钮、徽章与星芒使用 999px 全圆角。"
---

# 保洁服务预约页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **净白底色** `#FBFDFF` — 全站页面主背景色。
- **晨雾灰蓝** `#EFF4F8` — 交替区块背景（清洁清单、用户评价）、标签底色与悬停填充。
- **卡片纯白** `#FFFFFF` — 计算器面板、预约汇总卡、附加项卡片与确认面板。
- **天空墨蓝** `#1F5FA8` — 主色：标题强调色、主按钮、选中胶囊与焦点环。
- **深空蓝** `#174A85` — 主按钮悬停态与页脚背景色。
- **淡天蓝** `#E3EFFA` — 选中标签底色、步进器凹槽与汇总总价条。
- **石板灰** `#5A6B7A` — 次级文字、图注、眉标与未选中标签。
- **柑橘暖黄** `#F2A93B` — 唯一暖调强调色：实时报价数字、附加项价格、星芒装饰、省钱徽章与已预约印章。
- **深柑橘** `#D98F1F` — 柑橘色悬停态与折扣徽章文字。
- **清新绿** `#2E9E6B` — 清单对勾、信任保障条图标与预约成功对勾。
- **细线灰** `#DDE6EC` — 1px 细分隔线、卡片边框与输入框边框。

## 字体排版
- **展示字体：H1、H2、H3、区块标题、报价数字与字标** — Poppins（OFL），字重 500/700。请自托管字体文件。
- **正文与界面：正文、按钮、清单、表单字段、图注；所有价格启用等宽数字** — Plus Jakarta Sans（OFL），字重 400/600/700。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。容器最大宽度 1140px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 栏网格，栏间距 24px。区块上下内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字号阶梯：H1 clamp(40px, 5.8vw, 72px) Poppins 700、行高 1.06；H2 clamp(28px, 3.8vw, 44px) Poppins 700；H3 20px Poppins 500；实时总价 Poppins 700 40px 柑橘暖黄等宽数字；导语 Plus Jakarta 400 17px / 1.65；正文 15.5px / 1.7（最大行宽 64ch）；眉标 Plus Jakarta 700 12px 大写风格、字距 0.14em 石板灰；图注 13px 石板灰。按钮：高 50px，Plus Jakarta 700 14.5px；主按钮天空墨蓝底配纯白字，次按钮 1px 天空墨蓝描边配天空墨蓝字。输入框：高 50px，1px 细线灰边框、纯白底，聚焦切换天空墨蓝边框。全局焦点环：2px 天空墨蓝外框、偏移 3px。
- 圆角：卡片、计算器、按钮、输入框、附加项磁贴与汇总面板统一 16px。仅胶囊按钮、步进器按钮、徽章与星芒使用 999px 全圆角。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于入场显现与价格跳变；--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于预约确认状态切换。干脆轻快。
- 显现：包裹在 <Reveal> 中的模块初始 opacity 0、translateY(12px)，进入视口 15% 时以 600ms --ease-out 落定（Motion whileInView，仅触发一次）。同级元素错峰 70ms。
- 价格行：每次报价变更在 400ms --ease-io 内滚动计数至新金额（tabular-nums 保持宽度稳定）；发生变动的明细行以淡天蓝背景闪亮 300ms 一次。
- 步进器：每次增减数字轻弹 1.0→1.15→1.0（200ms）；+/- 按钮为 40px 圆形。
- 频次胶囊：选中胶囊填充天空墨蓝，同时柑橘暖黄的「立省 15%」/「立省 25%」徽章缩放弹出（240ms）。
- 附加项磁贴：切换选中时，一道柑橘色对勾以 240ms 宽度展开划过磁贴，价格明细行随之滑入。
- 日期标签：选中填充淡天蓝并带天空墨蓝描边；不可约日期呈 40% 不透明度并加删除线；整条日期栏支持水平贴合滚动（scroll-snap）。
- 清洁清单：滚动进入视口时，清新绿对勾沿路径描边绘制一次（stroke-dashoffset，40ms 错峰）。
- 预约确认：面板以 280ms --ease-io 滑动切换；代码绘制的柑橘色「已预约」圆章带轻微回弹缩放盖下，四周小巧的四角星芒同时轻弹绽放一次。
- 链接：.link-draw 在悬停及 focus-visible 时用 250ms 生长出 1px currentColor 下划线。
- prefers-reduced-motion: reduce——取消滚动计数（即时显示数值）、取消描边、弹跳与扫过动画；保留颜色与边框悬停变化。在 index.css 中使用 CSS @media 并在组件中配合 Motion 的 useReducedMotion。

## 视觉与图像风格
明亮通透的实景风格摄影，四张均为本模板统一定制：日光满溢的房间、纯白与天蓝配色点缀柑橘暖意、清爽洁净的居家细节（不做脏乱前后对比拼接，只呈现焕然一新的空间）。绝不出现人物——仅展示房间、洗手台、叠好的毛巾与清洁工具篮。画面中无可读文字或商标。所有照片使用 object-fit: cover 与「素材」指定的 object-position，圆角 16px，无阴影；置于净白底色上的照片配 1px 细线灰描边。图注采用 Plus Jakarta Sans 13px 石板灰。纯代码绘制元素：星芒、预约印章、步进器符号、清单对勾与 favicon。图标仅使用 lucide-react，描边宽度 1.75。

## 品牌语气
清爽、直白、带点轻快气泡感——擦亮的玻璃窗配利落大白话。具体列出服务内容，杜绝「匠心深洁美学」类空话，顺带开一个关于踢脚线的小玩笑。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/cleaning-service-booking-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
