---
name: "浏览器 Open Graph 社交封面批量工作台"
name_en: "Browser Open Graph Card Batch Studio"
rounded: "full"
colors:
  obsidian_stage: "#07090F"
  smoked_glass_panel: "#101522"
  elevated_slate: "#192136"
  editorial_ivory: "#F4F1EA"
  cool_slate_ink: "#9AA6BD"
  luminous_amber: "#F5A524"
  electric_cobalt: "#4C8BFF"
  signal_emerald: "#22C58B"
  editorial_coral: "#F96B5B"
typography:
  editorial_serif_display_for_luxury_blog_ticket_card_headlines_and_studio_wordmark_accents: { family: "Instrument Serif", weights: [400] }
  primary_geometric_sans_for_studio_interface_controls_and_bold_technical_card_headlines: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700, 800] }
  monospace_for_pixel_readouts_terminal_glow_cards_csv_batch_input_and_syntax_highlighted_meta_tags: { family: "JetBrains Mono", weights: [400, 500, 600, 700] }
spacing: "紧凑而疏密有致的创意工具网格：顶部 56px 磨砂玻璃导航栏，桌面端（>= 1024px）左侧 344px 独立滚动检查器，以利落的 1px rgba(255,255,255,0.08) 细线分隔；多画幅 Canvas 舞台四周保留 24px–32px 画布留白；控件内部间距 12px–16px；底部 36px 遥测状态栏。移动端（< 1024px）顶部直接呈现实时 1200x630 画布，下方衔接分栏检查器，触控热区 >= 44px 且零水平溢出。"
radius: "精密建筑感圆角：玻璃面板与画布视口框 14px，版式瓷砖与按钮 10px，输入框与分段标签 8px，画幅尺寸与指标徽章 999px 全圆角。"
---

# 浏览器 Open Graph 社交封面批量工作台 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **曜石画布** `#07090F` — 全屏工作室画布主底色，叠加克制的工程制图点阵网格
- **烟熏玻璃面板** `#101522` — 半透明磨砂左侧检查器、顶部工具栏与抽屉面板底色（rgba(16,21,34,0.78) 配合背景模糊）
- **浮层石板蓝** `#192136` — 激活态版式瓷砖、代码预览槽、悬停阻尼态与分段控件轨道底色
- **编辑象牙白** `#F4F1EA` — 工作台主标题、卡片主标题墨色与高对比度前景文字
- **冷灰石板墨** `#9AA6BD` — 检查器次级标签、像素尺寸读数、坐标辅助线与轻量元数据
- **流光琥珀金** `#F5A524` — 主创作强调色，用于激活版式高亮、导出 2x PNG 主按钮及首屏卡片暖色光晕
- **电光钴蓝** `#4C8BFF` — 次级技术强调色，用于安全区裁切参考线、终端卡片氛围光、模式切换胶囊与焦点环
- **信号翡翠绿** `#22C58B` — 批量就绪状态指示灯、复制成功反馈及正向指标数据胶囊
- **编辑珊瑚红** `#F96B5B` — 出血边距警示线、绯红主题预设亮点及播客声波峰值点缀

## 字体排版
- **编辑衬线展示体（杂志/博客/门票卡片标题与字标点缀）** — Instrument Serif（OFL），字重 400。请自托管字体文件。
- **几何无衬线主体（工作台界面、控件与硬核技术卡片主标题）** — Plus Jakarta Sans（OFL），字重 400/500/600/700/800。请自托管字体文件。
- **技术等宽体（像素读数、终端卡片、CSV 输入与元数据代码）** — JetBrains Mono（OFL），字重 400/500/600/700。请自托管字体文件。

## 间距与布局
- 间距系统：紧凑而疏密有致的创意工具网格：顶部 56px 磨砂玻璃导航栏，桌面端（>= 1024px）左侧 344px 独立滚动检查器，以利落的 1px rgba(255,255,255,0.08) 细线分隔；多画幅 Canvas 舞台四周保留 24px–32px 画布留白；控件内部间距 12px–16px；底部 36px 遥测状态栏。移动端（< 1024px）顶部直接呈现实时 1200x630 画布，下方衔接分栏检查器，触控热区 >= 44px 且零水平溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码确定性绘制的 HTML5 Canvas 2D 艺术画面与清晰内联 SVG 几何图形。零外部图库照片、零外链 URL、零触发画布污染的跨域资源。8 套版式引擎均直接在 2x Canvas 上绘制专属程序化视觉母题——径向光场、瑞士建筑细线网格、微缩暗黑仪表盘贝塞尔折线图、48 柱对称声学均衡器波形、打孔通票矢量条形码与细腻程序化胶片颗粒肌理。

## 形状与圆角
- 圆角规范：精密建筑感圆角：玻璃面板与画布视口框 14px，版式瓷砖与按钮 10px，输入框与分段标签 8px，画幅尺寸与指标徽章 999px 全圆角。（规范档位：`full`）

## 动效语言
- 预设与配色切换：即时触发 Canvas 2D 重绘，并伴随 180ms cubic-bezier(0.22, 1, 0.36, 1) 发光描边高亮与选中指示滑动。
- 画幅聚焦切换：点击 1600x900 宽幅卡片或 1080x1080 方形卡片时，以 220ms 过渡将其平滑切换为主焦点视口，并将原主画幅对调至下方同步对比条。
- 安全区参考线浮层：160ms 透明度淡入，在实时画布上呈现电光钴蓝虚线裁切框、四角像素十字准星与中心对齐刻度。
- 批量导出进度：平滑推进进度条并实时显示渲染编号（例如「正在渲染 4 / 6 @ 2x PNG」），完成后呈现翡翠绿微闪反馈。
- 触感微阻尼：主操作胶囊与版式瓷砖按下时呈现 1px 纵向按压位移（active:translate-y-px）；全部过渡严格遵循 prefers-reduced-motion: reduce。

## 品牌语气
精密深色杂志玻璃工作台：利落的瑞士网格排版层级、富有触感的硬件级工作室控件、明亮的暖琥珀与电光钴蓝点缀，零营销废话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/browser-og-social-card-batch-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
