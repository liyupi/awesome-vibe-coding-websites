---
name: "编辑杂志排版工作室"
name_en: "Editorial Magazine Layout Studio"
colors:
  light_table_linen: "#E9E5DC"
  archival_paper: "#FAF8F3"
  press_carbon_ink: "#151514"
  swiss_vermilion: "#C83E2B"
  cyan_registration_guide: "#2563EB"
  stone_rule: "#D4CEC2"
typography:
  editorial_cover_headlines_drop_caps_pull_quotes: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  swiss_grotesque_subheads_decks_workbench_ui_captions: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  folio_numbers_pica_mm_margins_cpl_measure_ink_coverage: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "均衡的 1440x900 编辑灯箱工作台：52px 顶部指令栏、左侧 200px 跨页装订缩略图侧栏（跨页 01–06 + 新增/复制）、中央宽敞的双页摊开杂志跨页画布（配锐利套准裁切标记与底部悬浮网格/缩放栏）、右侧 310px 内容/网格/排版检查器与排版遥测面板。移动端（390x844）顶部为可交互单页/跨页滑动画布，下方为整洁的跨页选择器与排版/文案编辑标签页。"
radius: "印厂级锐利几何：杂志纸张边缘 0px–2px、工作台控件 6px、网格叠加开关胶囊 999px。"
---

# 编辑杂志排版工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **灯箱亚麻** `#E9E5DC` — 环绕摊开杂志跨页的工作台灯箱桌面背景
- **典藏棉纸** `#FAF8F3` — 默认清脆棉质跨页纸面底色
- **印务炭黑** `#151514` — 主衬线展示字体、正文排印与裁切套准标记
- **瑞士朱砂** `#C83E2B` — 编辑页码点缀、首字下沉、引文装饰线与激活态控件
- **青色套准线** `#2563EB` — 可切换的基线网格与分栏辅助细线
- **石纹细线** `#D4CEC2` — 1px 工作台面板边框与跨页分割线

## 字体排版
- **杂志封面大标题、首字下沉与引文** — Cormorant Garamond（OFL），字重 400/500/600/700。请自托管字体文件。
- **瑞士无衬线小标题、导语、工作台界面与图注** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **页码、派卡/毫米边距、每行字符数（CPL）测算与油墨覆盖率 %** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：均衡的 1440x900 编辑灯箱工作台：52px 顶部指令栏、左侧 200px 跨页装订缩略图侧栏（跨页 01–06 + 新增/复制）、中央宽敞的双页摊开杂志跨页画布（配锐利套准裁切标记与底部悬浮网格/缩放栏）、右侧 310px 内容/网格/排版检查器与排版遥测面板。移动端（390x844）顶部为可交互单页/跨页滑动画布，下方为整洁的跨页选择器与排版/文案编辑标签页。
- 圆角：印厂级锐利几何：杂志纸张边缘 0px–2px、工作台控件 6px、网格叠加开关胶囊 999px。

## 动效语言
- 在 6 个跨页之间切换时呈现干脆利落的编辑跨页交错滑动效果（prefers-reduced-motion 下即时切换）。
- 切换纸张材质或分栏数量时，实现实时分栏重排、基线对齐与程序化半调图版自动换色。
- 左侧装订栏中的跨页缩略图在悬停时呈现微妙抬升质感。

## 视觉与图像风格
100% 定制程序化编辑印刷图版（半调阴影构图、建筑立面图、几何瑞士平面图形），全部由 Canvas2D/SVG 绘制。

## 品牌语气
巴塞尔/苏黎世印刷专刊的典雅质感、外科手术般的排版精度、克制而富有触感的纸墨美学。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/editorial-magazine-layout-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
