---
name: "光学放大镜微距标注动效"
name_en: "Magnifying Lens Macro Callout FX"
rounded: "full"
colors:
  archival_filing_cotton: "#F5F1E8"
  ledger_hairline_rule: "#D5CCBC"
  carbon_ink_primary: "#14171A"
  optical_sapphire_rim: "#0284C7"
  signal_vermilion_accent: "#C2410C"
  anodized_bezel_slate: "#1E242B"
  dark_terminal_ground: "#0A0E16"
  terminal_grid_slate: "#1E293B"
  luminous_cyan_telemetry: "#38BDF8"
typography:
  archival_filing_masthead_section_headers_and_refined_document_titles: { family: "Newsreader", weights: [400, 600, 700] }
  callout_insight_copy_floating_studio_pill_controls_customization_drawer_and_modal_tabs: { family: "Inter", weights: [400, 500, 600] }
  tabular_ledger_figures_magnified_target_metric_vernier_bezel_degrees_timecode_and_code_snippets: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口 100vw x 100vh 零外边距光学主舞台；档案报表居中排布并保留舒展桌面留白；标注卡通过 45 度折线引线与镜圈外缘保持 64px 清晰呼吸间距；底部悬浮控制坞距底边 16px。"
radius: "纯正圆形光学透镜几何（50% 圆角），搭配精密 2px 微切角标注卡，以及底部悬浮控制条的 9999px 全圆角胶囊按钮与 14px 圆角磨砂抽屉。"
---

# 光学放大镜微距标注动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **档案棉纸米白** `#F5F1E8` — 档案纸张主题下温润细腻的棉质文档主底色
- **账表发丝细线** `#D5CCBC` — 档案纸张主题下的精密表格水平分隔线、页边刻度与文档网格边框色
- **碳墨主文字** `#14171A` — 锐利衬线报表标题、等宽财务数字、十字准星与标注卡片主色
- **光学蓝宝石镀膜** `#0284C7` — 镜头抗反射镀膜微色、边缘色散青色通道与技术引导折线色
- **信号朱砂高亮** `#C2410C` — 目标行锁定高亮底条、边缘暖色色散通道与焦点指示灯色
- **阳极氧化镜圈灰** `#1E242B` — 精密切削金属放大镜外壳环与高对比度标注卡片底色
- **深色终端墨黑** `#0A0E16` — 深色终端规格主题下的深石板背景主底色
- **终端网格石板** `#1E293B` — 深色终端主题下的技术规格分隔线、坐标标尺与细微表格线色
- **荧光青遥测蓝** `#38BDF8` — 深色终端主题下的高对比度放大指标高亮、激活准星刻度与引导向量色

## 字体排版
- **档案文档报头、章节标题与精致报表主抬头** — Newsreader（OFL），字重 400/600/700。请自托管字体文件。
- **标注洞察正文、底部悬浮控制台胶囊、自定义抽屉与弹窗标签** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **等宽财务数字、放大核心指标、镜圈游标刻度、时间码与代码片段** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100vw x 100vh 零外边距光学主舞台；档案报表居中排布并保留舒展桌面留白；标注卡通过 45 度折线引线与镜圈外缘保持 64px 清晰呼吸间距；底部悬浮控制坞距底边 16px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 原创 HTML5 Canvas 2D 文档排版与光学玻璃渲染：2x 高分离屏财报/规格表（含发丝表格线、微型柱状方差条与编号章）、真实圆形光学采样与外缘径向桶形放大环带、细腻 RGB 边缘色差色散、抗反射玻璃镀膜微色调、双层曲面白色高光新月、精密镜圈游标刻度与定向柔和投影，零外部图片或扫描件。

## 形状与圆角
- 圆角规范：纯正圆形光学透镜几何（50% 圆角），搭配精密 2px 微切角标注卡，以及底部悬浮控制条的 9999px 全圆角胶囊按钮与 14px 圆角磨砂抽屉。（规范档位：`full`）

## 动效语言
- 由 renderLoupeFrame(t) 中时间 t 纯粹驱动的 8.0 秒无缝确定性循环：t=0.0s 至 t=1.80s 期间，玻璃圆镜沿平滑 S 形检视路径掠过 [DOC_TITLE] 上方各行，实时动态放大底层表格文字。
- t=1.80s 至 t=2.45s 期间，放大镜以利落的弹簧阻尼减速锁定 [TARGET_FIGURE]，光学倍率由 1.65x 平滑推近至设定目标倍率（默认 2.25x），同时将镜头外围文档柔和压暗 18% 以突出焦点。
- t=2.45s 至 t=3.40s 期间，精密十字准星迅速咬合目标行，一条 45 度技术折线引线从镜圈边缘疾射伸展，以错落机械式擦除揭晓编辑洞察标注卡（[TARGET_FIGURE]、[CALLOUT_TITLE]、[ANNOTATION_COPY]）。
- t=3.40s 至 t=6.80s 期间，锁定微距构图沉稳停留，曲面玻璃穹顶上掠过细腻漂移的新月高光，目标锚点伴随轻柔微脉冲。
- t=6.80s 至 t=8.00s 期间，标注卡利落折叠收起，引线回缩进镜圈，放大镜平滑滑回起始扫描坐标完成无缝循环。

## 品牌语气
精密光学仪器工艺、克制的编辑部极简主义、锐利等宽数据排版与沉着权威的分析质感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/magnifying-lens-macro-callout-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
