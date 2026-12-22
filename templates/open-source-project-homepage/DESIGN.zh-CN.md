---
name: "开源项目主页"
name_en: "Open Source Project Homepage"
colors:
  paper: "#FAF8F2"
  wash: "#F1EEE4"
  card: "#FFFFFF"
  ink: "#1F2421"
  slate_green: "#5D6B60"
  rule: "#E2DDD0"
  term_green: "#2F9E44"
  term_green_deep: "#237A34"
  amber_dot: "#D9822B"
typography:
  code_names_counters_install_line_eyebrows_uppercase_letterspaced_the_wordmark: { family: "JetBrains Mono", weights: [400, 700] }
  prose_pitch_feature_lines_sponsor_copy_changelog_bodies: { family: "Overpass", weights: [400, 600] }
spacing: "8px 基准单位。容器最大宽度 1080px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 88px、1024px 以下 68px、640px 以下 52px——呈现技术文档密度，而非夸张的营销留白。字阶：H1 clamp(40px, 6vw, 72px) JetBrains Mono 700、行高 1.05、字距 -0.02em；H2 clamp(26px, 3.4vw, 40px) JetBrains Mono 700；H3 18px JetBrains Mono 700；定位语 Overpass 400 18px / 1.65 墨炭 90%；正文 Overpass 400 15.5px / 1.7（最大行宽 62ch）；眉标 JetBrains Mono 400 11px 大写、字距 0.2em 石板绿灰；说明文字 JetBrains Mono 400 12px 石板绿灰；代码 13.5px / 1.7 JetBrains Mono。按钮：高 44px、左右内边距 20px，JetBrains Mono 700 13px；主按钮墨炭底配纸白字，次按钮 1px 墨炭 25% 边框配墨炭字。全站焦点环：2px 终端绿外轮廓加 3px 偏移。"
radius: "卡片、代码面板、按钮、标签与安装命令条均使用 8px 圆角。仅标签切换器、计数器徽章与头像圆形使用 999px。"
---

# 开源项目主页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纸白** `#FAF8F2` — 全站页面背景底色。
- **浅米洗色** `#F1EEE4` — 交替区块底色（特性、更新日志）、标签与悬停填充。
- **卡片白** `#FFFFFF` — 代码面板、文档卡片、赞助卡片与安装命令条。
- **墨炭** `#1F2421` — 主标题、正文、表格文字、图标色与代码普通词法色。
- **石板绿灰** `#5D6B60` — 次要文字、说明、眉标与模拟文档元信息。
- **细线米灰** `#E2DDD0` — 1px 细线、卡片边框、代码面板窗口栏线条与分隔线。
- **终端绿** `#2F9E44` — 唯一主强调色：命令行提示符、已复制状态、关键字词法、计数器、焦点环与头像悬停圆环。
- **深终端绿** `#237A34` — 卡片白底上的关键字词法、链接悬停态以及 'v2' 更新日志圆点。
- **琥珀点缀** `#D9822B` — 克制的第二点缀色：字符串词法、更新日志次版本圆点与赞助等级徽章。

## 字体排版
- **代码、名称、计数器、安装命令、大写宽字距眉标与文字标志** — JetBrains Mono（OFL），字重 400/700。请自托管字体文件。
- **叙述文案：定位语、特性说明、赞助文案、更新日志正文** — Overpass（OFL），字重 400/600。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准单位。容器最大宽度 1080px 居中，左右内边距桌面端 48px、平板 32px、640px 以下 20px。12 列网格，列间距 24px。区块上下内边距桌面端 88px、1024px 以下 68px、640px 以下 52px——呈现技术文档密度，而非夸张的营销留白。字阶：H1 clamp(40px, 6vw, 72px) JetBrains Mono 700、行高 1.05、字距 -0.02em；H2 clamp(26px, 3.4vw, 40px) JetBrains Mono 700；H3 18px JetBrains Mono 700；定位语 Overpass 400 18px / 1.65 墨炭 90%；正文 Overpass 400 15.5px / 1.7（最大行宽 62ch）；眉标 JetBrains Mono 400 11px 大写、字距 0.2em 石板绿灰；说明文字 JetBrains Mono 400 12px 石板绿灰；代码 13.5px / 1.7 JetBrains Mono。按钮：高 44px、左右内边距 20px，JetBrains Mono 700 13px；主按钮墨炭底配纸白字，次按钮 1px 墨炭 25% 边框配墨炭字。全站焦点环：2px 终端绿外轮廓加 3px 偏移。
- 圆角：卡片、代码面板、按钮、标签与安装命令条均使用 8px 圆角。仅标签切换器、计数器徽章与头像圆形使用 999px。

## 动效语言
- 缓动曲线：--ease-out cubic-bezier(0.22, 0.61, 0.36, 1) 用于入场显现与标签切换；--ease-io cubic-bezier(0.65, 0, 0.35, 1) 用于更新日志手风琴。利落如终端响应：干脆落位，不拖泥带水。
- 显现：包裹在 <Reveal> 中的区块初始为 opacity 0、translateY(10px)，进入视口 15% 时以 450ms --ease-out 落位（Motion whileInView，viewport once）。同级元素错峰 50ms。
- 安装命令条：加载时提示符（'$'）先行键入，随后命令文本在 200ms 内淡入；复制按钮标签在 1400ms 内切换为终端绿色的「已复制 ✓」。
- 代码面板标签：JS/TS 切换时底部终端绿下划线平滑滑动（Motion layoutId）；代码区内容以 8px 水平交叉淡入（220ms --ease-io）；输出注释行（// → FigleafResult）每次切换后逐字符键入一次（500ms，开启减弱动效时关闭）。
- 特性卡片：悬停上移 2px 且图标描边重绘一次（stroke-dashoffset，每次悬停触发一次）。
- 计数器：每个数字在进入视野时递增计数一次（600ms），启用 tabular-nums；「（示例）」标注永不动画。
- 头像：字母缩写圆环在悬停时获得 2px 终端绿边框并放大至 1.06，同时淡入姓名气泡提示；整排头像按每个 40ms 错峰入场。
- 更新日志手风琴：高度由 0 过渡至 auto、透明度 0 到 1，耗时 240ms --ease-io；Plus 图标旋转 45 度变成 X；展开时版本号圆点填充为终端绿。
- 文档卡片：模拟目录当前高亮行左侧带一条终端绿竖线，以 6s 缓慢间隔在各行间循环滑动（悬停及减弱动效时暂停）——让页面透出持续维护的活气。
- 链接：.link-draw 在悬停及 focus-visible 时用 220ms 延展出 1px 终端绿下划线。
- prefers-reduced-motion: reduce —— 关闭打字机、数字计数（直接显示终值）、目录循环滑动与错峰显现，保留颜色与边框悬停态。在 index.css 中使用 CSS @media 并在组件中配合 Motion 的 useReducedMotion。

## 视觉与图像风格
无照片、无图库素材、无外部图片——代码面板本身就是首屏视觉焦点。窗口栏（三枚圆点、标题栏）、安装提示符、字母缩写圆形头像、徽章、赞助等级、模拟文档目录与社区图标全部采用 SVG/CSS 绘制。社区链接使用手绘通用几何图形（仓库盒、聊天气泡、议题圆环）——绝不使用真实平台标志。图标仅限 lucide-react，描边宽度 2。

## 品牌语气
像一份自信而略带冷幽默的 README：简短陈述句、直白交代真实取舍、零营销形容词，顺手开一个语义化版本（semver）的玩笑。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/open-source-project-homepage · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
