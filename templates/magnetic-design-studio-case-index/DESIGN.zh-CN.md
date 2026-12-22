---
name: "磁吸设计工作室案例索引"
name_en: "Magnetic Design Studio Case Index"
colors:
  gallery_stone: "#F3F0EA"
  warm_alabaster: "#FAF8F4"
  espresso_ink: "#151412"
  muted_umber: "#5C574F"
  editorial_vermilion: "#D9381E"
  archive_cobalt: "#1D3557"
  hairline_stone: "#DDD6CA"
typography:
  display_headings_case_titles: { family: "Instrument Serif", weights: [400] }
  body_interface_ui: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  project_indices_years_specs: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "顶栏、首屏、索引表、实践宣言与估算器共享完全对齐的 1280px 最大宽度容器；桌面端区块间距舒朗（80–112px），辅以利落的 1px 水平细线。"
radius: "利落的画廊画框（摄影图与建筑感卡片采用 2px–4px 微圆角），全圆角 999px 胶囊仅限用于磁吸分类筛选器与状态徽章。"
---

# 磁吸设计工作室案例索引 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **画廊暖石 Gallery Stone** `#F3F0EA` — 主画布背景色
- **温润雪花石 Warm Alabaster** `#FAF8F4` — 抬升表面与抽屉卡片背景
- **浓缩墨褐 Espresso Ink** `#151412` — 主标题、边框与激活态胶囊
- **静谧棕灰 Muted Umber** `#5C574F` — 次级文案与索引元信息（WCAG AA >= 4.5:1）
- **编辑朱红 Editorial Vermilion** `#D9381E` — 标志性状态信号点、磁吸强调色与实时排期标识
- **档案钴蓝 Archive Cobalt** `#1D3557` — 次级编辑强调色，用于技术编号与估算器高亮
- **细线暖灰 Hairline Stone** `#DDD6CA` — 利落的 1px 瑞士网格分隔线

## 字体排版
- **展示标题与案例名称** — Instrument Serif（OFL），字重 400。请自托管字体文件。
- **正文与界面交互** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **项目编号、规格与技术指标** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：顶栏、首屏、索引表、实践宣言与估算器共享完全对齐的 1280px 最大宽度容器；桌面端区块间距舒朗（80–112px），辅以利落的 1px 水平细线。
- 圆角：利落的画廊画框（摄影图与建筑感卡片采用 2px–4px 微圆角），全圆角 999px 胶囊仅限用于磁吸分类筛选器与状态徽章。

## 动效语言
- 磁吸按钮与筛选胶囊在指针偏移 12px 范围内产生吸附跟随，松离后以 cubic-bezier(0.22, 1, 0.36, 1) 弹性回位。
- 桌面端悬停案例索引行时，悬浮摄影预览卡通过阻尼弹簧插值跟随光标移动，并在每行专属摄影图间清晰交叉淡化切换。
- 杂志式案例详情抽屉平滑自右侧滑出并伴随背景压暗，支持键盘 Escape 关闭及 Left/Right 方向键在案例间切换。
- 所有动效均尊重 prefers-reduced-motion：开启减弱动效时切换为即时利落过渡，并改为静态行内缩略图。

## 视觉与图像风格
六张同属一套统一美术指导拍摄的中画幅北窗自然光杂志摄影（1 张首屏静物 + 5 张分别对应建筑、声学硬件、触感包装、画廊家具与手工织物的专属案例画面），严格 1:1 映射，相邻位置绝不重复。

## 品牌语气
克制、建筑感、自信，具备博物馆画册般的精准分寸，杜绝广告代理商式的浮夸热词。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/magnetic-design-studio-case-index · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
