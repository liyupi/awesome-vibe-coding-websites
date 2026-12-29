---
name: "互动个人年度回顾故事工坊"
name_en: "Interactive Personal Year Wrapped Story"
rounded: "full"
colors:
  warm_obsidian: "#0B0A09"
  smoked_espresso: "#151210"
  dark_bronze_surface: "#211B16"
  champagne_gold: "#E6C687"
  burnished_amber: "#C4954F"
  burgundy_ember: "#9B3340"
  warm_ivory_linen: "#F6EFE2"
  muted_parchment: "#B7AA96"
  gilded_hairline: "#3A3025"
typography:
  display_headings_chapter_numerals_annual_keyword_pull_quotes: { family: "Cormorant Garamond", weights: [400, 500, 600, 700] }
  body_copy_studio_form_controls_navigation_labels_milestone_narratives: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  odometer_counters_city_coordinates_telemetry_badges_chapter_indices: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口放映室布局（min-h-[100dvh]）配克制编辑画框：桌面端外边距 24px–40px（移动端 16px），舞台最大内容宽度 1160px 居中，采用 1px 鎏金细线分隔，围绕大号衬线数字与数据艺术保留充裕留白，确保 1440x900 与 390x844 均舒展不拥挤。"
radius: "建筑感精密比例：档案画框与项目卡 2px–4px 锐利折角，浮层工坊面板 12px 圆角，播放、音效、分享与章节徽章使用 9999px 全圆胶囊控件。"
---

# 互动个人年度回顾故事工坊 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **暖曜石黑** `#0B0A09` — 主全屏放映室画布底色
- **烟熏意式棕黑** `#151210` — 浮层故事卡片、自定义抽屉与弹窗表面
- **暗古铜表面** `#211B16` — 交互控制胶囊、悬停书脊与嵌套指标卡底色
- **香槟流金** `#E6C687` — 主视觉强调色、激活态进度条、展示字体光泽与 SVG 图表线条
- **锻琥珀金** `#C4954F` — 辅助金属强调色、雷达图填充与旅行航线弧光高光
- **勃艮第余烬红** `#9B3340` — 第二标志色，用于火漆印章、里程碑徽带与暖调戏剧光晕
- **暖象牙亚麻白** `#F6EFE2` — 主高对比度展示与正文墨色（曜石黑底上达 WCAG AAA）
- **柔羊皮纸灰** `#B7AA96` — 次级图注、坐标轴标签与元信息文字（深棕底上达 WCAG AA）
- **鎏金细线** `#3A3025` — 锐利 1px 编辑排版边框、网格分隔线与装帧线框

## 字体排版
- **展示标题、章节罗马序号、年度关键词、引言** — Cormorant Garamond（OFL），字重 400/500/600/700。请自托管字体文件。
- **正文、工坊表单控件、导航标签、里程碑叙事** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **翻页里程表数字、城市经纬度坐标、遥测角标、章节索引** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口放映室布局（min-h-[100dvh]）配克制编辑画框：桌面端外边距 24px–40px（移动端 16px），舞台最大内容宽度 1160px 居中，采用 1px 鎏金细线分隔，围绕大号衬线数字与数据艺术保留充裕留白，确保 1440x900 与 390x844 均舒展不拥挤。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的编辑级定制视觉艺术：程序化 HTML5 Canvas 流金微尘与勃艮第-香槟光场、几何 SVG 天体星盘封面徽章、交互式 SVG 季节专注曲线图、极简暗金矢量世界航线图谱、压纹排印书脊架、发光六维雷达图、火漆印章 SVG 徽记，以及离屏 Canvas 高清海报与视频渲染器。零外部照片、零图库图片、零第三方素材。

## 形状与圆角
- 圆角规范：建筑感精密比例：档案画框与项目卡 2px–4px 锐利折角，浮层工坊面板 12px 圆角，播放、音效、分享与章节徽章使用 9999px 全圆胶囊控件。（规范档位：`full`）

## 动效语言
- 电影感章节转场，结合透明度交叉叠化（420ms cubic-bezier(0.22, 1, 0.36, 1)）、14px 柔和垂直上浮以及贯穿舞台的香槟金细线扫光。
- 机械翻滚式里程表数字，进入第 I、II、III、IV 章或实时编辑指标时平滑滚动穿过中间数字。
- 持续运行的程序化 HTML5 Canvas 氛围背景层，以 60fps 绘制暖金尘埃微粒、按章节氛围微调的径向余烬柔光与细腻胶片颗粒。
- 基于 SVG stroke-dashoffset 的描边生长动画，驱动季节专注曲线、世界图谱大圆航线弧光与六维工艺雷达多边形绽放。
- 完整遵循 prefers-reduced-motion，关闭持续粒子漂移、默认暂停自动翻页，并将数字与转场直接定格至最终状态。

## 品牌语气
温润、克制、富有文学质感与奢侈品编辑画册气韵——如纸质典藏专刊与私密放映室的结合，拒绝廉价街机霓虹或千篇一律的后台报表腔调。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/interactive-personal-year-wrapped-story · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
