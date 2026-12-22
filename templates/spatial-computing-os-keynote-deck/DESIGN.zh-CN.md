---
name: "空间计算操作系统主题演讲幻灯片"
name_en: "Spatial Computing OS Keynote Deck"
colors:
  optical_obsidian: "#080B12"
  arctic_titanium: "#EEF2F7"
  spectral_cyan: "#22D3EE"
  laser_amber: "#F59E0B"
  optical_glass_surface: "#121826"
  slate_hairline: "#263147"
typography:
  architectural_hardware_display_headlines: { family: "Space Grotesk", weights: [500, 600, 700] }
  slide_body_copy_feature_tables: { family: "Inter", weights: [400, 500, 600, 700] }
  optical_ppd_latency_ms_bom_figures_slide_counter: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "视口锁定的 16:9 演示舞台（aspect-video max-w-[1360px]），在 1440x900 桌面端精准居中且零裁切；390x844 移动端转为流畅堆叠响应舞台并支持触控滑动切页。"
radius: "精密 12px 倒角玻璃面板、6px 遥测仪条与胶囊式 HUD 控件。"
---

# 空间计算操作系统主题演讲幻灯片 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **光学黑曜石** `#080B12` — 16:9 深度光学主舞台背景与暗调发布会封面
- **极地钛白** `#EEF2F7` — 锐利高对比浅色编辑风幻灯片底色与标题高亮色
- **光谱青** `#22D3EE` — 主光学追踪高亮、激活焦平面与遥测曲线
- **激光琥珀** `#F59E0B` — 次级热管理/传感器标注与硬件 BOM 引脚高亮
- **光学玻璃面** `#121826` — 带 1px 磨砂描边的悬浮半透明幻灯片卡片
- **岩板细线** `#263147` — 克制的技术网格线与工程结构标注线

## 字体排版
- **建筑感硬件展示主标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **幻灯片正文与特性参数表** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **光学 PPD、延迟毫秒数、BOM 数值与页码计数器** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：视口锁定的 16:9 演示舞台（aspect-video max-w-[1360px]），在 1440x900 桌面端精准居中且零裁切；390x844 移动端转为流畅堆叠响应舞台并支持触控滑动切页。
- 圆角：精密 12px 倒角玻璃面板、6px 遥测仪条与胶囊式 HUD 控件。

## 动效语言
- 利落的 240ms cubic-bezier 光学切页过渡（在 prefers-reduced-motion 下即时切换）
- 第 3 页空间窗口栈的交互式 Z 轴景深焦平面切换

## 视觉与图像风格
100% 锐利自定义内联 SVG 与 Canvas 光学工程结构图、半透明 3D 玻璃镜组、光线追踪弧线及精密遥测图表——零外部照片。

## 品牌语气
精密工业工程美学——通透光学质感、锋锐利落排版，拒绝浮夸噱头。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/spatial-computing-os-keynote-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
