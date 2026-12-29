---
name: "实时特性开关与 A/B 实验 SaaS 官网"
name_en: "Realtime Feature Flag Experiment SaaS"
rounded: "full"
colors:
  obsidian_ground: "#06090F"
  carbon_console_surface: "#0C121D"
  elevated_slate_panel: "#131C2B"
  signal_cyan: "#22D3EE"
  emerald_lift: "#10B981"
  crimson_rollback: "#F43F5E"
  guardrail_amber: "#F59E0B"
  frost_primary_ink: "#F1F5F9"
  steel_secondary_ink: "#94A3B8"
  precision_hairline: "#1E293B"
typography:
  precision_geometric_display_sans_for_headlines_section_titles_and_pricing_numbers: { family: "Space Grotesk", weights: [500, 600, 700] }
  crisp_ui_and_editorial_body_sans_for_copy_controls_and_faq: { family: "Inter", weights: [400, 500, 600, 700] }
  technical_monospace_for_flag_keys_hash_buckets_latency_metrics_json_rules_and_sdk_snippets: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "最大宽度 1320px 的工程感容器，桌面端 24px / 移动端 16px 外边距，锐利 1px #1E293B 边框，首屏背后铺设克制的 48px 战术微点阵背景，桌面端 96px / 移动端 60px 纵向节奏，严格保障 1440px 与 390px 视口均实现 0px 横向溢出。"
radius: "精密仪表圆角体系：主交互控制台外框采用 14px，卡片与代码窗采用 10px，按钮与输入框采用 8px，状态胶囊与环境芯片采用 999px。"
---

# 实时特性开关与 A/B 实验 SaaS 官网 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **黑曜底色** `#06090F` — 具备深邃工程对比度的主暗色视口画布
- **碳黑控制台面** `#0C121D` — 主卡片、交互式灰度控制台、SDK 代码窗与定价面板背景
- **抬升岩板层** `#131C2B` — 嵌套遥测读数卡、激活态分段控件与弹窗表面
- **信号青光** `#22D3EE` — 品牌发光主强调色，用于放量滑块轨道、激活 SDK 标签、边缘中继脉冲与主按钮光晕
- **翡翠增益绿** `#10B981` — 健康开关态、正向转化提升置信带、护栏校验通过与熔断待命态
- **绯红熔断红** `#F43F5E` — 紧急熔断触发状态、注入故障后的错误率飙升曲线与 SLA 越界告警
- **护栏琥珀** `#F59E0B` — 金丝雀预警徽章、样本比例失衡阈值线与分阶段队列标识
- **霜白主文字** `#F1F5F9` — 高对比标题、代码键值与 KPI 数字（黑曜底色上达 WCAG AAA）
- **钢灰次文字** `#94A3B8` — 说明正文、图表坐标刻度与表格元数据（符合 WCAG AA）
- **精密细边框** `#1E293B` — 1px 结构卡片边框、图表参考网格与代码编辑器分隔线

## 字体排版
- **主标题、区块标题与定价数字使用的精密几何展示无衬线体** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **正文、控件与问答使用的锐利界面无衬线体** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **开关 Key、哈希分桶值、延迟指标、JSON 规则与 SDK 代码使用的技术等宽体** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：最大宽度 1320px 的工程感容器，桌面端 24px / 移动端 16px 外边距，锐利 1px #1E293B 边框，首屏背后铺设克制的 48px 战术微点阵背景，桌面端 96px / 移动端 60px 纵向节奏，严格保障 1440px 与 390px 视口均实现 0px 横向溢出。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 锐利纯代码交互式 SVG 遥测折线图、贝叶斯后验密度分布图、边缘流式拓扑架构图、确定性哈希流图与 Lucide 图标。零外部图片或 CDN 请求。

## 形状与圆角
- 圆角规范：精密仪表圆角体系：主交互控制台外框采用 14px，卡片与代码窗采用 10px，按钮与输入框采用 8px，状态胶囊与环境芯片采用 999px。（规范档位：`full`）

## 动效语言
- 首屏控制台后方铺设克制的青绿径向光晕网格，绝不遮挡正文可读性
- 600ms 持续滚动的实时遥测节拍器驱动 SVG 转化率与错误率曲线平滑推进，拖动放量滑块、注入故障尖峰或拉下熔断开关时毫秒级即时响应（配备暂停/实时切换按钮）
- 触觉清晰的熔断开关切换过渡（200ms），令控制台边框光环与状态灯在翡翠绿（#10B981）与绯红（#F43F5E）间切换，并弹出 18ms 全网回滚确认横幅
- SDK 语言标签与贝叶斯指标切换器间的顺滑高亮滑动过渡（180ms ease-out）
- 边缘流式拓扑 SVG 路径上持续流动的数据包脉冲光点（在 prefers-reduced-motion 下优雅静止）

## 品牌语气
精准、坦诚、开发者原生且数据驱动——杜绝空洞营销词汇，用具体毫秒延迟、确定性哈希计算与干脆代码片段说话。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/realtime-feature-flag-experiment-saas · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
