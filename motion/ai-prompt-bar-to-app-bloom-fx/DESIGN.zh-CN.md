---
name: "AI 提示词栏绽放应用动效"
name_en: "AI Prompt Bar-to-App Bloom FX"
rounded: "full"
colors:
  deep_void_obsidian: "#060811"
  smoked_glass_panel: "#0F1422"
  fresnel_hairline_rim: "#26334D"
  aurora_sky_cyan: "#38BDF8"
  electric_aurora_indigo: "#818CF8"
  signal_mint_emerald: "#34D399"
  luminous_glass_white: "#F8FAFC"
  telemetry_slate_silver: "#94A3B8"
  frosted_studio_pearl: "#EEF2F7"
typography:
  prompt_bar_text_dashboard_headings_hero_kpi_numerals: { family: "Plus Jakarta Sans Variable", weights: [600, 700] }
  card_body_labels_status_pills_studio_drawer_controls: { family: "Inter Variable", weights: [400, 500, 600] }
  kpi_sub_metrics_telemetry_readouts_timecode_code_export_tabs: { family: "JetBrains Mono Variable", weights: [500, 600] }
spacing: "全视口锁定零滚动展台画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-4 pb-20 sm:p-8 sm:pb-24`）。整体动效构图在右下角控制胶囊上方的安全展台区域内严格实现水平与垂直双重光学居中，上下呼吸留白均衡对等（顶部净空 >= 40px，底部距胶囊净空 >= 72px）。停靠后的提示词栏与 3D 绽放仪表板卡片之间保持充裕间距，确保在 1440x900 桌面端与 390x844 移动端均绝无徽标裁切或卡片文字碰撞。"
radius: "9999px 流光玻璃提示词胶囊栏与 Generate 按钮、18px 中央 3D 仪表板主玻璃卡片、14px 两侧倾斜遥测与仪表卡片、8px 内部 KPI 微卡片、9999px 右下角暗色磨砂控制胶囊，16px 向上浮现 Studio 抽屉。"
---

# AI 提示词栏绽放应用动效 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深空黑曜展台** `#060811` — 默认精密暗色 SaaS 展台画布底色，凸显流光极光玻璃层次感
- **烟熏玻璃面板** `#0F1422` — 提示词栏、3D 悬浮仪表板卡片与暗色磨砂控制胶囊的半透明表面底色
- **菲涅尔极细边** `#26334D` — 锐利 1px 结构化玻璃描边、图表网格线与精密 SaaS 微点阵背景
- **极光天青** `#38BDF8` — 默认 [AURORA_HEX]，驱动光学脉冲波环、样条曲线光晕、打字光标与顶部菲涅尔高光
- **电光极光靛** `#818CF8` — 次级极光星云过渡色、提示词栏激活扫光边框与环形仪表渐变色
- **信号薄荷绿** `#34D399` — 实时 `+38.4%` 增幅徽标、健康流水线遥测进度条与系统在线指示点
- **晶白玻璃墨** `#F8FAFC` — 高对比提示词文案、核心 KPI 大号数字、卡片标题、顶部镜面细边与控件图标
- **遥测岩银** `#94A3B8` — 微标签、坐标轴刻度（`W1`..`W6`）、时间码读数与 Studio 抽屉辅助说明
- **磨砂珠光白** `#EEF2F7` — 除黑曜暗黑与透明 Alpha 外的可选明亮日间光学玻璃展台底色预设

## 字体排版
- **提示词栏文字、仪表板标题与核心 KPI 数字** — Plus Jakarta Sans Variable（OFL），字重 600/700。请自托管字体文件。
- **卡片正文标签、状态胶囊与 Studio 抽屉控件** — Inter Variable（OFL），字重 400/500/600。请自托管字体文件。
- **KPI 辅助指标、遥测读数、时间码与代码导出标签页** — JetBrains Mono Variable（OFL），字重 500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口锁定零滚动展台画布（`h-[100dvh] w-screen overflow-hidden flex items-center justify-center p-4 pb-20 sm:p-8 sm:pb-24`）。整体动效构图在右下角控制胶囊上方的安全展台区域内严格实现水平与垂直双重光学居中，上下呼吸留白均衡对等（顶部净空 >= 40px，底部距胶囊净空 >= 72px）。停靠后的提示词栏与 3D 绽放仪表板卡片之间保持充裕间距，确保在 1440x900 桌面端与 390x844 移动端均绝无徽标裁切或卡片文字碰撞。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 程序化高清 HTML5 Canvas 2D 精密暗色 SaaS 与光学玻璃图形：双瓣极光星云光晕（透明 Alpha 模式下自动干净隐藏）、精细透视点阵、带菲涅尔镜面高光边与 Generate 按钮的磨砂玻璃提示词栏、扩散同心光学脉冲波，以及四张 2.5D/3D 倾斜半透明玻璃仪表板卡片（发光三次样条面积图、KPI 微卡片、遥测流水线进度行与发光环形弧表）。零外部图片。

## 形状与圆角
- 圆角规范：9999px 流光玻璃提示词胶囊栏与 Generate 按钮、18px 中央 3D 仪表板主玻璃卡片、14px 两侧倾斜遥测与仪表卡片、8px 内部 KPI 微卡片、9999px 右下角暗色磨砂控制胶囊，16px 向上浮现 Studio 抽屉。（规范档位：`full`）

## 动效语言
- 确定性 60fps renderAt(ctx, width, height, tSeconds, config) 无缝 7.0 秒 AI 产品发布片头循环并挂载至 window.__VF_RENDER_AT__(t)。初始实时加载平滑停留在 t = 2.65s（完整流光 3D 绽放工作台 + 顶部发光提示词栏），令首屏呈现即刻丰满完整。在 t = 0.0s..1.40s 区间内，雕塑感玻璃提示词栏早已清晰居中亮相于柔和极光光晕与纤细透视蓝图网格之上，流畅键入 `[PROMPT_TEXT]`（`t = 0.40s` 已打出 45%+、`t = 0.80s` 已打出 75%+ 并配锐利闪烁光标——绝无空白或空栏帧！），随后 `Generate` 胶囊于 `t = 1.38s` 轻盈按下。启用 prefers-reduced-motion 时静态定格于 t = 2.65s。
- 光学脉冲与富有分量感的 3D 应用绽放（`t = 1.40s..2.45s`）：两圈同心光谱光环（`#38BDF8` -> `#818CF8`）自 Generate 按钮清澈荡开，提示词栏顺滑升至上方停靠位，同时四张半透明玻璃仪表板卡片以错落弹簧微过冲层层展开（`中央主卡` `1.52s`、`左倾遥测卡` `1.64s`、`右倾仪表卡` `1.74s`、`悬浮实时洞察徽标` `1.88s`），样条曲线与环形仪表弧同步丝滑绘制至锁定值。
- 静谧 3D 视差展示停留段（`t = 2.45s..5.85s`）：所有绽放后的玻璃面板以细腻反相纵向呼吸缓缓悬浮（`±4px`），同时一道斜向半透明镜面反光带优雅掠过每张卡片内部裁切玻璃表面，样条图的发光信号点沿曲线游动并同步浮现读数。
- 无缝聚拢循环接缝（`t = 5.85s..7.0s`）：悬浮卡片伴随柔和光轨优雅收束回中央，提示词栏顺滑滑回视觉正中（`t = 5.85s..6.65s`），并在 `t = 6.70s..7.0s = 0.0s` 提前点亮起始提示词与极光光晕，令循环边界绝不黑屏或空洞。

## 品牌语气
精密暗色 SaaS 光学玻璃美学：深空黑曜景深、丝滑极光青紫渐变色散、锐利 1px 菲涅尔微光描边，以及富有分量感的弹簧编排。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ai-prompt-bar-to-app-bloom-fx · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
