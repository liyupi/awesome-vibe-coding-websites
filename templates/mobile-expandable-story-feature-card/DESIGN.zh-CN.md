---
name: "移动端可展开专题故事推荐卡片组件"
name_en: "Mobile Expandable Story Feature Card"
rounded: "full"
colors:
  frosted_daylight_stage: "#F5F7FA"
  pure_editorial_sheet: "#FFFFFF"
  frosted_spotlight_veil: "#F8FAFC"
  midnight_sapphire_canvas: "#0F1D3A"
  cobalt_glass_accent: "#2563EB"
  sky_prism_glow: "#38BDF8"
  warm_apricot_flare: "#FB923C"
  ink_slate_primary: "#0F172A"
  editorial_slate_muted: "#64748B"
typography:
  editorial_display_accent_pull_quote: { family: "Instrument Serif", weights: [400] }
  card_headlines_ui_controls_story_body: { family: "Plus Jakarta Sans Variable", weights: [500, 600, 700] }
  ratings_numerals_pill_progress_code_drawer: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "视口占满 100svh 并铺满纯色 #F5F7FA 画布，采用居中弹性布局与 12px 水平安全内边距（px-3），确保收起态 max-w-[366px] 卡片与展开态 max-w-[424px] 弹层在 390px 移动端下均严格 0px 水平溢出。收起态卡片高 468px，内设宽裕的 24px 排版留白与 80px 底部磨砂应用条。展开态弹层高度上限 max-h-[min(740px,calc(100svh-32px))]，内置顺滑滚动容器与 24px 阅读边距。"
radius: "收起态专题推荐卡 30px（rounded-[30px]），展开态专题弹层 24px（rounded-[24px]），原创矢量应用徽标 14px（rounded-[14px]），GET/OPEN 药丸 9999px，圆形关闭按钮 9999px，特性亮点子卡片 18px，右下角 Controls 与 Code 胶囊 9999px，可折叠面板 20px。"
---

# 移动端可展开专题故事推荐卡片组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **清透日光舞台** `#F5F7FA` — 铺满全视口的纯净零装饰浅色工作台画布底色
- **纯白专题弹层** `#FFFFFF` — 展开后可滚动专题文章表面与高对比度主视觉叠印文字色
- **磨砂聚焦微雾** `#F8FAFC` — 半透明底部应用聚焦条表面（rgba(255,255,255,0.84) + 24px 模糊）与亮点子卡片内嵌底色
- **午夜蓝宝石画布** `#0F1D3A` — 深邃的专题矢量主视觉基底，为纯白大字排版提供丰润对比
- **钴蓝玻璃强调** `#2563EB` — 核心交互 GET 药丸高亮、环形下载进度圈与光学主视觉高亮
- **天空棱镜辉光** `#38BDF8` — 原创主视觉 SVG 内的通透声波同心环与棱镜高光边线
- **暖杏日光晕** `#FB923C` — 与冷调钴蓝几何形成平衡的温暖编辑日光球体点缀
- **深岩板主墨色** `#0F172A` — 核心应用名、评分数字与展开后利落的专题正文标题色
- **编辑岩灰次文字** `#64748B` — 分类副标、指标子标签、次级正文与下拉提示文案色

## 字体排版
- **杂志展示点缀与引语** — Instrument Serif（OFL），字重 400。请自托管字体文件。
- **卡片主标题、界面控件与专题正文** — Plus Jakarta Sans Variable（OFL），字重 500/600/700。请自托管字体文件。
- **评分数字、药丸进度与代码抽屉** — JetBrains Mono（OFL），字重 500/600。请自托管字体文件。

## 间距与布局
- 间距系统：视口占满 100svh 并铺满纯色 #F5F7FA 画布，采用居中弹性布局与 12px 水平安全内边距（px-3），确保收起态 max-w-[366px] 卡片与展开态 max-w-[424px] 弹层在 390px 移动端下均严格 0px 水平溢出。收起态卡片高 468px，内设宽裕的 24px 排版留白与 80px 底部磨砂应用条。展开态弹层高度上限 max-h-[min(740px,calc(100svh-32px))]，内置顺滑滚动容器与 24px 阅读边距。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创代码绘制的几何矢量专题主视觉（午夜蓝宝石渐变基底、通透天蓝同心声波弧、暖杏色日光辉斑、磨砂斜向光学棱镜切片与圆角方形几何应用徽标）。零照片、零远程资源、零虚假手机边框。

## 形状与圆角
- 圆角规范：收起态专题推荐卡 30px（rounded-[30px]），展开态专题弹层 24px（rounded-[24px]），原创矢量应用徽标 14px（rounded-[14px]），GET/OPEN 药丸 9999px，圆形关闭按钮 9999px，特性亮点子卡片 18px，右下角 Controls 与 Code 胶囊 9999px，可折叠面板 20px。（规范档位：`full`）

## 动效语言
- 按压触感阻尼：按下收起态卡片在 140ms ease-out 内轻柔压缩至 scale 0.972，松手即顺势展开。
- 共享元素弹簧变形：点击卡片在 420ms cubic-bezier(0.22, 1, 0.36, 1) 内平滑过渡宽高、圆角（30px -> 24px）与主视觉比例，并以 90ms 错落淡入专题正文。
- 下拉橡皮筋关闭：从展开态顶部向下拖拽平滑缩放弹层（1 -> 0.88）并拉出阈值指示（96px），越过阈值松手弹回收起态卡片。
- GET -> 进度环 -> OPEN 药丸变形：点击 GET 收拢为 34px 圆形 SVG 环形进度圈并在 1100ms 内完成 0% -> 100% 扫描，随后弹出 OPEN 药丸。
- 环境矢量棱镜漂移：主视觉 SVG 内部呈现轻柔 12s 呼吸径向光晕与声波圆环微闪。
- 在 prefers-reduced-motion: reduce 模式下，弹簧展开、棱镜漂移与下拉缩放优雅降级为利落的即时状态切换。

## 品牌语气
清透日光下的杂志编辑克制感、浓郁几何光学玻璃层次、顺滑细腻的消费级触感工艺。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/mobile-expandable-story-feature-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
