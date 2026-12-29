---
name: "临床医师与学术研究简历网站"
name_en: "Healthcare Medical Practitioner CV"
rounded: "full"
colors:
  warm_alabaster: "#F8F6F1"
  clinical_chalk: "#FFFFFF"
  surgical_obsidian: "#131B23"
  deep_surgical_teal: "#0D5C63"
  arterial_vermilion: "#B83B2A"
  warm_parchment_rule: "#DFD9CD"
  slate_graphite: "#4A5866"
  soft_scrub_mist: "#E6F0EE"
typography:
  editorial_display_section_headings: { family: "Newsreader", weights: [400, 500, 600] }
  clinical_body_interface_controls: { family: "Plus Jakarta Sans", weights: [400, 500, 600, 700] }
  telemetry_metrics_citation_codes: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "居中 max-w-[1180px] 瑞士编辑网格，移动端 24px / 桌面端 40px 外边距，72px–96px 区块间距配 1px #DFD9CD 水平细线，卡片内边距 16px–24px。"
radius: "精准建筑感几何圆角：履历卡片、科学图版与数据表格为 2px–4px；999px 全圆胶囊仅用于状态圆点与专科筛选标签。"
---

# 临床医师与学术研究简历网站 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **温润雪花石** `#F8F6F1` — 温润瑞士编辑纸张主背景色
- **临床白瓷** `#FFFFFF` — 抬升的履历面板、科学图版画框与弹窗表面色
- **外科墨黑** `#131B23` — 衬线大标题、正文文字与打印安全高对比墨色
- **外科深青** `#0D5C63` — 主结构强调色、首屏遥测标识、当前筛选胶囊与主按钮填充色
- **动脉朱红** `#B83B2A` — 首屏瑞士次级强调色，用于对位十字标、实时血流动力学波形与 III 期临床试验角标
- **暖羊皮分割线** `#DFD9CD` — 1px 瑞士编辑网格细线、时间线标尺与表格分隔线
- **石板石墨** `#4A5866` — 次级元信息、任职时长、期刊卷期编号与辅助说明文字
- **浅医青薄雾** `#E6F0EE` — 柔和提示色带、柱状图高亮态与摘要面板底色

## 字体排版
- **编辑展示与章节标题** — Newsreader（OFL），字重 400/500/600。请自托管字体文件。
- **临床正文与界面控件** — Plus Jakarta Sans（OFL），字重 400/500/600/700。请自托管字体文件。
- **遥测数据、统计指标与文献编号** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：居中 max-w-[1180px] 瑞士编辑网格，移动端 24px / 桌面端 40px 外边距，72px–96px 区块间距配 1px #DFD9CD 水平细线，卡片内边距 16px–24px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制的临床编辑级矢量图形：首屏可切换图层的主动脉瓣与血流动力学 SVG 科学图版、交互式分阶段引用轨迹图、瑞士几何医师徽标及 Lucide 临床图标，零外部照片或位图。

## 形状与圆角
- 圆角规范：精准建筑感几何圆角：履历卡片、科学图版与数据表格为 2px–4px；999px 全圆胶囊仅用于状态圆点与专科筛选标签。（规范档位：`full`）

## 动效语言
- 所有区块默认完整可见，无 opacity:0 或 clip-path 显隐陷阱；以 160ms–220ms cubic-bezier(0.22, 1, 0.36, 1) 微过渡驱动标签下划线、摘要展开与图版图层切换。
- 首屏血流动力学 SVG 波形在未启用 prefers-reduced-motion 时沿 stroke-dashoffset 平滑流动，开启减弱动态时定格为静态诊断曲线。
- 可选 Web Audio API 轻触音效（880Hz/520Hz 的 18ms 滤波脉冲）仅在访客主动开启顶栏音效后伴随筛选、图层切换与表单提交触发。

## 品牌语气
沉静、权威、瑞士编辑感、临床精准且克制内敛——杜绝营销话术与消费级健康养生腔调。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/healthcare-medical-practitioner-cv · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
