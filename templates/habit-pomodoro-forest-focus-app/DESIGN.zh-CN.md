---
name: "习惯番茄钟植物专注应用"
name_en: "Habit Pomodoro Botanical Focus App"
rounded: "full"
colors:
  warm_rag_paper: "#F5EFE4"
  sunlit_linen: "#FCF8F0"
  herbarium_sand: "#E8DEC9"
  deep_conservatory_ink: "#16261E"
  moss_slate: "#4A5E53"
  botanical_emerald: "#1B5E42"
  kiln_terracotta: "#C85A32"
  sunbeam_amber: "#D99B2B"
  dew_glass_teal: "#3D7E8A"
typography:
  display_headings_species_titles_and_conservatory_mottos: { family: "Fraunces", weights: [500, 600, 700] }
  body_copy_navigation_tabs_buttons_tags_and_field_journal_notes: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  countdown_digits_circular_dial_markers_streak_counts_and_duration_readouts_tabular_nums: { family: "JetBrains Mono", weights: [500, 600] }
spacing: "8px 基准网格。桌面端左侧导航栏宽 240px（768–1199px 平板端折叠为 80px 图标栏）；主工作区在桌面端保持 24px–32px 舒展内边距，移动端左右内边距 16px 并为固定底部标签栏预留 84px 底部安全间距。卡片内边距 20px–24px，网格间距 16px–20px。"
radius: "温润建筑触感体系：主温室拱门舞台与核心卡片 24px，次级控制卡片与抽屉 18px，品种选择器、专注标签胶囊、音效开关与主操作按钮 9999px 全圆角胶囊，连胜格与输入框 12px。"
---

# 习惯番茄钟植物专注应用 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖棉手工纸** `#F5EFE4` — 全视口主背景画布，叠加细腻的 SVG 纸张肌理噪点
- **晨光亚麻白** `#FCF8F0` — 温室主舞台、触感卡片、抽屉面板与底部标签栏的抬升表面
- **标本暖砂色** `#E8DEC9` — 次级凹槽底衬、圆形刻度盘轨道、分段控制器与细腻发丝边框（#D9CCB4）
- **深森墨绿** `#16261E` — 主标题、倒计时数字与高对比度正文文字（在暖棉手工纸上达到 WCAG AAA 级对比度）
- **苔藓灰绿** `#4A5E53` — 次级标签、植物学批注、坐标轴说明与未选中导航图标
- **植物祖母绿** `#1B5E42` — 主品牌强色：活跃冠层叶片、开始专注主按钮、选中导航胶囊与进度弧线
- **窑烧赤陶橙** `#C85A32` — 第二首屏主强色：釉面陶土花盆、可拖拽刻度盘旋钮高亮、连胜徽章与收获操作强调
- **日光琥珀金** `#D99B2B` — 银杏秋叶微光、专注达成光晕与暖阳斑驳高光
- **晨露玻璃青** `#3D7E8A` — 细雨白噪音电平条、水雾点缀与桧木盆景青瓷浅盆釉色

## 字体排版
- **展示标题、植物学名标题与温室铭言** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **正文、导航标签、按钮、专注标签与手记内容** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **倒计时数字、刻度盘分钟刻度、连胜天数与时长统计（tabular-nums）** — JetBrains Mono（OFL），字重 500/600。请自托管字体文件。

## 间距与布局
- 间距系统：8px 基准网格。桌面端左侧导航栏宽 240px（768–1199px 平板端折叠为 80px 图标栏）；主工作区在桌面端保持 24px–32px 舒展内边距，移动端左右内边距 16px 并为固定底部标签栏预留 84px 底部安全间距。卡片内边距 20px–24px，网格间距 16px–20px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化代码绘制的植物 SVG 与 HTML5 Canvas 插画，搭配 Lucide 线性图标——零外部位图或图库照片。温室主舞台呈现晨光笼罩的拱形植物画框，融合柔和纸张肌理、赤陶花盆明暗过渡、带主叶脉的分层矢量叶片与轻柔光束；等轴测温室以清晰的 2:1 轴测视角绘制赤陶砖与暖橡木温室地面，带植物投影与按时长缩放的独立程序化植株。

## 形状与圆角
- 圆角规范：温润建筑触感体系：主温室拱门舞台与核心卡片 24px，次级控制卡片与抽屉 18px，品种选择器、专注标签胶囊、音效开关与主操作按钮 9999px 全圆角胶囊，连胜格与输入框 12px。（规范档位：`full`）

## 动效语言
- 圆形表盘拖拽释放、导航胶囊切换与底部抽屉滑入采用物理弹簧阻尼曲线（cubic-bezier(0.22, 1, 0.36, 1)，260ms）。
- 持续程序化植物生长动画：专注进行时呈现柔和的正弦叶片微风摇曳与日光浮尘微粒，并随进度 0%→25%→65%→100% 在幼苗萌芽、初展嫩叶、丰茂冠层与盛放微光四个阶段之间平滑插值。
- 主按钮按压微阻尼反馈（按下时向下位移 1px 并柔化多层纸感阴影）。
- 全局遵循 prefers-reduced-motion：减弱动效模式下关闭持续风摆、浮尘粒子与弹簧过冲，保留干脆利落的状态切换与阶段递进。

## 品牌语气
温润、自然植物感、沉稳从容且富有手作触感——宛如压花棉纸植物标本册、窑烧赤陶花盆与穿透温室玻璃的晨光。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/habit-pomodoro-forest-focus-app · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
