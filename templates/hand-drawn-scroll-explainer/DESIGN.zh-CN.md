---
name: "手绘滚动讲解"
name_en: "Hand-Drawn Scroll Explainer"
colors:
  paper: "#F6F0E2"
  card: "#FFFDF6"
  paper_shade: "#ECE3CF"
  rule_blue: "rgba(116,160,200,0.20)"
  margin_red: "rgba(214,104,104,0.38)"
  ink: "#1E1B18"
  ink_soft: "#5A534A"
  tape: "rgba(255,232,160,0.72)"
  sun_yellow: "#FFD84D"
  leaf_green: "#8BD96B"
  water_blue: "#74C7F2"
  air_lilac: "#C3A8F5"
  sugar_orange: "#FFB35C"
  breath_mint: "#7FE0C8"
typography:
  display_h1_scene_titles_recap_title_button_labels: { family: "Caveat Brush", weights: [400] }
  handwriting_speech_bubbles_svg_labels_kickers_progress_numbers_scroll_cue: { family: "Patrick Hand", weights: [400] }
  text_intro_lede_scene_notes_cheat_sheet_footer: { family: "Atkinson Hyperlegible", weights: [400, 700] }
spacing: "8px 基准单位。内容容器最大宽 1240px，居中，左右内边距桌面端 48px / 移动端 20px。桌面端场景 12 列网格，列距 32px。字阶：H1 clamp(56px, 8vw, 120px) 行高 0.95；场景标题 clamp(40px, 5vw, 72px) 行高 1；眉标 20px；气泡 22px 桌面端 / 18px 移动端，行高 1.25；说明 18px / 16px，行高 1.5，最大宽 34ch；SVG 标注在 600×600 viewBox 中为 24 用户单位。"
radius: "无规整几何圆角。手绘元素（按钮、进度胶囊）使用不规则圆角 255px 15px 225px 15px / 15px 225px 15px 255px。画板为微倾直角纸卡。对白气泡为 SVG 路径而非 CSS 盒子。"
---

# 手绘滚动讲解 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纸张米白** `#F6F0E2` — 页面背景色
- **索引卡白** `#FFFDF6` — 索引卡画板、对白气泡底色、移动端进度胶囊底色
- **纸张阴影** `#ECE3CF` — 卡片投影色调、页脚背景带、速记清单序号圆底
- **蓝横线** `rgba(116,160,200,0.20)` — 贯穿全页、每 32px 一道的水平笔记本横线
- **红边线** `rgba(214,104,104,0.38)` — 单条垂直红边线，桌面端 left:72px / 移动端 18px
- **墨迹黑** `#1E1B18` — 所有描边、标题、正文与按钮边框
- **柔墨灰** `#5A534A` — 眉标、说明文字、标注文字与浅色进度虚线（30% 透明度）
- **胶带黄** `rgba(255,232,160,0.72)` — 贴在卡片四角的半透明和纸胶带条
- **阳光黄** `#FFD84D` — 场景 1 强调色、主按钮填充、首屏荧光笔色
- **嫩叶绿** `#8BD96B` — 场景 2 强调色、首屏「（纯手绘版）」荧光笔色
- **清水蓝** `#74C7F2` — 场景 3 强调色
- **空气丁香紫** `#C3A8F5` — 场景 4 强调色
- **糖果橙** `#FFB35C` — 场景 5 强调色
- **呼吸薄荷绿** `#7FE0C8` — 场景 6 强调色

## 字体排版
- **展示字体：H1、场景标题、总览标题、按钮文案** — Caveat Brush（OFL），字重 400。请自托管字体文件。
- **手写字体：对白气泡、SVG 标注、眉标、进度数字、滚动提示** — Patrick Hand（OFL），字重 400。请自托管字体文件。
- **正文字体：首屏导语、场景说明、速记清单、页脚** — Atkinson Hyperlegible（OFL），字重 400/700。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。内容容器最大宽 1240px，居中，左右内边距桌面端 48px / 移动端 20px。桌面端场景 12 列网格，列距 32px。字阶：H1 clamp(56px, 8vw, 120px) 行高 0.95；场景标题 clamp(40px, 5vw, 72px) 行高 1；眉标 20px；气泡 22px 桌面端 / 18px 移动端，行高 1.25；说明 18px / 16px，行高 1.5，最大宽 34ch；SVG 标注在 600×600 viewBox 中为 24 用户单位。
- 圆角：无规整几何圆角。手绘元素（按钮、进度胶囊）使用不规则圆角 255px 15px 225px 15px / 15px 225px 15px 255px。画板为微倾直角纸卡。对白气泡为 SVG 路径而非 CSS 盒子。

## 动效语言
- 线条描绘：所有墨迹路径通过 stroke-dashoffset 从全长减至 0，在钉屏场景内由 ScrollTrigger（scrub: 0.6）驱动，scrub 期间使用 ease 'none'。
- 钉屏场景：每个场景桌面端钉住 end '+=150%'，移动端 '+=110%'，绑定总时长为 1 的 gsap.timeline。
- 马克笔抖动：绘图 SVG 应用滤镜 url(#wobble-0)（feTurbulence turbulence baseFrequency 0.03 numOctaves 2 seed 1 + feDisplacementMap scale 3），并准备 #wobble-1（seed 2）与 #wobble-2（seed 3）使激活场景每 140 ms 在 0→1→2 间循环，实现手绘抖动（line boil）。
- 荧光笔涂色：宽 22、透明度 0.85、mix-blend-mode multiply 的折线路径裁切至涂鸦填充区，置于墨线下方并以 dashoffset 画出。
- 对白气泡：先绘制 SVG 气泡框，再将文字拆成逐字 span，通过错峰 scrub 补间以 opacity 0→1 与 y 4px→0 逐字显现。
- 讲解员：手臂路径以相同 'M x y Q cx cy x y' 结构在 0.08 时间轴内通过 attr:{ d } 平滑变形；静息身体 y ±2px 轻晃（1.6 s sine.inOut）；每 3.8 s 眨眼一次（scaleY 1→0.1→1，120 ms）；首屏挥手姿态手臂 ±12° 摆动三次。
- 标题荧光笔划过：标题背后旋转 -1.5deg 的强调色块在场景起点沿左侧原点从 scaleX 0 展开至 1。
- 按钮：悬停旋转 -1deg 并位移 (-2px, -2px)，4px 4px 0 墨影扩至 6px 6px；按下位移 (2px, 2px) 阴影缩为 2px（150 ms ease-out）；悬停时 350 ms 绘出外围手绘椭圆。
- 总览页顶部达视口 70% 时单次播放 2.4 s 时间轴：先绘主流程线，再按每枚 0.25 s 绘出六枚涂鸦，弹出箭头与方程式字符，讲解员欢呼连跳 y -12px 两次。
- prefers-reduced-motion: reduce → 关闭钉屏、scrub、线条抖动、呼吸、眨眼与逐字显现，全部线条完整绘制（dashoffset 0），气泡直显全文，区块按 120px 间距常规流排布，进度轨迹仍更新当前序号。

## 视觉与图像风格
纯代码马克笔风格内联 SVG：圆头端点与圆角连接，600×600 viewBox 内墨线宽 3.5（细节 2.5），fill none，手绘不规则贝塞尔路径（不用 <circle>，改用 ±3 单位抖动的四段三次曲线）。每幕单一荧光笔强调色。纯 CSS 笔记本纸纹：每 32px 重复横线、红边线及固定全屏 feTurbulence fractalNoise（baseFrequency 0.9, numOctaves 3，0.35 透明度，multiply）颗粒层。讲解员为带三撇呆毛的原创极简火柴人。

## 品牌语气
温暖、俏皮、平易近人，就像一位友善的哥哥姐姐在笔记本上边画边讲。句子简短，每幕一句轻松小幽默，除非旁有标注解释，否则不抛晦涩术语。若任意变量不同于默认值，请按新值重写全部标题、说明、气泡、标注与总览句并保留在 src/content.ts 中。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/hand-drawn-scroll-explainer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
