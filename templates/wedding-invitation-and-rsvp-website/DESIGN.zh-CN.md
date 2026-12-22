---
name: "婚礼邀请与 RSVP 网站"
name_en: "Wedding Invitation and RSVP Website"
colors:
  ivory: "#F8F5EE"
  paper: "#FDFBF7"
  linen: "#F0EBDF"
  sage: "#8A9B84"
  olive: "#4E5A48"
  blush: "#C98D84"
  blush_deep: "#B26F66"
  ink: "#32362F"
  stone: "#6B6F63"
  rule: "#E2DCCF"
typography:
  display_the_couple_s_names_h1_h2_h3_chapter_titles_timeline_titles_countdown_numbers_the_wordmark: { family: "Gilda Display", weights: [400] }
  text_and_ui_body_eyebrows_buttons_nav_form_fields_timeline_times_font_variant_numeric_tabular_nums_captions: { family: "Jost", weights: [300, 400, 500] }
spacing: "8px 基准单位。容器最大宽度 1080px 居中，两侧内边距桌面端 48px、平板 32px、640px 以下 20px。区块垂直内边距桌面端 112px、1024px 以下 80px、640px 以下 64px。字号层级：H1（新人姓名）clamp(56px, 9vw, 120px) Gilda Display 400，行高 1.04，字距 0.01em；H2 clamp(32px, 4vw, 52px) Gilda 400；H3 24px Gilda 400；姓名间的 & 号以鼠尾草绿 Jost 300 斜体排版（因 Gilda 无斜体）；导语 Jost 300 18px / 1.75、85% Ink；正文 Jost 400 16px / 1.8（最大宽 64ch）；眉题 Jost 500 12px 大写字距 0.2em Olive 前配 16px 手绘小枝叶；图注 Jost 400 13px Olive。按钮高 50px、左右内边距 28px、Jost 500 14px 字距 0.12em 大写（主按钮 Ink 底 Paper 字，次按钮 1px Olive 框 Olive 字）。输入框高 50px、1px Rule 框、Paper 底、16px Jost、聚焦转 Sage 框。全局聚焦环 2px Blush 外框、偏移 3px。"
radius: "卡片、输入框、胶囊、照片与 RSVP 面板为 14px；仅胶囊芯片、同行人数步进按钮、时间轴圆点与爱心使用 999px。"
---

# 婚礼邀请与 RSVP 网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **象牙白** `#F8F5EE` — 全站主背景色。
- **暖纸白** `#FDFBF7` — 卡片底色（故事章节、酒店、RSVP 面板、礼单卡片）。
- **亚麻米** `#F0EBDF` — 交替区块背景（当日日程、礼单）、输入框填充、胶囊悬停底色。
- **鼠尾草绿** `#8A9B84` — 植物线稿、章节圆点、时间轴节点、选中胶囊与眉题装饰。
- **橄榄青** `#4E5A48` — 浅底次级文字、时间轴时刻、图注与图标色。
- **腮红粉** `#C98D84` — 唯一暖调强调色：爱心、倒计时数字、出席态「欣然赴约」与聚焦外环。
- **深腮红** `#B26F66` — 腮红粉悬停态、主按钮按压态、主菜选中边框。
- **墨灰绿** `#32362F` — 新人姓名、标题与正文、主描边按钮。
- **石灰褐** `#6B6F63` — 柔和辅助文案、次按钮、禁用输入框。
- **细线米** `#E2DCCF` — 1px 分隔细线、卡片边框、输入框边框、时间轴底线。

## 字体排版
- **展示体：新人姓名、H1、H2、H3、章节标题、日程标题、倒计时数字、字标** — Gilda Display（OFL），字重 400。请自托管字体文件。
- **正文与界面：正文、眉题、按钮、导航、表单项、日程时刻（font-variant-numeric: tabular-nums）、图注** — Jost（OFL），字重 300/400/500。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。容器最大宽度 1080px 居中，两侧内边距桌面端 48px、平板 32px、640px 以下 20px。区块垂直内边距桌面端 112px、1024px 以下 80px、640px 以下 64px。字号层级：H1（新人姓名）clamp(56px, 9vw, 120px) Gilda Display 400，行高 1.04，字距 0.01em；H2 clamp(32px, 4vw, 52px) Gilda 400；H3 24px Gilda 400；姓名间的 & 号以鼠尾草绿 Jost 300 斜体排版（因 Gilda 无斜体）；导语 Jost 300 18px / 1.75、85% Ink；正文 Jost 400 16px / 1.8（最大宽 64ch）；眉题 Jost 500 12px 大写字距 0.2em Olive 前配 16px 手绘小枝叶；图注 Jost 400 13px Olive。按钮高 50px、左右内边距 28px、Jost 500 14px 字距 0.12em 大写（主按钮 Ink 底 Paper 字，次按钮 1px Olive 框 Olive 字）。输入框高 50px、1px Rule 框、Paper 底、16px Jost、聚焦转 Sage 框。全局聚焦环 2px Blush 外框、偏移 3px。
- 圆角：卡片、输入框、胶囊、照片与 RSVP 面板为 14px；仅胶囊芯片、同行人数步进按钮、时间轴圆点与爱心使用 999px。

## 动效语言
- 缓动曲线：显现与倒计时采用 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)；折叠面板与 RSVP 切换采用 --ease-io cubic-bezier(0.65, 0, 0.35, 1)。柔和舒缓，呈现纸品而非软件的质感。
- 显现：<Reveal> 区块初始透明度 0、translateY(16px)，进入视口 15% 时以 900ms --ease-out 归位（Motion whileInView，viewport once），同级错开 100ms。
- 首屏：加载 400ms 后新人姓名以 200ms 间隔自 translateY(20px) 淡入上浮，随后 & 枝叶在 1200ms 内描边绘出（stroke-dashoffset 归零），最后倒计时淡入。首屏照片 hero-barn.webp 在 2600ms 内从 1.05 缩至 1.0，随滚动平移 0 至 8%（Motion useScroll，offset ['start start', 'end start']）。
- 倒计时：四格共处一条细线上，每秒仅对变化位做 240ms 纵向交叉滑换，不用翻页钟；prefers-reduced-motion 下瞬切。
- 故事章节：各章显现时圆点填满鼠尾草绿，连接竖线随滚动向下生长（scaleY 0 至 1，transform-origin: top，对列表使用 useScroll）。
- 日程时间轴：各行以 100ms 错落显现，时刻数字随行淡换，圆点自 scale 0.6 轻弹一次。
- RSVP：出席开关在「欣然赴约」（Blush）与「遗憾缺席」（Stone）间滑动小爱心；主菜胶囊选中填满鼠尾草绿；人数步进器带 200ms 缩放脉冲；提交后表单滑出、致谢卡滑入（16px 上移，320ms --ease-io，AnimatePresence mode 'wait'），卡片爱心在 700ms 内描边绘出。
- FAQ 折叠面板：高度 0 至 auto 且透明度 0 至 1，340ms --ease-io，Plus 旋转 45° 变为 X。
- 礼单卡片：悬停上浮 4px，手绘丝带由微倾 6px 归正为 0。
- 页头：初始透明配 Ink 字，滚动超 40px 转为 92% Ivory 加 backdrop-filter blur(8px) 与 1px Rule 底边，过渡 250ms；锚点导航常驻 .link-draw 下划线动画。
- prefers-reduced-motion: reduce — 关闭照片缩放与视差、姓名上浮、枝叶与爱心描边、数字滚动及布局动画（静止呈现，倒计时瞬切），保留色彩与边框悬停；通过 index.css @media 与 Motion useReducedMotion 共同实现。

## 视觉与图像风格
仅使用柔和浪漫的真实感摄影，全部六张均为本模板统一风格定制：花园柔和自然光、象牙白与鼠尾草绿配腮红粉点缀、浅景深与细腻胶片颗粒。绝不出现人物——仅呈现场地、花艺、请柬纸品、餐桌布置与烛光，无人脸、无人手、无戴戒手指，请柬保持空白无字。每张照片均用 object-fit: cover 并遵循素材中的 object-position，14px 圆角无阴影，象牙白底上的照片带 1px Rule 边框。图注用 Jost 13px Olive。代码绘制植物角饰、章节节点、时间轴圆点、爱心、场地草图与礼单卡片。图标仅用 lucide-react，描边宽度 1.5。

## 品牌语气
温润、亲切、带点轻巧幽默，仿佛是新人挑了个灵感不错的一天亲笔写就。短段落、具体细节（精确时刻、步行分钟数、菜单名称），不落正式请柬的俗套，不用感叹号。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/wedding-invitation-and-rsvp-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
