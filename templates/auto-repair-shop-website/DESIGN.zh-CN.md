---
name: "汽修店网站"
name_en: "Auto Repair Shop Website"
colors:
  shop_white: "#F6F5F1"
  mist: "#ECEBE4"
  steel: "#2E4A62"
  steel_deep: "#22394C"
  ink: "#20242A"
  slate: "#5B6470"
  safety: "#F2B705"
  safety_deep: "#C99A04"
  good: "#2E7D4F"
  rule: "#D9D7CF"
typography:
  display_h1_h2_h3_service_names_the_phone_number_price_ranges_the_wordmark_barlow_condensed_workhorse_caps: { family: "Barlow Condensed", weights: [500, 600] }
  text_and_ui_body_buttons_form_fields_faq_answers_captions: { family: "Barlow", weights: [400, 600] }
spacing: "8px 基准单位。容器最大宽度 1200px 并居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 栏网格，栏间距 24px。区块垂直内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字阶规范：H1 clamp(46px, 7vw, 92px) Barlow Condensed 600 大写，行高 0.98；H2 clamp(32px, 4.4vw, 54px) Barlow Condensed 600 大写；H3 22px Condensed 600；页眉电话 Condensed 600 24px 等宽数字；导语 Barlow 400 18px / 1.65 深墨黑 90%；正文 16px / 1.7（最大宽度 64ch）；眉标 Barlow 600 12px 大写、字距 0.18em 岩灰；图注 13px 岩灰；价格区间 Condensed 600 20px，区间破折号采用警示黄。按钮：高 52px，Barlow 600 14px 大写、字距 0.06em。主按钮：工业钢蓝填充、车间白文字。次按钮：1px 深墨黑边框、深墨黑文字。输入框：高 50px，1px 细线灰边框、纯白填充，聚焦态为工业钢蓝边框。全局焦点环：2px 工业钢蓝轮廓线配 3px 偏移。"
radius: "卡片、按钮、输入框、标签与照片统一使用 6px。999px 仅用于胶囊按钮、徽章与营业中圆点。"
---

# 汽修店网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **车间白** `#F6F5F1` — 两个页面的主背景色。
- **浅雾灰** `#ECEBE4` — 交替区块背景（服务项目、异响问答）与悬停填充。
- **工业钢蓝** `#2E4A62` — 主色调：标题墨色、主按钮、选中标签与焦点环。
- **深钢蓝** `#22394C` — 主按钮悬停态、页脚背景与质保条底色。
- **深墨黑** `#20242A` — 正文、服务名称与图标颜色。
- **岩灰** `#5B6470` — 次级文字、图注、眉标与价格补充尾注。
- **警示黄** `#F2B705` — 唯一强调色：价格区间连接符与标记、质保徽章、选中日期、键盘焦点点缀与胎纹分隔线。
- **深警示黄** `#C99A04` — 警示黄的悬停与按下状态。
- **确认绿** `#2E7D4F` — 预约确认对勾、「营业中」圆点与质保核对勾。
- **细线灰** `#D9D7CF` — 1px 发丝线、卡片边框、输入框边框与分隔线。

## 字体排版
- **展示字体：H1、H2、H3、服务名称、电话号码、价格区间与字标——Barlow Condensed 实干型大写风格** — Barlow Condensed（OFL），字重 500/600。请自托管字体文件。
- **正文与界面：正文、按钮、表单字段、FAQ 回答与图注** — Barlow（OFL），字重 400/600。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。容器最大宽度 1200px 并居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 栏网格，栏间距 24px。区块垂直内边距桌面端 96px、1024px 以下 72px、640px 以下 56px。字阶规范：H1 clamp(46px, 7vw, 92px) Barlow Condensed 600 大写，行高 0.98；H2 clamp(32px, 4.4vw, 54px) Barlow Condensed 600 大写；H3 22px Condensed 600；页眉电话 Condensed 600 24px 等宽数字；导语 Barlow 400 18px / 1.65 深墨黑 90%；正文 16px / 1.7（最大宽度 64ch）；眉标 Barlow 600 12px 大写、字距 0.18em 岩灰；图注 13px 岩灰；价格区间 Condensed 600 20px，区间破折号采用警示黄。按钮：高 52px，Barlow 600 14px 大写、字距 0.06em。主按钮：工业钢蓝填充、车间白文字。次按钮：1px 深墨黑边框、深墨黑文字。输入框：高 50px，1px 细线灰边框、纯白填充，聚焦态为工业钢蓝边框。全局焦点环：2px 工业钢蓝轮廓线配 3px 偏移。
- 圆角：卡片、按钮、输入框、标签与照片统一使用 6px。999px 仅用于胶囊按钮、徽章与营业中圆点。

## 动效语言
- 缓动函数：显现动效使用 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)；表单切换与 FAQ 展开使用 --ease-io cubic-bezier(0.65, 0, 0.35, 1)。如修车车间般稳重扎实——绝无弹跳感。
- 区块显现：由 <Reveal> 包裹的区块初始处于 opacity 0、translateY(12px)，进入视口 15% 时经 600ms --ease-out 落定（Motion whileInView，viewport once）。同级元素错峰 70ms。
- 首屏：工位照片在 2400ms 内从 1.04 缓慢缩至 1.0；标题上浮 18px；电话号码压轴显现并伴随警示黄下划线绘出。
- 服务行：悬停时底色填充浅雾灰，价格区间向右轻移 6px 并带警示黄刻度；右侧淡入指向 ./booking.html?service=<slug> 的「预约」胶囊按钮。
- 质保条：滚动至视口时徽章单次描边绘出（stroke-dashoffset）；三条承诺以 60ms 错峰显现。
- 异响问答：手风琴以 300ms --ease-io 从 0 展开至 auto；每次展开时，对应的声音波形图标（尖叫/敲击/嗡鸣/摩擦四组 SVG 波形）单次播放波形动效（减弱动态效果模式下关闭）。
- 预约表单：日期标签选中时于 150ms 内填充工业钢蓝；校验失败提交时横向轻晃 4px 并展示行内提示；提交后经 300ms --ease-io 切换至确认态，绘出确认绿对勾并盖下一枚由 -6deg 旋至 -2deg 的警示黄「已入工单」印章。
- 胎纹分隔线：随区块进入视口滑入展开（600ms，仅一次）。
- 链接：.link-draw 在悬停与 focus-visible 时于 250ms 内展开 1px currentColor 下划线。
- prefers-reduced-motion: reduce —— 关闭缩放、描边、错峰与印章动画，所有元素直接静止呈现。同时在 index.css 中使用 CSS @media 并在组件中使用 Motion 的 useReducedMotion。

## 视觉与图像风格
车间纪实摄影，六张均专为本模板拍摄制作、风格统一：整洁的独立修车工位、暖色调工作灯配钢蓝色阴影、去除车标的通用车辆（无标志、无清晰车牌——车牌留白或遮蔽）、工具、轮胎与配件。绝不出现人物（无人脸、无手部），无清晰可读文字或招牌。所有照片采用 object-fit cover 并使用「素材」中指定的 object-position，6px 圆角、无阴影；置于车间白上的照片加 1px 细线灰边框。图注采用 Barlow 13px 岩灰。代码绘制元素：胎纹分隔线、四枚异响波形 SVG、质保徽章、「已入工单」印章、选项标签与 favicon。图标仅使用 lucide-react，描边宽度 2。

## 品牌语气
直来直去的汽修前台口吻：短句干脆、区间精确（如「$180–320，视刹车片型号而定」），拿车况轻松打趣，但绝不拿车主开玩笑。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/auto-repair-shop-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
