---
name: "半导体芯片公司网站"
name_en: "Semiconductor Chip Company Website"
colors:
  cleanroom_obsidian: "#080A0F"
  silicon_slate: "#10141D"
  reticle_border: "#1F2737"
  wafer_silver: "#F1F5F9"
  trace_muted: "#94A3B8"
  litho_cyan: "#38BDF8"
  die_amber: "#F59E0B"
typography:
  architecture_headings_chip_sku_hero_display: { family: "Space Grotesk", weights: [500, 600, 700] }
  systems_descriptions_sdk_documentation_copy: { family: "Inter", weights: [400, 500, 600] }
  die_dimensions_mm_tb_s_bandwidth_fp4_fp8_specs_p99_ms: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落的瑞士工业风 8px 网格，容器边角配有细腻细线坐标标记，max-w-6xl 版心为交互式 SVG 硅片留出充裕呼吸感。"
radius: "裸片模块与规格表采用锐利的 2px-4px 光刻圆角，按钮与抽屉弹窗采用 6px 圆角。"
---

# 半导体芯片公司网站 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **洁净室黑曜石** `#080A0F` — 深邃光刻级画布底色
- **硅晶深岩灰** `#10141D` — 抬升裸片布局视窗与技术信息卡片
- **光罩细线灰** `#1F2737` — 精致的 1px 工程网格线与数据手册分隔线
- **晶圆冷银白** `#F1F5F9` — 利落的主展示与数据手册文字色
- **走线雾灰** `#94A3B8` — 次级工程说明与坐标轴刻度文字
- **光刻电光青** `#38BDF8` — 激活裸片子系统高亮、光学走线与主 CTA 按钮
- **裸片热感琥珀** `#F59E0B` — 热遥测读数与 HBM 内存带宽重点标注

## 字体排版
- **架构板块标题、芯片 SKU 与首屏主展示字** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **系统架构阐述与 SDK 文档文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **裸片面积（mm²）、TB/s 带宽、FP4/FP8 规格与 p99 毫秒延迟** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：利落的瑞士工业风 8px 网格，容器边角配有细腻细线坐标标记，max-w-6xl 版心为交互式 SVG 硅片留出充裕呼吸感。
- 圆角：裸片模块与规格表采用锐利的 2px-4px 光刻圆角，按钮与抽屉弹窗采用 6px 圆角。

## 动效语言
- 点击或悬停交互式 SVG 硅片各子模块时，呈现利落的子系统发光与信号走线路径高亮
- 切换推理基准工作负载时，SVG 柱状图宽度平滑插值过渡

## 视觉与图像风格
100% 精密代码绘制的硬件工程视觉：细节丰富的多子系统交互式 SVG 硅片微架构布局图（光罩边框、4x4 张量矩阵阵列、两侧 HBM4 堆叠存储、外围光学 I/O 环）、SVG 能效基准图表与利落的封装拓扑示意图。零外部照片。

## 品牌语气
光刻级精密、克制严谨、深度技术且极具权威感——行文宛如芯片架构白皮书，彻底摒弃消费级营销噱头。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/semiconductor-chip-company-website · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
