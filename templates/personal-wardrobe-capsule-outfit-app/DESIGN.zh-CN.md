---
name: "个人极简胶囊衣橱穿搭应用"
name_en: "Personal Wardrobe Capsule Outfit App"
rounded: "full"
colors:
  travertine_paper: "#F4EFE6"
  alabaster_linen: "#FCF9F4"
  warm_stone_sand: "#E8E0D2"
  atelier_charcoal_ink: "#1C1917"
  taupe_slate: "#625A51"
  deep_oxblood_burgundy: "#6E232B"
  burnished_cognac: "#A45B2A"
  olive_tailoring_moss: "#4A5D4E"
  slate_merino_navy: "#28394B"
typography:
  editorial_display_titles_view_headings_lookbook_edition_names_and_drawer_titles: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  ui_navigation_garment_metadata_filter_pills_descriptions_and_form_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  cost_per_wear_figures_wear_counts_harmony_scores_swatch_hex_codes_and_packing_ratios_tabular_nums: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "8px 编辑基准网格。桌面端左侧导航栏宽 248px（768–1199px 平板端折叠为 84px 紧凑图标栏）；主工作区桌面端内边距 28px–36px，移动端左右内边距 16px 并为固定底部标签栏预留 84px 底部空间。配 1px `#D8CEBC` 利落分割线与 18px–24px 舒展卡片内边距。"
radius: "克制剪裁美学：编辑摄影画框与核心工坊卡片 20px，单品卡片与抽屉 14px，品类筛选、色卡胶囊与主操作按钮 9999px 全圆角，输入框与 ROI 进度轨 10px。"
---

# 个人极简胶囊衣橱穿搭应用 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **洞石暖纸** `#F4EFE6` — 全视口温润编辑纸面主背景，与洞石影棚平拍摄影无缝衔接
- **雪花亚麻** `#FCF9F4` — 单品卡片、造型画布、导航侧栏、抽屉与移动端底部标签栏的抬升表面
- **暖石砂米** `#E8E0D2` — 单品线条廓形底框、筛选槽、滑块底轨与 1px 建筑发丝边框（#D8CEBC）
- **工坊墨炭** `#1C1917` — Cormorant Garamond 主标题、单品名称与高对比度正文文字（在洞石暖纸上达 WCAG AAA 级）
- **灰褐石板** `#625A51` — 面料成分标注、工坊名、指标说明与未选中导航图标
- **深酒红勃艮第** `#6E232B` — 首屏第一强编辑主色：主操作按钮、激活导航指示、画册辑录徽标与核心行动胶囊
- **抛光干邑棕** `#A45B2A` — 首屏第二强视觉色：色彩和谐度弧形仪表、ROI 榜首高亮、皮具色调与穿着计数徽章
- **剪裁橄榄苔** `#4A5D4E` — 最佳和谐度指示、打包勾选完成标记与达标 ROI 状态标签
- **石板美利奴藏青** `#28394B` — 次级数据条形图配色与冷季服饰标签强调色

## 字体排版
- **编辑感展示标题、视图主标、画册专辑名与抽屉标题** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **界面导航、单品信息、筛选胶囊、说明文字与表单控件** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **单次穿着成本数值、穿着次数、和谐度评分、色块 HEX 码与打包占比（tabular-nums）** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：8px 编辑基准网格。桌面端左侧导航栏宽 248px（768–1199px 平板端折叠为 84px 紧凑图标栏）；主工作区桌面端内边距 28px–36px，移动端左右内边距 16px 并为固定底部标签栏预留 84px 底部空间。配 1px `#D8CEBC` 利落分割线与 18px–24px 舒展卡片内边距。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：三张同场影棚俯拍极简服装平拍 WebP 照片，均摄于暖浅洞石台面与柔和北窗自然光下（flatlay-outerwear-look.webp、flatlay-linen-capsule.webp、flatlay-travel-edit.webp——零文字、零 Logo、零人物），搭配按每件单品真实 HEX 色块动态染色的原创细线技术服装廓形 SVG 与 1.5px 描边 Lucide 图标。

## 形状与圆角
- 圆角规范：克制剪裁美学：编辑摄影画框与核心工坊卡片 20px，单品卡片与抽屉 14px，品类筛选、色卡胶囊与主操作按钮 9999px 全圆角，输入框与 ROI 进度轨 10px。（规范档位：`full`）

## 动效语言
- 单品卡片悬停微抬升、底部抽屉展开与导航胶囊切换采用利落剪裁缓动曲线（cubic-bezier(0.22, 1, 0.36, 1)，240ms）。
- 三槽位造型画册切换单品时呈现 180ms 顺滑淡换与实时 SVG 色彩和谐度弧线平滑扫动。
- 点击 `+1 穿着` 胶囊时提供微脉冲触感反馈，并即刻平滑刷新单次穿着成本数字与 ROI 进度条。
- 全局遵循 prefers-reduced-motion：减弱动效模式下将过渡与弧线动画替换为干脆利落的即时状态切换。

## 品牌语气
静奢、建筑秩序感、杂志编辑感、温润且克制——仿佛印制在哑光洞石暖纸上的哥本哈根剪裁造型册，配以精致的服装工艺标注。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/personal-wardrobe-capsule-outfit-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
