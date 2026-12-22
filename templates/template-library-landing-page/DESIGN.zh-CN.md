---
name: "模板库落地页"
name_en: "Template Library Landing Page"
colors:
  ink: "#0a0b0a"
  panel: "#111311"
  raised: "#171a17"
  line: "#232723"
  line_strong: "#2f342f"
  bone: "#ecefe8"
  ash: "#9aa197"
  smoke: "#6b7268"
  acid: "#c6f432"
  acid_dim: "#9fc426"
  aurora_green: "rgba(104,150,102,0.22)"
  aurora_teal: "rgba(47,111,106,0.20)"
  aurora_amber: "rgba(170,126,52,0.12)"
  syntax_teal: "#7fb8a8"
  syntax_sand: "#d8c08a"
typography:
  display_h1_h2_card_titles_type_list_names_footer_giant_wordmark: { family: "Bricolage Grotesque Variable (@fontsource-variable/bricolage-grotesque)", weights: [500, 600, 700] }
  text_body_nav_buttons_faq: { family: "Inter Variable (@fontsource-variable/inter)", weights: [400, 500, 600] }
  mono_eyebrow_step_labels_tags_counts_url_pills_code_panel_meter_numbers: { family: "JetBrains Mono Variable (@fontsource-variable/jetbrains-mono)", weights: [400, 500] }
spacing: "8px 基础单位。容器最大宽度 1240px、居中、水平内边距 24px（640px 以下 20px）。区块纵向内边距桌面 128px、移动 88px。区块头部块：等宽标签 → 16px → H2 → 16px → 17px 暖灰导语（最大宽 620px）→ 48px → 正文内容。字阶：H1 72px/1.02、字重 600、字距 -0.03em（640px 以下 44px）；H2 48px/1.05、字重 600、-0.025em（移动 34px）；卡片标题 18px/1.3、字重 600；正文 17px/1.6；首屏副标 19px/1.55；等宽标签 12px 大写、字距 0.08em。网格间距：演示墙 16px，模板目录 20px。"
radius: "浏览器框架卡与目录卡 10px；代码面板与 Pro 面板 14px；按钮 8px；标签、眉标与 URL 胶囊 999px；微型网站内部图形 2–4px。除胶囊外无大于 14px 的圆角。"
---

# 模板库落地页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深墨 Ink** `#0a0b0a` — 页面背景；青柠按钮上的文字色
- **面板 Panel** `#111311` — 区块面板、代码面板主体、卡片主体、眉标胶囊
- **浮层 Raised** `#171a17` — 悬停背景、浏览器窗口顶栏、激活标签页
- **细线 Line** `#232723` — 全局 1px 极细边框与分割线
- **强线 Line Strong** `#2f342f` — 按钮描边、类输入框边框、浏览器三圆点、进度槽边框
- **骨白 Bone** `#ecefe8` — 主文字与标题
- **暖灰 Ash** `#9aa197` — 正文与次要文字
- **烟灰 Smoke** `#6b7268` — 等宽标签、辅助注脚、代码注释、URL 胶囊
- **酸青柠 Acid** `#c6f432` — 唯一强调色：主 CTA 填充、步骤大数字、进度条填充、光标、勾选图标、悬停描边（55% 不透明度）；绝不用于大面积铺底或正文文字
- **暗青柠 Acid Dim** `#9fc426` — 主 CTA 悬停填充色
- **极光绿 Aurora Green** `rgba(104,150,102,0.22)` — 仅首屏左上径向辉光
- **极光青 Aurora Teal** `rgba(47,111,106,0.20)` — 仅首屏右上径向辉光
- **极光琥珀 Aurora Amber** `rgba(170,126,52,0.12)` — 仅首屏中央径向辉光
- **语法青 Syntax Teal** `#7fb8a8` — 代码键名与命令行参数
- **语法沙 Syntax Sand** `#d8c08a` — 代码字符串

## 字体排版
- **展示字体：H1、H2、卡片标题、类型列表名、页脚巨型字标** — Bricolage Grotesque Variable (@fontsource-variable/bricolage-grotesque)（OFL），字重 500/600/700。请自托管字体文件。
- **正文字体：正文、导航、按钮、FAQ** — Inter Variable (@fontsource-variable/inter)（OFL），字重 400/500/600。请自托管字体文件。
- **等宽字体：眉标、步骤标签、分类标签、计数、URL 胶囊、代码面板、席位数字** — JetBrains Mono Variable (@fontsource-variable/jetbrains-mono)（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：8px 基础单位。容器最大宽度 1240px、居中、水平内边距 24px（640px 以下 20px）。区块纵向内边距桌面 128px、移动 88px。区块头部块：等宽标签 → 16px → H2 → 16px → 17px 暖灰导语（最大宽 620px）→ 48px → 正文内容。字阶：H1 72px/1.02、字重 600、字距 -0.03em（640px 以下 44px）；H2 48px/1.05、字重 600、-0.025em（移动 34px）；卡片标题 18px/1.3、字重 600；正文 17px/1.6；首屏副标 19px/1.55；等宽标签 12px 大写、字距 0.08em。网格间距：演示墙 16px，模板目录 20px。
- 圆角：浏览器框架卡与目录卡 10px；代码面板与 Pro 面板 14px；按钮 8px；标签、眉标与 URL 胶囊 999px；微型网站内部图形 2–4px。除胶囊外无大于 14px 的圆角。

## 动效语言
- 首屏跑马灯：演示墙每一行均为 Flex 轨道，内置两份重复卡片列表；每张卡片 margin-right: 16px，经 translateX(0 → -50%) 无缝循环。A、C 行向左移动，B、D 行向右移动（animation-direction: reverse）。周期分别为 A 64s、B 76s、C 58s、D 70s，linear 无限循环；悬停某行时设为 animation-play-state: paused。
- 首屏极光：三枚绝对定位 60vw 圆盘，使用 radial-gradient(closest-side, color, transparent) 加 filter: blur(80px)，以 24s ease-in-out infinite alternate 缓慢漂移（位移 ±4% 并缩放 1 → 1.08），延迟错开为 0s、-8s、-16s。
- 眉标酸青柠圆点在 2.4s 内做 1 → 0.35 → 1 透明度呼吸脉动。
- 区块显现：Motion whileInView，initial: {opacity:0, y:16}、animate: {opacity:1, y:0}，时长 0.5s，缓动 [0.22,1,0.36,1]，viewport: {once:true, margin:'-80px'}，子项交错 0.06s。
- 目录卡与演示卡悬停：200ms 内 translateY(-2px) 且边框转为 rgba(198,244,50,0.55)。筛选切换采用 Motion AnimatePresence 搭配 layout：卡片在 0.25s 内淡入并由 scale 0.98 → 1。
- 类型列表行悬停（仅桌面端 ≥1024px）：底色变 Raised，ArrowUpRight 图标右移 6px 并转 Acid，下方缩略图带在 300ms 内从 height 0 展开至 76px。
- 代码面板：末行尾部附加 8×16px 酸青柠方块光标，以 1.1s steps(1) 闪烁；复制图标在 Copy → Check 之间切换维持 1.6s。
- Pro 席位条：滚入视口时在 1.2s ease-out 内从 0 填充至已领百分比宽度。
- FAQ：答案借助 Motion 在 0.3s 内自动高度展开，展开时 Plus 图标旋转 45°。
- 顶栏：当 scrollY > 8 时，200ms 内由透明过渡为 rgba(10,11,10,0.78) 配 backdrop-filter: blur(10px) 与底部 1px Line 边框。
- prefers-reduced-motion: reduce 下停止跑马灯（animation: none，静态展示首份卡片并允许轨道 overflow-x: auto）、停止极光漂移、眉标脉动与光标闪烁（光标常亮），通过 useReducedMotion 令 Motion 显现瞬时完成，进度条直接显示终态宽度。

## 视觉与图像风格
全站不使用任何照片或位图。全部视觉由代码生成：(1) CSS 径向渐变绘制的首屏极光；(2) 首屏上的微弱 64px 极细网格，由两条 rgba(236,239,232,0.035) 1px 线性渐变构成并配 radial-gradient(ellipse at 50% 20%, black, transparent 70%) 遮罩；(3) 十二套原创微型网站，每个皆为以百分比定位 div 与内联 SVG 绘制的 React 组件，可无损缩放至任意卡片尺寸。微型网站各自采用低饱和调色板（奶油、陶土、橄榄、青绿、沙色、铁锈、芥末、炭黑），绝不使用酸青柠，也绝不出现蓝紫或紫粉渐变；除浏览器顶栏 URL 胶囊外不含可读文字，也不含 Logo、人物或角色。

## 品牌语气
精准、克制、讲究工艺。使用简短陈述句与具象名词，禁用夸张热词（不得出现「颠覆性」「超级赋能」「释放潜能」等）与注水文案。每个标题直指该区块所承载的内容。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/template-library-landing-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
