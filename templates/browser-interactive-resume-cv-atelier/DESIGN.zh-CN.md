---
name: "瑞士编辑风交互简历与 ATS 排版工坊"
name_en: "Swiss Editorial Resume Atelier"
rounded: "full"
colors:
  warm_archival_paper: "#F3EFE6"
  drafting_table_mat: "#E5DDD0"
  gallery_sheet_white: "#FFFFFF"
  elevated_card_ivory: "#FAF7F1"
  letterpress_ink: "#181614"
  graphite_muted: "#59524A"
  hairline_warm_stone: "#D4CBB9"
  swiss_vermilion: "#C83E2B"
  archival_cobalt: "#1F4B99"
  botanical_emerald: "#1D6B4B"
  ochre_warning: "#B4650E"
typography:
  studio_ui_swiss_grid_template: { family: "Inter", weights: [400, 500, 600, 700] }
  warm_editorial_executive_display_headings: { family: "Fraunces", weights: [500, 600, 700] }
  executive_serif_body_text: { family: "Newsreader", weights: [400, 500, 600] }
  modern_tech_display_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  ats_telemetry_sheet_dimensions_and_modern_tech_tags: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "严谨的 4px 编辑网格：56px 顶部吸顶指令栏，1440px 桌面端配备 468px 独立滚动左侧工作台（内部 16px 栏距与 12px 卡片内边距），右侧自适应制图舞台保留 32px 外边距并真实按比例渲染 A4（794x1123px）与 US Letter（816x1056px）纸张容器。"
radius: "克制的编辑几何圆角：纸张与瑞士徽章 2px，按钮与输入框 6px，编辑手风琴面板 10px，ATS 状态胶囊与关键词标签 999px。"
---

# 瑞士编辑风交互简历与 ATS 排版工坊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖调典藏纸** `#F3EFE6` — 左侧编辑工作台与顶部指令栏主背景面
- **制图桌垫暖灰** `#E5DDD0` — 右侧纸张预览舞台底色，叠加 24px 建筑点阵网格衬托白纸
- **画廊纯白纸** `#FFFFFF` — 实时简历纸张画布与纯净打印输出纸面
- **象牙浮雕卡片** `#FAF7F1` — 编辑手风琴卡片、表单输入框与 ATS 评分模块底色
- **活版印刷黑墨** `#181614` — 主标题、核心正文与高对比度阅读文字
- **石墨次墨** `#59524A` — 辅助标签、任期元数据、提示说明与柔和界面图标
- **暖石细分割线** `#D4CBB9` — 1px 编辑风描边、瑞士网格分隔线与输入框边框
- **瑞士朱红** `#C83E2B` — 标志性编辑强调色（[PRIMARY_ACCENT]）：打印/PDF 主按钮、激活模板框与瑞士网格规则线
- **典藏钴蓝** `#1F4B99` — 首屏第二主强调色：实时 ATS 评分胶囊、径向圆环弧线、区块选中高亮与现代科技模板强调色
- **植物翠绿** `#1D6B4B` — 已匹配 ATS 关键词胶囊、强动词勾选与单页最佳适配状态
- **赭石警示** `#B4650E` — 弱动词改写提示徽章、缺失关键词胶囊与分页溢出预警

## 字体排版
- **工作台界面与瑞士网格模板** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **暖调编辑与高管衬线展示标题** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **高管衬线正文排版** — Newsreader（OFL），字重 400/500/600。请自托管字体文件。
- **现代科技模板展示标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **ATS 遥测读数、纸张尺寸与现代科技技能标签** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：严谨的 4px 编辑网格：56px 顶部吸顶指令栏，1440px 桌面端配备 468px 独立滚动左侧工作台（内部 16px 栏距与 12px 卡片内边距），右侧自适应制图舞台保留 32px 外边距并真实按比例渲染 A4（794x1123px）与 US Letter（816x1056px）纸张容器。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：纯排版与建筑线框视觉体系，无需照片或外部图片。视觉张力来自实时呈现的博物馆级白纸简历、模板画廊内 4 枚内联 SVG 建筑缩略线框、定制 SVG 径向 ATS 遥测环、细腻暖纸点阵与噪点制图桌垫、Lucide 线性图标以及可选的瑞士几何首字母方章。

## 形状与圆角
- 圆角规范：克制的编辑几何圆角：纸张与瑞士徽章 2px，按钮与输入框 6px，编辑手风琴面板 10px，ATS 状态胶囊与关键词标签 999px。（规范档位：`full`）

## 动效语言
- 模板色块切换、纸张比例变形与区块拖拽排序采用 180ms cubic-bezier(0.2, 0.8, 0.2, 1) 阻尼触感过渡
- 编辑要点或一键替换弱动词时，ATS 径向评分环以 320ms ease-out 平滑插值 SVG stroke-dashoffset 弧长
- 从编辑器或画布双向点击模块时，对应纸张区块外圈浮现持续 900ms 的 1px 钴蓝聚焦脉冲环
- 所有过渡动效在 prefers-reduced-motion: reduce 下均优雅降级为干脆的即时状态

## 品牌语气
克制、冷静、严谨、富有触感与匠心——融合瑞士国际主义排版的清晰网格与典藏暖纸的温润质感，摒弃空洞营销口号。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/browser-interactive-resume-cv-atelier · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
