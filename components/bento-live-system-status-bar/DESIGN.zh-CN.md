---
name: "便当盒实时系统状态栏"
name_en: "Bento Live System Status Bar"
rounded: "full"
colors:
  pure_obsidian_stage: "#070A10"
  bento_graphite_shell: "#0E131D"
  bento_inset_cell: "#131A27"
  slate_hairline_border: "#212B3D"
  telemetry_frost_ink: "#F1F5F9"
  instrument_mist_slate: "#8A96AC"
  live_emerald_beacon: "#10B981"
  mint_telemetry_highlight: "#34D399"
  degraded_amber_signal: "#F59E0B"
  incident_rose_signal: "#F43F5E"
typography:
  operational_headline_region_tabs_drawer_headers: { family: "Plus Jakarta Sans", weights: [500, 600, 700] }
  service_scope_caption_tooltip_incident_summary_incident_log_body: { family: "Inter", weights: [400, 500, 600] }
  tabular_uptime_p95_latency_relative_day_offsets_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全屏 100dvh 居中弹性舞台，将一枚紧凑暗色 Bento 遥测卡片正中置于充裕的 #070A10 黑曜石留白之中。桌面端宽 clamp(500px, 44vw, 592px)，外内边距 20px，Bento 格间距 12px，内嵌格内边距 14px，可点目标 >=40px；390x844 手机端宽 calc(100vw - 24px)、内边距 14px、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。"
radius: "Bento 外壳 22px 圆角配 1px 极细边框；内部 Bento 子格（60 天条面板、微指标格、事件抽屉）14px 圆角；悬浮提示卡 12px 圆角；60 根日胶囊、状态信标、区域切换器与右下角控制胶囊均为 9999px 全胶囊圆角。"
---

# 便当盒实时系统状态栏 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **纯黑曜石画布** `#070A10` — 默认 100dvh 均匀纯色舞台画布背景
- **石墨便当主壳** `#0E131D` — 居中主状态遥测卡片外壳与悬浮提示卡底色
- **内嵌便当格** `#131A27` — 60 天胶囊条凹槽面板、微指标便当格与区域分段轨道底色
- **板岩细线边框** `#212B3D` — 锐利 1px 结构便当边框、选中标签环与分隔线
- **冰霜遥测白** `#F1F5F9` — 状态主标题、等宽指标读数与当前区域标签文字（对比度 >15:1）
- **仪表雾岩灰** `#8A96AC` — 服务副标题、60 天坐标轴文案、延迟单位与未选标签（对比度 >6:1）
- **实时翡翠信标** `#10B981` — 脉冲运行状态信标、健康状态 60 天胶囊与实时扩散光环
- **薄荷高光峰** `#34D399` — 悬停健康胶囊提亮发光与可用率高亮徽章
- **降级琥珀信号** `#F59E0B` — 延迟升高日期胶囊与轻微降级状态徽章
- **故障玫瑰信号** `#F43F5E` — 短暂局部波动胶囊高亮与模拟故障告警状态

## 字体排版
- **运行状态标题、区域标签与抽屉标题** — Plus Jakarta Sans（OFL），字重 500/600/700。请自托管字体文件。
- **服务范围副标、悬浮提示事件摘要与事件日志正文** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **等宽可用率 %、p95 延迟、相对天数偏移与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全屏 100dvh 居中弹性舞台，将一枚紧凑暗色 Bento 遥测卡片正中置于充裕的 #070A10 黑曜石留白之中。桌面端宽 clamp(500px, 44vw, 592px)，外内边距 20px，Bento 格间距 12px，内嵌格内边距 14px，可点目标 >=40px；390x844 手机端宽 calc(100vw - 24px)、内边距 14px、0px 水平溢出；右下角控制胶囊固定于 16px 边距（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 纯代码绘制 Bento 卡片材质、雕塑感 60 天 CSS/SVG 状态胶囊、呼吸翡翠绿信标与 Lucide 矢量图标——零位图图片、外部字体或远程 URL。

## 形状与圆角
- 圆角规范：Bento 外壳 22px 圆角配 1px 极细边框；内部 Bento 子格（60 天条面板、微指标格、事件抽屉）14px 圆角；悬浮提示卡 12px 圆角；60 根日胶囊、状态信标、区域切换器与右下角控制胶囊均为 9999px 全胶囊圆角。（规范档位：`full`）

## 动效语言
- 发光翡翠绿运行信标：平滑 2.4s 径向脉冲环严格收敛在状态点 20px 半径内（prefers-reduced-motion 下定格为柔和常亮光晕）。
- 60 天胶囊悬停与悬浮提示卡：150ms 清脆弹性纵向抬升（1.0 -> 1.14）与亮度微晕，同步触发 140ms 平滑定位精密提示卡片。
- 区域标签切换：220ms cubic-bezier(0.22, 1, 0.36, 1) 滑动高亮胶囊，跨 US-East、EU-Central 与 AP-Tokyo 平滑更新读数与胶囊状态。
- 可展开事件日志抽屉：240ms 平滑 CSS 网格行手风琴在卡片底部展开，伴随箭头旋转阻尼反馈。
- 减弱动态兼容：遵循 prefers-reduced-motion: reduce，停用信标脉冲动画并将过渡切换为干脆的即时淡入淡出。

## 品牌语气
手术刀般精准、克制沉稳、暗黑黑曜石精密感、静谧运维信赖感与极简 Bento 秩序美学。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/bento-live-system-status-bar · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
