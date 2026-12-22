---
name: "动态字体作品集"
name_en: "Kinetic Typography Portfolio"
colors:
  ink: "#0B0B0C"
  ink_2: "#141416"
  paper: "#F2EFE8"
  paper_dim: "#A9A59C"
  line: "#2A2A2D"
  hot: "#FF4A1C"
  hot_deep: "#C7330F"
typography:
  display_name_project_titles_giant_headings_transition_word_uppercase_with_tracking_0_02em_and_line_height_0_82_rest_state_wght_800_wdth_100_animated_across_wght_100_900_and_wdth_50_150_through_css_variables: { family: "Anybody Variable (@fontsource-variable/anybody, wdth axis file)", weights: [100, 300, 500, 800, 900] }
  body_copy_and_paragraphs_at_17px_desktop_16px_mobile_line_height_1_55_max_width_60ch: { family: "Inter Variable (@fontsource-variable/inter)", weights: [400, 500, 600] }
  labels_indexes_01_08_meta_keys_nav_buttons_uppercase_12px_letter_spacing_0_08em: { family: "JetBrains Mono Variable (@fontsource-variable/jetbrains-mono)", weights: [400, 600] }
spacing: "桌面端采用 12 列网格，24px 列间距，40px 左右外边距（无最大宽度限制，巨型字体在边距内通栏铺满）；移动端 4 列，16px 列间距，16px 外边距。区块上下内边距为 clamp(96px, 14vw, 200px)。保留充裕留白，文本块置于 7–12 列或 2–7 列，绝不居中堆砌正文。每行列表以 1px #2A2A2D 细线分隔。"
radius: "全站圆角统一为 0：图片、卡片、按钮与筛选标签均为利落直角矩形；唯二圆形元素为旋转圆章与 8px 状态圆点。"
---

# 动态字体作品集 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **墨黑** `#0B0B0C` — 全部页面的背景底色
- **深墨** `#141416` — 抬升面板、作品卡片底色与移动端菜单遮罩
- **纸白** `#F2EFE8` — 主文字色与超大展示字体
- **柔灰纸** `#A9A59C` — 次级文本、等宽标签与元信息数值
- **细线** `#2A2A2D` — 列表行与网格单元格之间的 1px 极细分割线
- **炽橙** `#FF4A1C` — 全站唯一强调色：旋转徽章、跑马灯横幅、转场面板、悬停下划线、焦点环与激活态筛选标签
- **深炽橙** `#C7330F` — 炽橙按钮的按下/悬停态，以及代码绘制静帧中的阴影色调

## 字体排版
- **展示字体：姓名、作品标题、巨型标题与转场大字。大写、字距 -0.02em、行高 0.82，静止态 wght 800 / wdth 100，通过 CSS 变量在 wght 100–900 与 wdth 50–150 间动态演变** — Anybody Variable (@fontsource-variable/anybody, wdth axis file)（OFL），字重 100/300/500/800/900。请自托管字体文件。
- **正文与段落：桌面端 17px / 移动端 16px，行高 1.55，最大行宽 60ch** — Inter Variable (@fontsource-variable/inter)（OFL），字重 400/500/600。请自托管字体文件。
- **标签、序号（01–08）、元信息键名、导航与按钮：大写 12px，字距 0.08em** — JetBrains Mono Variable (@fontsource-variable/jetbrains-mono)（OFL），字重 400/600。请自托管字体文件。

## 间距与圆角
- 间距：桌面端采用 12 列网格，24px 列间距，40px 左右外边距（无最大宽度限制，巨型字体在边距内通栏铺满）；移动端 4 列，16px 列间距，16px 外边距。区块上下内边距为 clamp(96px, 14vw, 200px)。保留充裕留白，文本块置于 7–12 列或 2–7 列，绝不居中堆砌正文。每行列表以 1px #2A2A2D 细线分隔。
- 圆角：全站圆角统一为 0：图片、卡片、按钮与筛选标签均为利落直角矩形；唯二圆形元素为旋转圆章与 8px 状态圆点。

## 动效语言
- 默认缓动为入场 'expo.out'、转场 'power3.inOut'。时长：微交互 0.6s、显现 0.9s、转场 1.2s。
- 首屏分裂与重组：使用 ScrollTrigger 将首屏固定 180% 视口高度（scrub 0.8）。进度 0→0.5 时字符沿 x 移动 (index − center) × 6vw、沿 y 交替移动 ±18vh、旋转 ±8deg，偶数字符 --x 由 100 缩至 50、奇数拉至 150；进度 0.5→1 时全部归零复位且 --w 扫过 800→300→900，首行字内照片由 1.15 缩回 1。
- 开场宣言：每个词从 --w 200 与透明度 0.25 起步，随段落在视口 80% 至 30% 区间滚动逐词平滑过渡到 --w 700 与透明度 1。
- 作品列表行悬停（仅限指针设备）：移入时标题在 0.6s 内补间至 --w 900 / --x 120；移动中以 gsap.quickTo（0.4s）将指针横向位置线性映射为 --x 60→140；移出恢复 --w 300 / --x 70，其余行透明度降至 0.35。
- 光标预览浮卡：360×240 Canvas 卡片以 gsap.quickTo（0.5s，'power3'）跟随光标，以 clip-path inset(50% 50% 50% 50%) → inset(0) 在 0.5s 内展开，随横向速度倾斜 ±4deg，悬停切换行时即时更新静帧；触屏设备隐藏。
- 跑马灯横幅：两份副本由 GSAP 循环滚动（xPercent -50，linear，22s，repeat -1）；ScrollTrigger 滚动速度叠加 timeScale（上限 5）并映射 skewX（上限 ±12deg），0.8s 内缓回；向上滚动则反向。
- 案例全屏转场：点击项目链接后炽橙 #FF4A1C 面板在 0.5s 内向上擦拭覆盖，28vw 近黑标题在 1.1s 内横跨屏幕并同步演化 --w 100→900 与 --x 50→150；0.9s 时写入 sessionStorage 标记并跳转，case.html 加载后面板向上擦除退场并伴随标题字符升起。
- 下一个项目链接：巨型标题的 --x 依据指针距中心的距离在 60（≥600px）至 150（正上方）间由单监听器配合 quickTo 逐帧平滑变化。
- 滚动显现：图片以 clip-path inset(0 0 100% 0) → inset(0) 在 0.9s 内切入，等宽标签与段落淡入上移 24px（错峰 0.06s），在 'top 85%' 触发一次。
- 代码绘制静帧：由 IntersectionObserver 控制，仅在可见时以 requestAnimationFrame 缓慢推进（每帧 t +0.004）。
- prefers-reduced-motion: reduce：禁用 Lenis、固定滚动、联动擦洗、跑马灯、静帧动画、光标预览与转场遮罩；字母静止于 --w 800 / --x 100，作品标题停留在 --w 500，静帧绘制单帧画面，链接直接跳转。

## 视觉与图像风格
五张同组实拍风格的虚构设计师与工作室摄影图：幽暗混凝土工作室、暖钨丝光、一抹橙红实景辉光、深阴影与细腻胶片颗粒，为本模板专属生成。其余视觉全由代码绘制，每个项目均具备基于站内配色构建的专属 Canvas 静帧。照片统一施加 filter: contrast(1.05) saturate(0.9)，全页覆盖一层 opacity 0.06 的内联 feTurbulence SVG 噪点层。除少量 Lucide 箭头及菜单、关闭、复制、勾选图标外无多余图标。

## 品牌语气
自信、克制且精确。多用简短的陈述句与第一人称单数，杜绝空洞营销词。让字体负责发声，让文案保持冷静。演职表与数字具体可信，周期时长、团队规模与节展名称均为虚构。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/kinetic-typography-portfolio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
