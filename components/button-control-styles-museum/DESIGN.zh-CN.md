---
name: "按钮与控件视觉风格博物馆"
name_en: "Button & Control Styles Museum"
colors:
  museum_plaster: "#F7F6F2"
  specimen_white: "#FFFFFF"
  archival_ink: "#111214"
  catalog_gray: "#5A5D66"
  curator_vermilion: "#D95D39"
  recessed_obsidian: "#0B0D12"
typography:
  museum_masthead_style_titles: { family: "Instrument Serif", weights: [400] }
  navigation_controls_drawer_copy: { family: "Inter", weights: [400, 500, 600] }
  bold_geometric_style_specimens: { family: "Space Grotesk", weights: [500, 700] }
  hex_codes_tokens_terminal_style_specimens: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "紧凑的 60px 顶部博物馆栏（含 `[MUSEUM_NAME]`、「按控件」与「按风格」切换开关、5 个控件筛选胶囊、实时文案输入框与音效开关），紧接 18px 间距的清爽 4 列桌面网格。移动端 390x844 自动堆叠为整齐的单列卡片。"
radius: "档案外框克制采用 12px 卡片圆角与 8px 按钮圆角；16 个内部风格展台严格遵循各自标志性圆角（从 0px 包豪斯/野兽派直至 999px 液态玻璃）。"
---

# 按钮与控件视觉风格博物馆 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **展馆温石膏** `#F7F6F2` — 中性温润的展厅画布，让全部 16 种风格各自绽放
- **标本纯白** `#FFFFFF` — 标本卡片外框与检视导出抽屉表面
- **档案炭黑** `#111214` — 博物馆主标题文字与激活态视图胶囊
- **图录暖灰** `#5A5D66` — 元数据说明与次级筛选标签
- **策展朱红** `#D95D39` — 当前模式指示器与主要导出高亮色
- **深嵌黑曜石** `#0B0D12` — 深色原生风格（OLED、赛博、玻璃）的展台底色

## 字体排版
- **博物馆刊头与风格名称标题** — Instrument Serif（OFL），字重 400。请自托管字体文件。
- **导航栏、控件文案与导出抽屉界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **粗体几何风格标本排版** — Space Grotesk（OFL），字重 500/700。请自托管字体文件。
- **HEX 色码、设计 Token 与终端风格标本** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：紧凑的 60px 顶部博物馆栏（含 `[MUSEUM_NAME]`、「按控件」与「按风格」切换开关、5 个控件筛选胶囊、实时文案输入框与音效开关），紧接 18px 间距的清爽 4 列桌面网格。移动端 390x844 自动堆叠为整齐的单列卡片。
- 圆角：档案外框克制采用 12px 卡片圆角与 8px 按钮圆角；16 个内部风格展台严格遵循各自标志性圆角（从 0px 包豪斯/野兽派直至 999px 液态玻璃）。

## 动效语言
- 16 种风格各自忠实还原的按压、悬停与弹性过渡（机械下压、液态扫光、硬阴影位移回弹、CRT 扫描脉冲）。
- 在「按控件对比」与「按风格全套 5 控件」视图之间切换时的瞬时淡入淡出过渡。
- 右侧滑出的风格导出抽屉，附带实时 Token 预览与一键复制成功轻提示。

## 视觉与图像风格
100% 程序化 CSS、内联 SVG 质感纹理（孔版印刷网点、阳极氧化拉丝颗粒、玻璃高光）与 Lucide 图标。

## 品牌语气
瑞士博物馆档案级典雅框架，清晰托举 16 种鲜明、富于触感且一眼可辨的设计语言世界。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/button-control-styles-museum · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
