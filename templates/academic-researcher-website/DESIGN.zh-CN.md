---
name: "学术研究者网站"
name_en: "Academic Researcher Website"
colors:
  paper: "#FAFAF7"
  navy: "#1C2B4A"
  navytint: "#EEF1F7"
  burgundy: "#8C1C3E"
  ink: "#1F2430"
  muted: "#5C6472"
  rule: "#D9D9D2"
typography:
  display_and_body_headings_publication_titles_prose: { family: "Newsreader Variable", weights: [400, 600] }
  ui_navigation_buttons_filters: { family: "Libre Franklin Variable", weights: [400, 500] }
  mono_authors_venues_years_course_codes_bibtex: { family: "IBM Plex Mono", weights: [400, 500] }
spacing: "内容容器 max-w-[1080px] px-6；列表行 py-4 搭配 1px rule 分隔线；区块内边距 py-16；以 8px 为基础节奏。"
radius: "利落直角：卡片、照片、按钮与输入框均为 0px 圆角。"
---

# 学术研究者网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纸白** `#FAFAF7` — 页面底色
- **学院藏青** `#1C2B4A` — 学院深蓝：标题、链接、侧栏色带、白字主按钮
- **浅蓝底** `#EEF1F7` — 浅蓝面板与悬停行高亮
- **酒红** `#8C1C3E` — 酒红强调色：研究兴趣芯片、激活态筛选器、复制 BibTeX 按钮、图表点缀
- **墨灰** `#1F2430` — 正文文字
- **静灰** `#5C6472` — 次要文字与元信息
- **细线** `#D9D9D2` — 列表项之间的分隔线

## 字体排版
- **展示体与正文 / 标题、论文题名、长文** — Newsreader Variable（OFL），字重 400/600。请自托管字体文件。
- **界面字体 / 导航、按钮、筛选器** — Libre Franklin Variable（OFL），字重 400/500。请自托管字体文件。
- **等宽字体 / 作者、发表载体、年份、课程代码、BibTeX** — IBM Plex Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：内容容器 max-w-[1080px] px-6；列表行 py-4 搭配 1px rule 分隔线；区块内边距 py-16；以 8px 为基础节奏。
- 圆角：利落直角：卡片、照片、按钮与输入框均为 0px 圆角。

## 动效语言
- 论文筛选：移出项在 150ms 内淡出，进入项在 200ms 内淡入；结果计数立即更新。
- 复制 BibTeX 后显示 2 秒内联「已复制」提示；摘要面板在 200ms 内下滑展开。
- 幻灯片浏览器：页面间 250ms 交叉淡入淡出；支持 ArrowLeft 与 ArrowRight 方向键切换。
- 首页滚动显现：区块在 350ms 内上浮 12px 淡入，仅触发一次；内容默认可见。
- prefers-reduced-motion：所有状态切换均即时完成。

## 视觉与图像风格
一张教授职业肖像、四张实验室成员肖像以及一张从背后拍摄的实验室工作场景照：均为虚构人物，暖中性背景，柔和窗光。研究项目插图为藏青、酒红与浅蓝配色的内联 SVG。绝不使用任何大学校徽、校印、教学楼照片或 Logo。

## 品牌语气
克制而准确，如同一篇出色的学术摘要：平实陈述研究问题、方法与发现，绝无浮夸辞藻。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/academic-researcher-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
