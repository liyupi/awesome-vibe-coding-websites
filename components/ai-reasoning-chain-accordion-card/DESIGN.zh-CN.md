---
name: "AI 深度推理链路手风琴卡片"
name_en: "AI Reasoning Chain Accordion Card"
rounded: "full"
colors:
  studio_obsidian: "#080A0F"
  card_slate: "#0F131C"
  sub_surface_ink: "#151B28"
  hairline_graphite: "#232B3E"
  electric_indigo: "#6366F1"
  cyan_pulse: "#22D3EE"
  emerald_verified: "#34D399"
  pure_chalk: "#F4F6FB"
  muted_steel: "#94A3B8"
typography:
  display_headings_and_model_badge: { family: "Space Grotesk", weights: [500, 600, 700] }
  ui_copy_and_reasoning_body: { family: "Inter", weights: [400, 500, 600] }
  timers_tool_payloads_sql_code_snippets: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "居中纯色舞台（min-h-screen 弹性居中，移动端 16px / 桌面端 32px 外边距）；单组件容器限宽 max-w-[640px] w-full；卡片内边距 20px–24px，时间轴步骤胶囊间保持 10px–12px 垂直间距。"
radius: "外层组件卡片 20px，嵌套推理手风琴容器 14px，单个步骤/工具胶囊 10px，行内状态徽章与角落悬浮控制胶囊 9999px。"
---

# AI 深度推理链路手风琴卡片 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **舞台黑曜石** `#080A0F` — 铺满整个视口的平整统一纯色画布背景
- **卡片深岩** `#0F131C` — 主推理卡片抬升表面，配 1px 极细描边
- **嵌套墨灰** `#151B28` — 嵌套手风琴轨迹容器、工具调用胶囊与代码片段底色
- **细线石墨** `#232B3E` — 锐利的 1px 结构边框、时间轴导轨与分隔线
- **电光靛蓝** `#6366F1` — 思考脉冲、活跃步骤圆点与交互高亮的主强调色
- **脉冲青光** `#22D3EE` — 微光扫过、工具徽章与遥测数据的辅助发光色
- **校验翡翠** `#34D399` — 已完成推理步骤的对勾与校验状态胶囊
- **纯净粉白** `#F4F6FB` — 主标题、提问文字与结论正文主文字色（在 #0F131C 上达 WCAG AAA）
- **柔和钢灰** `#94A3B8` — 次级步骤摘要、耗时标签与辅助元信息

## 字体排版
- **展示标题与模型徽章** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **界面文案与推理正文** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **计时器、工具载荷与 SQL/代码片段** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与布局
- 间距系统：居中纯色舞台（min-h-screen 弹性居中，移动端 16px / 桌面端 32px 外边距）；单组件容器限宽 max-w-[640px] w-full；卡片内边距 20px–24px，时间轴步骤胶囊间保持 10px–12px 垂直间距。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码矢量工艺：定制几何 SVG 品牌徽标、Lucide 图标（Sparkles、ChevronDown、Terminal、Database、CheckCircle2、RotateCcw、Copy、Check、Volume2、VolumeX、Code2、SlidersHorizontal、X）、CSS 细线高光，零位图资产。

## 形状与圆角
- 圆角规范：外层组件卡片 20px，嵌套推理手风琴容器 14px，单个步骤/工具胶囊 10px，行内状态徽章与角落悬浮控制胶囊 9999px。（规范档位：`full`）

## 动效语言
- 流式推理激活时，定向金属微光渐变以 1800ms linear infinite 持续扫过活跃推理标题文字。
- 外层推理链路手风琴与各工具步骤详情抽屉采用 CSS grid-template-rows（0fr 至 1fr）与透明度弹簧过渡（320ms cubic-bezier(0.22, 1, 0.36, 1)）。
- 流式输出或重放期间，tabular-nums 耗时计时器以 100ms 步进平滑跳动，结束时伴随翡翠对勾弹入（240ms cubic-bezier(0.34, 1.56, 0.64, 1)）。
- 顶部饰以 1px 靛蓝至青色高光细边，交互胶囊与重放按钮按压呈现 scale(0.985) 触觉反馈。
- 完整适配 prefers-reduced-motion，关闭微光平移动画、脉冲环与弹簧过冲，切换为利落即时状态。

## 品牌语气
精密暗黑工程美学：克制、技术感、锐利边缘与高对比度。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ai-reasoning-chain-accordion-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
