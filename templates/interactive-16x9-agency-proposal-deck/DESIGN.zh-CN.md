---
name: "交互式 16:9 代理机构商业提案演示稿"
name_en: "Interactive 16x9 Agency Proposal Deck"
rounded: "none"
colors:
  gallery_paper: "#F7F6F2"
  architectural_plaster: "#ECE9E1"
  runway_noir: "#0C0D0F"
  obsidian_surface: "#16181D"
  stark_hairline_light: "#D2CEC4"
  stark_hairline_dark: "#282B33"
  international_vermilion: "#E53B24"
  klein_cobalt: "#1B4DFF"
  jet_ink: "#0E0F12"
  muted_graphite: "#555861"
typography:
  editorial_display_serif_pull_quotes: { family: "Cormorant Garamond", weights: [500, 600, 700] }
  swiss_grid_body_ui_controls: { family: "Instrument Sans", weights: [400, 500, 600, 700] }
  slide_folios_week_codes_financials: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "桌面端 1440x900 视口居中锁定 16:9 演示画幅（最大宽 1344px 配暗箱边框与 48px 底栏）；每页内 1px 瑞士网格线配桌面端 40px–56px 边距；390x844 移动端自适应可滚动编辑卡片且零水平溢出。"
radius: "纯粹建筑级锐利几何：幻灯片、网格单元、按钮与方案卡采用 0px–2px 利落直角；圆形仅用于极简页码圆点与时间轴节点。"
---

# 交互式 16:9 代理机构商业提案演示稿 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **画廊纸白** `#F7F6F2` — 浅色编辑风幻灯片主背景
- **建筑石膏** `#ECE9E1` — 次级着色网格单元、内凹指标槽与预算单底色
- **秀场玄黑** `#0C0D0F` — 全出血深色画册对比页（第 03、07、12 页）及暗箱外框
- **曜石面板** `#16181D` — 深色对比页浮起卡片与演讲者备注抽屉底色
- **浅底发丝线** `#D2CEC4` — 浅色页面 1px 瑞士结构网格线
- **深底发丝线** `#282B33` — 深色页面 1px 瑞士结构网格线
- **国际朱红** `#E53B24` — 封面主色块、核心指标序号与主交互控件的标志性强调色
- **克莱因钴蓝** `#1B4DFF` — 第 01 页几何视觉版块、ROI 预测曲线与激活范围指示
- **浓墨黑** `#0E0F12` — 浅色页面衬线大标题与正文主墨色
- **柔和石墨** `#555861` — 辅助图注与次级元数据（在画廊纸白上满足 WCAG AA）

## 字体排版
- **编辑展示衬线与引言** — Cormorant Garamond（OFL），字重 500/600/700。请自托管字体文件。
- **瑞士网格正文与界面控件** — Instrument Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **页码卷标、周次编号与财务数值** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：桌面端 1440x900 视口居中锁定 16:9 演示画幅（最大宽 1344px 配暗箱边框与 48px 底栏）；每页内 1px 瑞士网格线配桌面端 40px–56px 边距；390x844 移动端自适应可滚动编辑卡片且零水平溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制编辑级图形：包豪斯动态 SVG/Canvas 封面版块、交互品牌雷达 SVG、实时视觉样板、交互 12 周甘特时间轴 SVG、4 人资深小组几何肖像徽章、业绩折线与 ROI 回本曲线 SVG。零外部图片或图库摄影。

## 形状与圆角
- 圆角规范：纯粹建筑级锐利几何：幻灯片、网格单元、按钮与方案卡采用 0px–2px 利落直角；圆形仅用于极简页码圆点与时间轴节点。（规范档位：`none`）

## 动效语言
- 页间采用 260ms 横向编辑擦除与交叉淡入伴轻柔字排落位；prefers-reduced-motion 降级为即时清晰切换。
- 第 01 页搭载克制的 HTML5 Canvas / SVG 包豪斯建筑动态版块，朱红（#E53B24）与钴蓝（#1B4DFF）几何子午线缓慢漂移。
- 第 08 页范围配置器在切换档位或增值项时即时刷新等宽总投资额、付款里程碑条与交付物计数。
- 键盘导航（ArrowLeft、ArrowRight、Space、Home、End）、触控滑动、G 缩略图总览、N 备注与计时器、F 全屏零延迟响应。

## 品牌语气
杂志编辑感、笃定从容、建筑级秩序、克制凝练；宛如一本精选设计专著与高管商业简报的融合体。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/interactive-16x9-agency-proposal-deck · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
