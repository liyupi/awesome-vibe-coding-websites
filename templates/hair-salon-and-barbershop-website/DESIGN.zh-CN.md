---
name: "美发沙龙与理发店网站"
name_en: "Hair Salon and Barbershop Website"
colors:
  cream: "#F7F2E7"
  oat: "#EFE7D5"
  card: "#FFFEF9"
  forest: "#24382B"
  forest_soft: "#2F4A39"
  ink: "#23201A"
  muted: "#7C7466"
  rule: "#DDD2BC"
  brass: "#A87B2F"
  brass_deep: "#8C6624"
  brass_light: "#D9B36A"
  sage: "#7C8B6F"
typography:
  display_h1_h2_h3_service_names_stylist_names_prices_in_large_sizes_the_wordmark_booking_reference: { family: "Bodoni Moda", weights: [500, 600] }
  text_and_ui_body_eyebrows_buttons_nav_form_fields_review_attributions_numbers_font_variant_numeric_tabular_nums_for_prices_durations_and_hours: { family: "Karla", weights: [400, 500, 700] }
spacing: "8px 基准网格。容器最大宽度 1200px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 112px、1024px 以下 80px、640px 以下 64px。字阶：H1 clamp(44px, 6.2vw, 92px) Bodoni Moda 500，行高 1.02，字距 -0.01em；H2 clamp(32px, 4vw, 56px) Bodoni 500，行高 1.06；H3 25px Bodoni 600，行高 1.2；标题中的斜体短语采用 Bodoni 500 斜体（在 content.ts 中以 *星号* 标注并渲染为 <em>）；导语 Karla 400 18px / 1.65，墨黑 85% 不透明度；正文 Karla 400 16px / 1.7（最大宽度 62ch）；眉标 Karla 700 12px 全大写、字距 0.16em 暖灰，前配 24px × 1px 黄铜短线（间距 12px）；图注 Karla 400 13px 暖灰。按钮：高 50px，内边距 0 26px，Karla 700 14px 全大写字距 0.1em；主按钮黄铜底配卡片白字；次按钮 1px 墨黑边框、墨黑字、透明底（在照片上为 1px 卡片白边框与卡片白字）。小按钮高 38px，内边距 0 16px，12px 字号。输入框：高 50px，1px 细线灰边框，卡片白底，16px Karla，聚焦边框黄铜色。全局焦点环：2px 黄铜描边、3px 偏移。"
radius: "卡片、按钮、输入框、芯片、照片与确认凭证圆角为 10px；999px 仅用于时长与价格胶囊、营业中圆点、步骤圆点与时间芯片。"
---

# 美发沙龙与理发店网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **奶油白** `#F7F2E7` — 双页主背景与输入框底色。
- **燕麦** `#EFE7D5` — 交替区块背景（服务价目、作品集）、行与芯片悬停填充、图片衬底。
- **卡片白** `#FFFEF9` — 卡片表面（发型师卡、评价卡、确认凭证）与浅色弹窗背景。
- **森林深绿** `#24382B` — 首屏遮罩基色、跑马灯区块、页脚、确认卡顶栏与照片遮罩（如 rgba(36,56,43,x)）。
- **柔和森林绿** `#2F4A39` — 森林深绿底上的悬停表面、时间芯片选中填充与深色区块边框。
- **墨黑** `#23201A` — 浅色背景上的标题与正文、主描边按钮与图标颜色。
- **暖灰** `#7C7466` — 次要文字、图注、眉标以及禁用日期和时段（45% 不透明度）。
- **细线灰** `#DDD2BC` — 1px 细分隔线、卡片边框、输入框边框与分割线。
- **黄铜金** `#A87B2F` — 唯一主强调色：主按钮、价格、时长胶囊、当前步骤圆点、焦点环与森林深绿底上的跑马灯文字。
- **深黄铜** `#8C6624` — 主按钮悬停与按压态。
- **浅黄铜** `#D9B36A` — 森林深绿背景上的黄铜替代色（价格、激活边框）。
- **鼠尾草灰绿** `#7C8B6F` — 沉静的辅助色：营业中圆点与文字、「欢迎直接到店」标签与预约成功勾选标记。

## 字体排版
- **展示字体：H1、H2、H3、服务名称、发型师姓名、大号价格、文字标志与预约编号** — Bodoni Moda（OFL），字重 500/600。请自托管字体文件。
- **正文与界面：正文、眉标、按钮、导航、表单字段、评价署名、数字（价格、时长与营业时间使用 font-variant-numeric tabular-nums）** — Karla（OFL），字重 400/500/700。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准网格。容器最大宽度 1200px 居中，左右内边距桌面端 48px、平板端 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 112px、1024px 以下 80px、640px 以下 64px。字阶：H1 clamp(44px, 6.2vw, 92px) Bodoni Moda 500，行高 1.02，字距 -0.01em；H2 clamp(32px, 4vw, 56px) Bodoni 500，行高 1.06；H3 25px Bodoni 600，行高 1.2；标题中的斜体短语采用 Bodoni 500 斜体（在 content.ts 中以 *星号* 标注并渲染为 <em>）；导语 Karla 400 18px / 1.65，墨黑 85% 不透明度；正文 Karla 400 16px / 1.7（最大宽度 62ch）；眉标 Karla 700 12px 全大写、字距 0.16em 暖灰，前配 24px × 1px 黄铜短线（间距 12px）；图注 Karla 400 13px 暖灰。按钮：高 50px，内边距 0 26px，Karla 700 14px 全大写字距 0.1em；主按钮黄铜底配卡片白字；次按钮 1px 墨黑边框、墨黑字、透明底（在照片上为 1px 卡片白边框与卡片白字）。小按钮高 38px，内边距 0 16px，12px 字号。输入框：高 50px，1px 细线灰边框，卡片白底，16px Karla，聚焦边框黄铜色。全局焦点环：2px 黄铜描边、3px 偏移。
- 圆角：卡片、按钮、输入框、芯片、照片与确认凭证圆角为 10px；999px 仅用于时长与价格胶囊、营业中圆点、步骤圆点与时间芯片。

## 动效语言
- 缓动曲线：--ease-out 为 cubic-bezier(0.22, 0.61, 0.36, 1)，用于显现与步骤过渡；--ease-io 为 cubic-bezier(0.65, 0, 0.35, 1)，用于手风琴、标签与步骤切换。无弹跳效果。
- 显现动画：包裹在 <Reveal> 中的区块初始为 opacity 0、translateY(18px)，可见度达 15% 时（Motion whileInView，viewport once）以 700ms --ease-out 落定，列表中同级元素按 index 属性错峰 80ms。
- 首屏照片：加载时在 2200ms --ease-out 内从 1.07 缩放至 1.0；滚动出首屏时，照片沿纵轴平移自身高度的 0% 至 10%（在首屏使用 Motion useScroll，offset ['start start', 'end start']），标题块在同一滚动区间淡出至透明度 0.25 并上移 -32px。H1 各行加载 150ms 后启动，从 translateY(26px) 与 opacity 0 上升显现，错峰 120ms。
- 跑马灯：森林深绿区块内一条连续滚动的短评带，以恒定 40px/s 向左滚动，悬停暂停，复制内容以实现无缝循环（CSS 动画；减弱动态效果时禁用）。
- 服务行：悬停时填充 60% 燕麦底色，并在 250ms 内从左侧滑入一条 24px × 2px 黄铜短线；右缘淡入「预约」入口。
- 发型师卡片：悬停时照片在 700ms --ease-out 内缩放至 1.04，卡片边框转为墨黑；「最近空档」胶囊交叉淡变为「预约 [name]」，链接至 ./booking.html?stylist=<id>（预约页预选该发型师；无参数打开时保持未选中，绝不报错）。
- 作品集：悬停时照片上浮 12px 并褪去燕麦画框；点击打开灯箱 Lightbox（85% 森林深绿遮罩、照片最大高度 80vh、卡片白图注、X 关闭、左右方向键切换、Escape 关闭），伴随 240ms 淡入与 16px 缩放落定。
- 预约步骤：步骤切换以 300ms --ease-io 配合 20px 水平位移交叉淡变（AnimatePresence mode 'wait'）。选中服务、发型师、日期或时段后芯片在 150ms 内填充变色；右侧粘性摘要总价在 400ms 内计数过渡至新金额。确认凭证卡翻转入场（rotateX -8deg 至 0，透明度 0 至 1，420ms --ease-out），预约编号在 700ms 内逐字符键入显现。
- 营业时间：仅在当前营业时，「营业中」圆点呈 1600ms 循环脉动（scale 1 至 1.25）。
- 页眉：位于首页首屏照片上方时呈透明底配卡片白文字；向下滚动超过 40px 后，以 250ms 过渡为 94% 奶油白底、10px 背景模糊、墨黑文字与 1px 细线灰底边。booking.html 从初始即呈实底。
- 文字链接：.link-draw 在悬停与 focus-visible 时，以 300ms --ease-out 将 1px currentColor 下划线宽度从 0% 延展至 100%。
- prefers-reduced-motion: reduce — 禁用首屏缩放与视差、H1 上升、跑马灯（改为静态居中引语）、数字计数、逐字键入与布局动画（直接静止呈现）。保留悬停变色与边框变化。在 index.css 中结合 CSS @media 与组件内 Motion useReducedMotion 实现。

## 视觉与图像风格
仅使用真实感摄影，温暖自然，六张图片均围绕同一视觉基调为本模板定制：深绿墙面、暖奶油光线、黄铜细节、皮革与木质，纪实编辑风格并带细腻颗粒。严禁出现人脸：聚焦室内环境、工具、理发椅与后脑发型细节。画面中不出现可读文字、标志或品牌工具标识。每张照片均使用 object-fit cover 并遵循「素材」中指定的 object-position，圆角 10px，无阴影；奶油白底上的照片加 1px 细线灰描边。照片下方图注采用 Karla 13px 暖灰。用代码绘制：网站图标、文字标志（纯字体）、时长与价格胶囊、确认凭证卡版式、分隔线与步骤条。图标仅用 lucide-react，描边宽度 1.5。

## 品牌语气
笃定、温暖而毫不做作，像一位听过无数关于头发倾诉的资深发型师。句式简短，给出具体数字（分钟、价格、座椅数），拒绝美业浮夸热词，不使用感叹号。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/hair-salon-and-barbershop-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
