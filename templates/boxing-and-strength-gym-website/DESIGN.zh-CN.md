---
name: "拳击与力量健身房网站"
name_en: "Boxing and Strength Gym Website"
colors:
  ink: "#0C0C0B"
  coal: "#151513"
  concrete: "#232320"
  slab: "#36352F"
  dust: "#8E8B82"
  chalk: "#EDEAE3"
  signal: "#FF4F1F"
  signal_deep: "#D63A0F"
typography:
  display_h1_h2_h3_wordmark_prices_counters_monograms_session_times_class_names_on_cards_family_anton_always_uppercase: { family: "Anton", weights: [400] }
  text_body_nav_buttons_chips_form_fields_faq_quotes_family_archivo_variable_buttons_and_chips_use_weight_600_700_with_uppercase_and_0_06em_tracking: { family: "Archivo", weights: [400, 500, 600, 700] }
  mono_eyebrows_section_indexes_stat_labels_spots_and_capacity_labels_per_class_math_references_hours_table_family_jetbrains_mono_uppercase_letter_spacing_0_1em: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "8px 基准网格单位。容器最大宽度 1360px 居中，左右内边距桌面端 40px、平板 24px、640px 以下 20px。12 列网格，间距 24px。区块上下内边距桌面端 128px，768px 以下 88px。首页每个区块统一采用 SectionHead：通栏 1px 石板灰横线，下方 20px 为等宽序号（'01'，JetBrains Mono 500 13px，信号橙）、紧邻等宽标签（'课程体系'，13px，字距 0.16em，70% 粉笔白）及可选的右对齐等宽计数；H2 顶部外边距 40px。字号梯度：H1 Anton clamp(76px, 13.5vw, 212px) 行高 0.86；H2 Anton clamp(52px, 7.4vw, 120px) 行高 0.9，每个 H2 均为两行且第二行为信号橙；H3 Anton 40px 行高 1；正文 Archivo 400 17px/1.6（768px 以下 16px），最大宽度 62ch；导语 Archivo 400 20px/1.5 85% 粉笔白。按钮：高 54px、左右内边距 26px、Archivo 700 14px 大写、字距 0.08em；主按钮为信号橙底焦墨黑字，悬停变深信号橙并位移 translate(-2px, -2px) 且附加硬边粉笔白阴影 box-shadow 4px 4px 0 #EDEAE3，按下时阴影与位移复位；次按钮为 1.5px 粉笔白边框、粉笔白字，悬停变粉笔白底焦墨黑字。全站焦点环统一为 2px 信号橙描边、偏移 3px。"
radius: "全站严格直角（0）：卡片、照片、按钮、胶囊、输入框、抽屉与票据均无圆角。仅有的圆形元素为脉动状态圆点与地图定位光环。"
---

# 拳击与力量健身房网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **焦墨黑** `#0C0C0B` — 页面底色、滚动后的导航栏底色、抽屉与表单卡片背景、信号橙表面上的文字颜色。
- **煤灰黑** `#151513` — 交替区块背景（跑马灯、定价、到访区块、馆规）、卡片背景、输入框底色及已满员课程底色。
- **混凝土灰** `#232320` — 抬升面板底色：今日开课条、体验课区块、课表课程格子、字母徽章块与街区地图块。
- **石板灰** `#36352F` — 所有 1px 边框与分割线、空强度格、容量条轨道及虚线空单元格。
- **灰尘灰** `#8E8B82` — 弱化文字：辅助标签、图注、课表格子中的教练姓名、小字说明及「已满」状态。
- **粉笔白** `#EDEAE3` — 主文字与大标题；正文采用 80% 透明度的粉笔白。
- **信号橙** `#FF4F1F` — 全站唯一强调色（血橙）：主按钮、激活胶囊与标签页、双行标题的第二行、强度条、警示胶带斜纹、错误提示、焦点环及今日标记。
- **深信号橙** `#D63A0F` — 信号橙按钮与胶囊的悬停及按压状态。

## 字体排版
- **展示字体：H1、H2、H3、字标、价格、计数器、字母徽章、课程时间、卡片课程名（'Anton' 字体，英文始终大写）。** — Anton（OFL），字重 400。请自托管字体文件。
- **正文字体：正文、导航、按钮、胶囊、表单输入框、FAQ、感言（'Archivo Variable' 字体；按钮与胶囊字重 600–700，大写且字距 0.06em）。** — Archivo（OFL），字重 400/500/600/700。请自托管字体文件。
- **等宽字体：眉标、区块序号、数据标签、余位与满员标签、单课折算价格、预约编号、营业时间表（'JetBrains Mono' 字体，大写，字距 0.1em）。** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准网格单位。容器最大宽度 1360px 居中，左右内边距桌面端 40px、平板 24px、640px 以下 20px。12 列网格，间距 24px。区块上下内边距桌面端 128px，768px 以下 88px。首页每个区块统一采用 SectionHead：通栏 1px 石板灰横线，下方 20px 为等宽序号（'01'，JetBrains Mono 500 13px，信号橙）、紧邻等宽标签（'课程体系'，13px，字距 0.16em，70% 粉笔白）及可选的右对齐等宽计数；H2 顶部外边距 40px。字号梯度：H1 Anton clamp(76px, 13.5vw, 212px) 行高 0.86；H2 Anton clamp(52px, 7.4vw, 120px) 行高 0.9，每个 H2 均为两行且第二行为信号橙；H3 Anton 40px 行高 1；正文 Archivo 400 17px/1.6（768px 以下 16px），最大宽度 62ch；导语 Archivo 400 20px/1.5 85% 粉笔白。按钮：高 54px、左右内边距 26px、Archivo 700 14px 大写、字距 0.08em；主按钮为信号橙底焦墨黑字，悬停变深信号橙并位移 translate(-2px, -2px) 且附加硬边粉笔白阴影 box-shadow 4px 4px 0 #EDEAE3，按下时阴影与位移复位；次按钮为 1.5px 粉笔白边框、粉笔白字，悬停变粉笔白底焦墨黑字。全站焦点环统一为 2px 信号橙描边、偏移 3px。
- 圆角：全站严格直角（0）：卡片、照片、按钮、胶囊、输入框、抽屉与票据均无圆角。仅有的圆形元素为脉动状态圆点与地图定位光环。

## 动效语言
- 缓动函数：--ease-cut cubic-bezier(0.7, 0, 0.2, 1) 用于遮罩、擦拭与数值切换（利落干脆）；--ease-out cubic-bezier(0.2, 0.7, 0.2, 1) 用于照片缩放。
- 标题行遮罩（Mask.tsx）：H1 与 H2 在 content.ts 中以行数组存储；每行置于 overflow-hidden 区块内，当标题 30% 进入视口时，内部 span 以 80ms 错峰在 700ms --ease-cut 内由 translateY(110%) 上升至 0（Motion whileInView，仅一次）。
- 硬切显现（.reveal-cut / Reveal.tsx）：区块初始为 clip-path inset(0 0 100% 0) 与 translateY(24px)，15% 进入视口时在 560ms --ease-cut 内切显至 inset(0) 与 0，仅一次；列表项按索引错峰。
- 警示条擦入：每条 Tape 分隔带在进入视口时自左向右擦拭显现（clip-path inset(0 100% 0 0) → inset(0)，600ms --ease-cut）。
- 数字滚动计数（useCountUp，requestAnimationFrame）：首屏统计与训练成果的数字部分在 40% 进入视口时于 1200ms 内按 easeOutExpo 从 0 跳增至目标值（仅一次）；千位分隔符与后缀（'%'、'+'）保持不动，使用 tabular-nums 防止宽度抖动。
- 跑马灯：38s 匀速 translateX(0 → -50%) 无限循环，悬停暂停。
- 照片悬停：在 overflow-hidden 画框内 500ms --ease-out 缩放 1 → 1.05。首屏照片加载时从 1.08 缓缩至 1。
- 定价数值滚动切换、详情抽屉弹簧滑入、标签页滑动与票据掉落动画严格按各自区块描述实现。
- prefers-reduced-motion: reduce — 关闭遮罩、切显、擦拭、视差、照片缩放、跑马灯、脉动及计数滚动（直接显示终值）；抽屉与菜单改为 120ms 直接淡入淡出；关闭平滑滚动。保留颜色悬停变化。

## 视觉与图像风格
仅使用真实摄影，绝不用插画：六张专为本模板拍摄制作的照片（挂满重沙袋的仓库拳馆地面、拳台一角、缠护手带、摆动的重沙袋、配镁粉的壶铃、木凳上的拳套与跳绳），外加两张公有领域 / CC0 实景照片（复古黑色拳击手套、盘绕的粗战绳）。绝不出现人脸，除手部与前臂外不出现人物，绝无装备品牌商标。每张照片通过 DuoPhoto.tsx 统一进行双色调处理：容器底色 #0C0C0B；img 应用 filter grayscale(1) contrast(1.3) brightness(0.78)；::before 叠层背景 #FF4F1F、mix-blend-mode color、opacity 0.22（在中灰调注入信号橙色偏）；再叠一层 .grain 胶片颗粒：内联 SVG data-URI 使用 feTurbulence（type fractalNoise、baseFrequency 0.85、numOctaves 3、stitchTiles stitch），220px 平铺、mix-blend-mode overlay、opacity 0.22、pointer-events none。全站统一 object-fit cover。教练仅以排版字母徽章呈现。其余视觉元素全部用代码绘制：警示胶带斜纹（repeating-linear-gradient -45deg 信号橙/焦墨黑 16px）、票据缺口、强度条、CSS ✕ 分隔符、街区地图与 favicon。图标仅用 lucide-react，stroke-width 2，尺寸 14–20px。

## 品牌语气
硬核外表下藏着简短、直接而温暖的口吻，宛如一位靠谱的教练：全大写祈使句标题、平实干脆的正文短句、实在的具体数字（时间、价格、公斤数、满员人数），不用浮夸广告词、不搞格斗叫嚣、不用感叹号，绝不嘲笑新手。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/boxing-and-strength-gym-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
