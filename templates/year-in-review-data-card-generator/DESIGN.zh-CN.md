---
name: "年度回顾数据卡片生成器"
name_en: "Year In Review Data Card Generator"
colors:
  studio_slate_desk: "#111318"
  inspector_surface: "#191C24"
  riso_warm_cream_default_poster: "#FBF5E6"
  riso_vermilion: "#E84A27"
  riso_cobalt: "#1D4ED8"
  acid_lime_export_ready: "#22C55E"
  ink_charcoal: "#141519"
  workspace_hairline: "#272B36"
typography:
  poster_hero_display_numerals_edition_title_and_story_headlines: { family: "Syne", weights: [700, 800] }
  editor_controls_highlight_wins_and_story_narrative: { family: "Inter", weights: [400, 500, 600] }
  monthly_cadence_labels_export_resolution_1080_1440_streaks_and_handles: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "1440×900 桌面端采用利落工坊外壳：52px 顶栏（品牌、模式切换「3:4 海报 | 5 卡故事」、预设切换、薄荷绿「1080×1440 就绪」胶囊、朱红主按钮「导出 2x PNG」）、360px 可滚动左侧编辑栏，及居中大预览舞台（3:4 海报高度 >= 680px）。390×844 移动端采用紧凑单行顶栏 + 首屏全宽海报舞台（>= 440px 高）及单行底部标签页（「预设」、「数据」、「主题」、「故事」）。"
radius: "利落具触感的工坊几何：海报预览框与编辑卡片 12px，主题色卡与输入框 8px，技能标签与预设胶囊 999px。"
---

# 年度回顾数据卡片生成器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工坊石板桌 Studio Slate Desk** `#111318` — 利落的中性深色工作台底板，衬托多彩海报跃然屏上
- **检视器面板 Inspector Surface** `#191C24` — 左侧编辑栏与顶部工具栏表面底色
- **孔版暖米纸（默认海报） Riso Warm Cream** `#FBF5E6` — 默认海报画布——温暖的编辑印刷纸感，避免千篇一律的暗紫色
- **孔版朱红 Riso Vermilion** `#E84A27` — 默认海报主展示高亮色、柱状图峰值与印章点缀
- **孔版钴蓝 Riso Cobalt** `#1D4ED8` — 默认海报次级数据可视化色、环形进度弧与技能标签
- **酸性青柠（导出就绪） Acid Lime** `#22C55E` — 实时「2x PNG 就绪」状态胶囊、导出确认提示条与连胜徽章
- **炭墨黑 Ink Charcoal** `#141519` — 高对比度海报排版文字与新粗野主义轮廓线
- **工作台细线 Workspace Hairline** `#272B36` — 1px 中性工坊分割边框

## 字体排版
- **海报头条展示数字、版本标题与故事卡片标题** — Syne（OFL），字重 700/800。请自托管字体文件。
- **编辑器控件、高光成就与故事正文叙述** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **月度节奏标签、导出分辨率（1080×1440）、连胜天数与账号标识** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：1440×900 桌面端采用利落工坊外壳：52px 顶栏（品牌、模式切换「3:4 海报 | 5 卡故事」、预设切换、薄荷绿「1080×1440 就绪」胶囊、朱红主按钮「导出 2x PNG」）、360px 可滚动左侧编辑栏，及居中大预览舞台（3:4 海报高度 >= 680px）。390×844 移动端采用紧凑单行顶栏 + 首屏全宽海报舞台（>= 440px 高）及单行底部标签页（「预设」、「数据」、「主题」、「故事」）。
- 圆角：利落具触感的工坊几何：海报预览框与编辑卡片 12px，主题色卡与输入框 8px，技能标签与预设胶囊 999px。

## 动效语言
- 5 卡故事画册模式下，顶部进度条平滑填充并伴随卡片切页过渡（prefers-reduced-motion 下为干脆的手动点击切换）。
- 在开发者 / 创始人 / 创作者预设之间切换时，SVG 柱状图与环形进度弧实时平滑过渡。

## 视觉与图像风格
纯程序化平面海报艺术，SVG 渲染并由原生 Canvas 镜像导出：孔版印刷网点半色调边角装饰、12 个月发布节奏柱状图、环形深度专注进度弧、超大字号排版数据、清晰框线技能与工具印章胶囊，以及标志性高光成就横幅卡片——零大片留白空洞！

## 品牌语气
俏皮又不失艺术指导质感，富有明快的平面印刷活力与扎实的触感控件体验。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/year-in-review-data-card-generator · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
