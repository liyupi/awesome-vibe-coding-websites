---
name: "瑜伽馆网站"
name_en: "Yoga Studio Website"
colors:
  sand: "#F5F1E8"
  shell: "#EDE6D8"
  card: "#FDFBF6"
  fern: "#2A352F"
  moss: "#6E7F6A"
  clay: "#AE7A64"
  clay_deep: "#916152"
  rule: "#DCD3C2"
  night: "#26302B"
typography:
  display_h1_h2_h3_class_names_teacher_names_prices_in_large_sizes_the_wordmark: { family: "Marcellus", weights: [400] }
  text_and_ui_body_eyebrows_buttons_nav_form_fields_schedule_times_numbers_font_variant_numeric_tabular_nums_for_times_and_prices: { family: "Mulish", weights: [400, 600, 800] }
spacing: "以 8px 为基础单位。主容器最大宽度 1160px，居中对齐，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列栅格，列间距 24px。区块上下内边距桌面端 104px、1024px 以下 80px、640px 以下 64px。字号层级：H1 clamp(42px, 6vw, 88px) Marcellus 400，行高 1.06，字距 0；H2 clamp(32px, 4vw, 54px) Marcellus 400，行高 1.1；H3 24px Marcellus 400，行高 1.25；导语 Mulish 400 18px / 1.7 Fern 85% 透明度；正文 Mulish 400 16px / 1.75（最大宽 64ch）；眉标 Mulish 800 12px 大写字母字距 0.18em Moss，前方配一条 24px × 1px 的 Clay 细线，间距 12px；说明文字 Mulish 400 13px Moss。按钮：高度 50px，左右内边距 28px，Mulish 600 14px，字距 0.06em。主按钮：Clay 填充、Card 文字。次按钮：1px Fern 边框、Fern 文字、透明底（位于照片上时改为 1px Card 边框、Card 文字）。小号按钮高 38px，左右内边距 16px，12px 字号。输入框：高 50px，1px Rule 边框，Card 填充，16px Mulish，聚焦时边框变 Clay。全站统一焦点环：2px Clay 外轮廓，偏移 3px。"
radius: "卡片、照片、输入框、标签与弹窗统一 18px 圆角。仅等级胶囊、筛选标签、教师姓名缩写圆章和营业状态圆点使用 999px 全圆角。"
---

# 瑜伽馆网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖沙白** `#F5F1E8` — 两个页面的主背景色、输入框填充色。
- **贝壳米** `#EDE6D8` — 交替区块背景色（流派介绍、会员方案）、列表行与标签悬停填充、图片容器底色。
- **卡片白** `#FDFBF6` — 卡片表面（课程卡、教师卡、会员卡、预约弹窗）、浅色面板背景。
- **蕨青墨** `#2A352F` — 标题与正文文字、主线框按钮、图标颜色、弹窗边框。
- **苔藓绿** `#6E7F6A` — 辅助文字、图片说明、眉标、舒缓课程等级胶囊、营业中状态圆点。
- **陶土褐** `#AE7A64` — 唯一强调色：主按钮、价格、体验优惠边框与标题点缀、已选筛选标签、焦点环。
- **深陶褐** `#916152` — 主按钮悬停与按压态、2 级难度胶囊。
- **细线米** `#DCD3C2` — 1px 分隔细线、卡片边框、输入框边框、周课表日列分隔线。
- **夜墨绿** `#26302B` — 页脚背景、首屏遮罩底色、照片叠层遮罩（使用 rgba(38,48,43,x)）。

## 字体排版
- **展示字体：H1、H2、H3、课程名、老师姓名、大号价格、品牌文字标识** — Marcellus（OFL），字重 400。请自托管字体文件。
- **正文与界面：正文、眉标、按钮、导航、表单输入、课表时间、数字（时间与价格启用 font-variant-numeric tabular-nums）** — Mulish（OFL），字重 400/600/800。请自托管字体文件。

## 间距与圆角
- 间距：以 8px 为基础单位。主容器最大宽度 1160px，居中对齐，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列栅格，列间距 24px。区块上下内边距桌面端 104px、1024px 以下 80px、640px 以下 64px。字号层级：H1 clamp(42px, 6vw, 88px) Marcellus 400，行高 1.06，字距 0；H2 clamp(32px, 4vw, 54px) Marcellus 400，行高 1.1；H3 24px Marcellus 400，行高 1.25；导语 Mulish 400 18px / 1.7 Fern 85% 透明度；正文 Mulish 400 16px / 1.75（最大宽 64ch）；眉标 Mulish 800 12px 大写字母字距 0.18em Moss，前方配一条 24px × 1px 的 Clay 细线，间距 12px；说明文字 Mulish 400 13px Moss。按钮：高度 50px，左右内边距 28px，Mulish 600 14px，字距 0.06em。主按钮：Clay 填充、Card 文字。次按钮：1px Fern 边框、Fern 文字、透明底（位于照片上时改为 1px Card 边框、Card 文字）。小号按钮高 38px，左右内边距 16px，12px 字号。输入框：高 50px，1px Rule 边框，Card 填充，16px Mulish，聚焦时边框变 Clay。全站统一焦点环：2px Clay 外轮廓，偏移 3px。
- 圆角：卡片、照片、输入框、标签与弹窗统一 18px 圆角。仅等级胶囊、筛选标签、教师姓名缩写圆章和营业状态圆点使用 999px 全圆角。

## 动效语言
- 缓动曲线：--ease-out 为 cubic-bezier(0.22, 0.61, 0.36, 1)，用于入场显隐与弹窗；--ease-io 为 cubic-bezier(0.65, 0, 0.35, 1)，用于筛选切换与 FAQ 手风琴。整体缓慢平缓——不回弹、不突兀。
- 入场显现：被 <Reveal> 包裹的区块初始为 opacity 0、translateY(16px)，当进入视口 15% 时以 900ms --ease-out 过渡至静止状态（Motion whileInView，viewport once）。同级兄弟元素按 index 属性依次错峰 100ms。
- 首屏照片：页面加载时图片在 2600ms 内以 --ease-out 从 1.05 缩放到 1.0；向下滚动离开首屏时，图片沿纵向平移 0% 至 8% 高度（Motion useScroll，offset ['start start', 'end start']）。H1 两行文字在加载后 300ms 启动，从 translateY(24px) 与 opacity 0 依次错峰 160ms 上浮显现。
- 呼吸圆点：首屏主标题下方一枚 10px Clay 圆形，以 5000ms ease-in-out 循环在 1 到 1.5 倍间缩放（模拟吸气/呼气）；开启减少动效时定格为静态圆点。
- 课程卡片：悬停时上浮 4px 并在 300ms 内将边框柔和过渡为 Fern；点击打开 BookingModal。切换筛选条件时，卡片先淡出（透明度与 8px 纵向位移），再以 350ms --ease-io 重新错峰显现。
- 预约弹窗：Night 遮罩在 300ms 内淡入至 45% 透明度；Card 面板在 380ms 内以 --ease-out 上浮 24px 并淡入；关闭时在 260ms 内反向收起。确认页在面板内部交叉淡入，垫位编号在 600ms 内逐字打出。按 Escape 或点击遮罩均可关闭。
- FAQ 折叠面板：高度从 0 过渡至 auto、透明度从 0 到 1，耗时 340ms --ease-io；右侧 Plus 图标旋转 45 度变为叉号。
- 会员方案卡片：中间主推档位使用 1px Clay 描边并整体抬升 8px；悬停每张卡片时，单节折算价数字在 500ms 内滚动计数至对应单节实付价格。
- 顶部导航栏：位于首页照片首屏之上时初始透明并采用 Card 文字；向下滚动超过 40px 后，以 250ms 过渡为 94% 不透明度的 Sand 背景、backdrop-filter blur(10px)、Fern 文字及 1px Rule 底边。schedule.html 页面从顶部起即为实底状态。
- 文本链接：.link-draw 在悬停与 focus-visible 时，以 300ms --ease-out 从 0% 向 100% 宽度生长出一条 1px currentColor 下划线。
- prefers-reduced-motion: reduce — 禁用首屏缩放与视差、H1 上浮、呼吸圆点、数字滚动、逐字打出及筛选错峰动效（直接静止渲染），仅保留色彩与边框的悬停反馈。需在 index.css 中使用 @media 并在组件中结合 Motion 的 useReducedMotion。

## 视觉与图像风格
仅使用真实感摄影，氛围静谧通透，全部六张照片专为本模板制作且风格高度一致：柔和自然光、浅色原木、亚麻织物与绿植、安静的空教室与静物辅具、纪实编辑质感与细腻颗粒。两类照片严格区分、绝不混用：一类是空间与静物照片（首屏、三张流派卡、晚间烛光教室——不出现人物、手部或人脸）；另一类是教师肖像照（AI 生成的虚构人物，仅限肩部以上正面或微侧头肩肖像，自然光拍摄，绝非全身姿势、绝不手触辅具、不酷似任何真实人物，作为占位图方便场馆后续替换为真实团队照）。课表与课程中的老师标记绝不使用照片，统一使用代码绘制的姓名缩写圆形章。所有画面不得出现可读文字或品牌标志。所有照片均使用 object-fit cover 并套用「素材」指定的 object-position，统一 18px 圆角且无阴影；位于 Sand 背景上的照片加 1px Rule 描边。照片下方说明文字采用 Mulish 13px Moss。纯代码绘制元素包括：favicon、文字标识（纯字体）、等级胶囊、老师缩写圆章、呼吸圆点、分隔线及弹窗垫位确认卡。图标仅使用 lucide-react，统一描边宽度 1.5。

## 品牌语气
温暖、从容、具体，如同老师在门口迎接第一位新学员。句子简短，使用具体数字（分钟、价格、垫位数），不使用玄乎的养生黑话，不做任何医疗功效宣称，不使用感叹号。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/yoga-studio-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
