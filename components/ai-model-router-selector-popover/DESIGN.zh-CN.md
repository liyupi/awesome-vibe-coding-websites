---
name: "AI 模型路由选择弹出层"
name_en: "AI Model Router Selector Popover"
rounded: "full"
colors:
  obsidian_precision_void: "#090A0F"
  elevated_popover_slate: "#11131B"
  interactive_row_surface: "#191C28"
  precision_hairline_border: "#262A38"
  crisp_titanium_ink: "#F4F6FB"
  cool_zinc_muted: "#8E96AB"
  electric_indigo_focus: "#6366F1"
  telemetry_cyan: "#22D3EE"
  emerald_fast_signal: "#34D399"
  star_pin_amber: "#FBBF24"
typography:
  model_titles_trigger_label: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  search_input_descriptions_controls: { family: "Inter", weights: [400, 500, 600] }
  speed_context_cost_shortcut_micro_badges: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "零装饰居中工作室舞台（min-h-screen flex items-center justify-center p-3 sm:p-8）。触发胶囊与展开的悬浮弹出层组成连贯垂直栈，宽度锁定 w-full max-w-[480px]，两者之间留出 8px 悬浮间距。模型行采用舒适的垂直 10px、水平 12px 内边距，等宽微徽章间距 8px。"
radius: "精密微工业几何：弹出层外壳 14px，触发胶囊与搜索框 10px，模型高亮行与分段推理滑道 8px，遥测微徽章 6px，状态指示点与右下角控制胶囊 9999px 全圆角。"
---

# AI 模型路由选择弹出层 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜精密深底** `#090A0F` — 默认深色模式下的纯平统一工作室画布背景（零背景杂讯）
- **悬浮面板石板灰** `#11131B` — 主悬浮弹出层与触发胶囊表层，顶部叠加细微 1px 内高光
- **交互行高亮面** `#191C28` — 悬停、键盘聚焦与选中模型行底色及搜索输入凹槽
- **精密细线描边** `#262A38` — 锐利 1px 弹出层外框、分组分割线与微徽章边框
- **钛白主文字** `#F4F6FB` — 模型名称、激活触发标签及选中分段开关文字
- **冷锌灰辅色** `#8E96AB` — 分组眉标、模型家族副标题、未激活标签页与成本注释
- **电极靛蓝焦点** `#6366F1` — 选中模型标识、推理深度滑块、搜索激活聚焦环及主路由徽章
- **遥测天青** `#22D3EE` — 高吞吐速度徽章图标、上下文窗口强调色及自动回退激活提示
- **翡翠疾速信号** `#34D399` — 路由在线状态点与极速低延迟徽章点缀
- **星标琥珀** `#FBBF24` — 置顶收藏星标图标与前沿推理火花标识

## 字体排版
- **模型标题与触发标签** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **搜索输入、描述文案与控件** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **速度、上下文、成本与快捷键微徽章** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：零装饰居中工作室舞台（min-h-screen flex items-center justify-center p-3 sm:p-8）。触发胶囊与展开的悬浮弹出层组成连贯垂直栈，宽度锁定 w-full max-w-[480px]，两者之间留出 8px 悬浮间距。模型行采用舒适的垂直 10px、水平 12px 内边距，等宽微徽章间距 8px。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码矢量工艺：4 款原创 18x18px 几何内联 SVG 模型家族徽标（Kestrel Labs 菱翼标、Helios Foundry 同心日环、Nordic Compute 切面六棱镜、Aether Open 轨道弧线）搭配 Lucide 图标。零外部图片或真实厂商 Logo。

## 形状与圆角
- 圆角规范：精密微工业几何：弹出层外壳 14px，触发胶囊与搜索框 10px，模型高亮行与分段推理滑道 8px，遥测微徽章 6px，状态指示点与右下角控制胶囊 9999px 全圆角。（规范档位：`full`）

## 动效语言
- 弹出层开合弹簧：点击触发胶囊时以 190ms cubic-bezier(0.22, 1, 0.36, 1) 执行 translateY(-4px -> 0) 与 scale(0.985 -> 1) 平滑显隐（初始默认展开）。
- 能力标签与推理滑块滑动：切换筛选标签（All / Reasoning / Fast / Code / Open）或推理深度档位（Low / Med / High / Max）时，靛蓝微光胶囊在 180ms 内沿滑道平滑滑动。
- 行悬停与键盘顺滑跟随：高亮面随鼠标悬停与方向键焦点在 120ms 内流畅切换，当前选中模型左侧呈现利落 2px 电极靛蓝竖条。
- 置顶星标微弹：点击星标时执行 160ms 缩放弹跳（1 -> 1.18 -> 1）并顺滑更新置顶计数角标。
- 实时遥测读数微光：切换模型或推理深度时，底部 TTFT 与 $/1M 读数伴随 180ms 天青微光轻闪更新。
- 全部动效均遵循 prefers-reduced-motion: reduce，关闭位移与缩放动效同时保留清晰状态反馈。

## 品牌语气
克制精密的光学深色工程美学——深邃分层的石板灰表层叠加 1px 顶部内高光斜角、电极靛蓝聚焦状态与锐利等宽数据。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ai-model-router-selector-popover · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
