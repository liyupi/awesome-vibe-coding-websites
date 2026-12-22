---
name: "黑胶唱片封套与中心标签设计工作室"
name_en: "Vinyl Record Sleeve Label Studio"
colors:
  archival_sleeve_cream: "#F4EFE6"
  deep_vinyl_ink: "#121316"
  jazz_cobalt: "#1D4ED8"
  obi_vermilion: "#DC3522"
  ochre_gold: "#D49B2A"
  cardboard_seam: "#DCD4C4"
typography:
  editorial_serif_album_titles_liner_headings: { family: "Fraunces", weights: [500, 600, 700] }
  bold_neo_grotesque_cover_graphics_ui: { family: "Space Grotesk", weights: [500, 600, 700] }
  catalog_numbers_bpm_track_lengths_rpm_stamps: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 桌面端采用利落的分栏工作室布局：左侧 350px 可滚动检查器 + 居中开阔的唱片画板舞台（配正面 / 背面 / 盘心标签三视图切换与半露旋转黑胶开关）；390x844 移动端转为预览优先 + 分页检查器的整洁堆叠布局。"
radius: "利落的 3px 12 英寸档案硬卡封套边角、正圆形黑胶盘片以及 8px 检查器控件圆角。"
---

# 黑胶唱片封套与中心标签设计工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **档案封套米白** `#F4EFE6` — 温润的唱片行工作台底色与胶印纸张封套材质色
- **黑胶深墨黑** `#121316` — 工作室界面主框、深黑唱片纹路与锐利胶印排版字色
- **爵士钴蓝** `#1D4ED8` — 中世纪爵士双色封面核心色板与激活态工作室标签色
- **腰封朱砂红** `#DC3522` — 标志性日系侧腰封印墨与「导出 2x PNG」主按钮色
- **赭石金** `#D49B2A` — 暖调彩胶压片配色选项与档案烫金点缀色
- **卡纸折痕灰** `#DCD4C4` — 利落的 1px 工作室检查器分割线与封套书脊投影

## 字体排版
- **编辑级衬线专辑标题与内页导语标题** — Fraunces（OFL），字重 500/600/700。请自托管字体文件。
- **厚重的新无衬线封面图形文字与界面控件** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **唱片目录号、BPM、曲目时长与转速印记** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端采用利落的分栏工作室布局：左侧 350px 可滚动检查器 + 居中开阔的唱片画板舞台（配正面 / 背面 / 盘心标签三视图切换与半露旋转黑胶开关）；390x844 移动端转为预览优先 + 分页检查器的整洁堆叠布局。
- 圆角：利落的 3px 12 英寸档案硬卡封套边角、正圆形黑胶盘片以及 8px 检查器控件圆角。

## 动效语言
- 正面预览区可选开启缓慢的 33 RPM 半露黑胶旋转与滑出开关（在 prefers-reduced-motion 偏好下保持静止）
- 6 款封面原型、6 套胶印油墨配色与 5 种半透明彩胶蜡盘颜色间实现零延迟即时切换

## 视觉与图像风格
100% 纯程序化 SVG/Canvas 绘制的唱片封面视觉艺术（几何胶印爵士色块、同心声波纹、半调网点矩阵、抽象渐变地平线、精致日系竖排侧腰封，以及带镜面高光与真实音槽的逼真黑胶唱片）。

## 品牌语气
东京与苏黎世独立黑胶压片厂美学——富有质感的档案卡纸、奔放的胶印爵士双色工艺以及充满爱意的印刷细部。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/vinyl-record-sleeve-label-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
