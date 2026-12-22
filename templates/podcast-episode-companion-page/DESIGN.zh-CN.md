---
name: "播客单集导读页"
name_en: "Podcast Episode Companion Page"
colors:
  paper: "#F4EEE2"
  paper_deep: "#EAE1CF"
  print: "#FBF7EE"
  ink: "#1F2430"
  graphite: "#4A5160"
  pencil: "#8A8F98"
  rule: "#D9CEBA"
  lake_indigo: "#2F4B6E"
  glacier: "#9DB7C9"
  ochre: "#C8963E"
  rust: "#B5523B"
  moss: "#6F7F5A"
typography:
  display_hero_headline_chapter_titles_numerals_pull_quotes_lesson_statements: { family: "Fraunces Variable", weights: [400, 500, 600, 700] }
  text_body_copy_deks_captions_rail_titles: { family: "Source Serif 4 Variable", weights: [400, 600] }
  mono_kickers_timestamps_buttons_chart_axes_credits: { family: "IBM Plex Mono", weights: [400, 500] }
  hand_chart_annotations_and_margin_scribbles_only: { family: "Caveat Variable", weights: [500, 600] }
spacing: "8px 基准网格。页面容器最大宽度 1280px，左右内边距 40px（768px 以下 24px）。正文排布宽度 680px；宽幅插图与图表宽度 880px。桌面端区块间距 128px，移动端 88px；桌面端章节开篇上内边距 160px。正文 Source Serif 19px/1.7（移动端 17px/1.65），段间距 24px。"
radius: "贴近纸质印刷品，整体方正克制：照片卡片、启示卡与面板 2px；按钮与提示框 6px；仅「速览/精读」胶囊切换器、章节胶囊与笔记计数角标使用 999px 全圆角。"
---

# 播客单集导读页 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖纸白** `#F4EEE2` — 页面主背景，叠覆微弱纸纹肌理
- **深纸米** `#EAE1CF` — 总结回顾带、笔记抽屉、顶栏背景（94% 不透明度）、单集地图面板
- **相纸白** `#FBF7EE` — 历史照片相框白边、启示卡片、图表提示框、下期预告卡
- **浓墨蓝黑** `#1F2430` — 标题、主文字、激活态、主按钮填充
- **石墨灰** `#4A5160` — 正文段落与章节导语
- **铅笔灰** `#8A8F98` — 图注、坐标轴标签、未激活目录项、鸣谢出处行
- **细线卡其** `#D9CEBA` — 1px 发丝分割线、边框、图表网格线
- **湖靛蓝** `#2F4B6E` — 主强调色：链接、阅读进度条、主折线、第 5 章主题色
- **冰川蓝** `#9DB7C9` — 水彩晕染、图表面积填充（35% 不透明度）、第 1 章主题色
- **赭石黄** `#C8963E` — 启示编号与书签填充、胶带条（28% 不透明度）、笔记计数角标、第 2 章主题色
- **铁锈红** `#B5523B` — 警示与竞品：1890 年价位线、人造冰成本线、关于亏损的手写批注、第 4 章主题色
- **苔藓绿** `#6F7F5A` — 第 3 章主题色及水彩晕染；绝不用于正文文字

## 字体排版
- **展示字体 — 首屏主标题、章节标题、巨型编号、引文、启示论断** — Fraunces Variable（OFL），字重 400/500/600/700。请自托管字体文件。
- **正文字体 — 正文、章节导语、图注、侧栏标题** — Source Serif 4 Variable（OFL），字重 400/600。请自托管字体文件。
- **等宽字体 — 眉标、时间戳、按钮、图表坐标轴、鸣谢文字** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。
- **手写字体 — 仅用于图表批注与页边涂鸦** — Caveat Variable（OFL），字重 500/600。请自托管字体文件。

## 间距与圆角
- 间距：8px 基准网格。页面容器最大宽度 1280px，左右内边距 40px（768px 以下 24px）。正文排布宽度 680px；宽幅插图与图表宽度 880px。桌面端区块间距 128px，移动端 88px；桌面端章节开篇上内边距 160px。正文 Source Serif 19px/1.7（移动端 17px/1.65），段间距 24px。
- 圆角：贴近纸质印刷品，整体方正克制：照片卡片、启示卡与面板 2px；按钮与提示框 6px；仅「速览/精读」胶囊切换器、章节胶囊与笔记计数角标使用 999px 全圆角。

## 动效语言
- 入场浮现：文字块、老照片、启示卡与图表进入视口 30% 时淡入并上浮 16px，耗时 600ms，缓动 [0.22, 1, 0.36, 1]，仅触发一次；列表错峰 80ms。
- 水彩晕开：每个 Blot 进入视口时由 scale 0.85 → 1 并从 0 淡入至设定透明度，耗时 900ms，仅一次。
- 图表绘制（进入视口 40% 时触发一次）：折线 pathLength 0 → 1 耗时 1.4s ease-in-out；柱状与方格单元自基线生长 700ms 错峰 60ms；Caveat 手写批注与箭头随后登场（箭头 500ms、文字 300ms）。
- 画作视差（仅 ≥1024px）：章节水彩画随视口滚动通过 useScroll + useTransform 从 translateY(24px) 移至 translateY(-24px)。
- 阅读进度条：顶栏底边 2px 湖靛蓝细条，scaleX 经 useSpring（stiffness 120, damping 30）绑定页面滚动进度。
- 档案照片常态交替倾斜 rotate(-1.5deg) 或 rotate(1.2deg)，悬停时 250ms 内摆正至 0deg、上浮 translateY(-4px) 并加深投影。
- 切换当前章节时，顶栏章节标题与侧栏时间戳 200ms 交叉淡入淡出（透明度 + 6px 纵向位移）。
- 笔记抽屉自右侧滑入（x 100% → 0），耗时 320ms ease-out 覆于 30% Ink 遮罩上；移动端为底部抽屉自 y 100% 升起；收藏时角标弹跳 scale 1 → 1.25 → 1（300ms）。
- prefers-reduced-motion：关闭入场浮现、水彩晕开、视差与路径绘制；图表直接完整呈现；抽屉无滑动直接显示。

## 视觉与图像风格
三层视觉媒介且绝不在同一画框混杂：(1) 六幅水彩画（首屏 + 五章）以 mix-blend-mode: multiply 融入暖纸底色，并配径向渐变羽化边缘遮罩；(2) 四张公有领域档案照片装裱为剪贴簿相片（Print 色 10px 边框配 36px 底部留白、复古怀旧滤镜、顶角两段 ±6° 锯齿赭石黄胶带与柔和投影）；(3) 代码绘制的水彩晕斑（Blot 组件）垫于编号、引文、主标题与图表后。整页背景叠加 5% 不透明度、240px 平铺的 SVG feTurbulence 纸纹肌理。

## 品牌语气
温润、好奇而克制精准，宛如一篇上乘的杂志特稿。善用具体数字、年份与人名；多用短平陈述句；杜绝煽情热词、感叹号与 emoji。

---
灵感来源：Illustrated interactive companion to a long podcast episode (Claude artifact showcase)（作者 @bcherny） — https://claude.ai/artifact/RdE6uE7WozcP2MLfx3BDky
— VibeFather 原创提示词 · https://vibefather.ai/t/podcast-episode-companion-page · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
