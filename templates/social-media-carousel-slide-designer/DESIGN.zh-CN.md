---
name: "社交媒体轮播图设计器"
name_en: "Social Media Carousel Slide Designer"
colors:
  studio_slate: "#111318"
  inspector_surface: "#191C24"
  studio_border: "#2A2F3D"
  electric_cobalt: "#3B82F6"
  signal_coral: "#FF5A5F"
  canvas_paper: "#FAF8F3"
  chalk_studio: "#F8FAFC"
  muted_silver: "#94A3B8"
typography:
  carousel_cover_headlines_slide_titles: { family: "Bricolage Grotesque", weights: [500, 600, 700, 800] }
  studio_ui_carousel_body_copy: { family: "Inter", weights: [400, 500, 600, 700] }
  slide_counters_code_snippet_blocks_pixel_readouts: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 桌面端采用舒展的工作室分栏：380px 可滚动左侧检查器 + 居中实时预览舞台 + 底部横向缩略图胶片栏；390x844 移动端为清爽堆叠的「预览在上 / 编辑在下」标签切换结构。"
radius: "工作室界面控件 8px 圆角，渲染出的轮播卡片采用利落 4px 画作边角，画幅与主题切换采用 999px 胶囊按钮。"
---

# 社交媒体轮播图设计器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **工作室石板黑** `#111318` — 深色工作区底框，令浅色与深色轮播卡片均清晰跳脱
- **检查器面板灰** `#191C24` — 左侧编辑面板、底部缩略图胶片轨与工具栏容器
- **工作室细线框** `#2A2F3D` — 锐利 1px 工具栏边框
- **电气钴蓝** `#3B82F6` — 当前选中工具高亮、选中幻灯片外环与导出 PNG 主按钮
- **信号珊瑚红** `#FF5A5F` — 默认瑞士编辑风幻灯片强调徽章与滑动指引箭头
- **画布暖白纸** `#FAF8F3` — 默认瑞士编辑风轮播画面底色
- **粉笔亮白** `#F8FAFC` — 高对比度工作室界面文字
- **静谧银灰** `#94A3B8` — 检查器标签与像素尺寸读数

## 字体排版
- **轮播封面大字与单页主标题** — Bricolage Grotesque（OFL），字重 500/600/700/800。请自托管字体文件。
- **工作室界面与轮播正文文案** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **页码计数器、代码块片段与像素读数** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端采用舒展的工作室分栏：380px 可滚动左侧检查器 + 居中实时预览舞台 + 底部横向缩略图胶片栏；390x844 移动端为清爽堆叠的「预览在上 / 编辑在下」标签切换结构。
- 圆角：工作室界面控件 8px 圆角，渲染出的轮播卡片采用利落 4px 画作边角，画幅与主题切换采用 999px 胶囊按钮。

## 动效语言
- 每次按键输入、点击主题或切换版式时，预览画面零延迟即时重绘
- 导出 PNG 成功轻提示带有细腻缩放脉冲动效（“已导出 slide-01.png · 1080×1350”）

## 视觉与图像风格
100% 锐利矢量编辑风轮播画面（几何边角装饰、点阵网格肌理、大号数据徽章、对比分栏卡片、语法着色代码块与单字母徽章头像），在 React 实时预览与 HTML5 Canvas PNG 导出中保持高度一致。

## 品牌语气
利落的工作室实用美学——富有触感的创意工具质感，让中央画面舞台牢牢占据视觉焦点。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/social-media-carousel-slide-designer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
