---
name: "AI 智能体工具调用追踪时间轴卡片组件"
name_en: "AI Agent Tool Trace Timeline Card"
rounded: "full"
colors:
  deep_studio_obsidian: "#070A10"
  bento_terminal_surface: "#0C1018"
  recessed_console_well: "#080B11"
  structural_hairline_slate: "#1C2332"
  terminal_frost_primary: "#F1F5F9"
  console_slate_muted: "#8592A6"
  telemetry_sky_cyan: "#38BDF8"
  schema_iris_violet: "#A78BFA"
  query_amber_gold: "#F59E0B"
  patch_verify_emerald: "#10B981"
typography:
  card_header_status_task_prompt_summary_controls_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  category_chips_step_subtitles_json_tabs_chrome_buttons: { family: "Inter", weights: [400, 500, 600] }
  tool_identifiers_proportional_latency_token_pills_json_payloads_tsx_code: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #070A10 上将单一结构化 AI 智能体工具追踪卡片严格居中并保留充裕深邃曜石留白。1440x900 桌面端卡片宽 680px（max-w-[680px]），含 58px 顶栏、50px 三格 Bento 遥测条、五条 50px 工具调用行（配 176px 瀑布轨道列）与默认展开的 ~164px JSON 检视面板（总高约 560px）。390x844 移动端在 calc(100vw - 24px) 内紧凑排布，瀑布轨道折行至工具名下方，JSON 框内部横向滚动且页面 0px 横向溢出。右下角舞台控件距边 16px（bottom-4 right-4）。"
radius: "Bento 终端追踪主卡片 20px，凹陷 JSON 检视面板 12px，重放按钮、状态/耗时/Token 胶囊与瀑布条 9999px，类别微徽章 6px，右下角舞台控件胶囊 9999px，Controls 浮层 16px，Code 抽屉左侧 14px。"
---

# AI 智能体工具调用追踪时间轴卡片组件 — 设计系统与配色规范

## 概述
将这套设计系统直接应用到你的现有项目中。本文档遵循标准 DESIGN.md 规范，定义色彩、字体、间距、层级、圆角与动效语言；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **深邃摄影棚曜石黑** `#070A10` — 满屏 100dvh 均一纯色摄影棚画布底色，零渐变或网格纹样
- **Bento 终端卡片表层** `#0C1018` — 居中 AI 智能体追踪卡片主容器表面，配细腻顶部镜面内高光
- **凹陷控制台槽底** `#080B11` — Bento 遥测指标条底色、瀑布条滑槽与展开态 JSON 检视面板底面
- **结构细线石板灰** `#1C2332` — 1px 卡片外框、Bento 单元格分隔线、时间轴主脊与舞台胶囊边框
- **终端霜白高对比字** `#F1F5F9` — 高对比度工具函数名、主遥测读数与激活态重放按钮文字
- **控制台静默灰** `#8592A6` — 任务提示副文案、步骤摘要、刻度文字与未选中标签色
- **遥测天青蓝** `#38BDF8` — parse_intent 瀑布条、JSON 属性键高亮、重放游标脉冲与聚焦环
- **结构鸢尾紫** `#A78BFA` — inspect_schema 瀑布条、READ 徽章浅底与 JSON 布尔/空值高亮
- **查询琥珀金** `#F59E0B` — query_metrics 瀑布条、EXEC 徽章浅底与 JSON 数值字面量高亮
- **补丁校验翠绿** `#10B981` — synthesize_patch 与 verify_types 瀑布条、通过状态对勾与 JSON 字符串高亮

## 字体排版
- **卡片顶栏状态、任务摘要与 Controls 浮层标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **类别微徽章、步骤说明、JSON 切换标签与舞台控件按钮** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **工具函数标识、等比耗时/Token 胶囊、JSON 载荷与 TSX 代码** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与布局
- 间距系统：全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #070A10 上将单一结构化 AI 智能体工具追踪卡片严格居中并保留充裕深邃曜石留白。1440x900 桌面端卡片宽 680px（max-w-[680px]），含 58px 顶栏、50px 三格 Bento 遥测条、五条 50px 工具调用行（配 176px 瀑布轨道列）与默认展开的 ~164px JSON 检视面板（总高约 560px）。390x844 移动端在 calc(100vw - 24px) 内紧凑排布，瀑布轨道折行至工具名下方，JSON 框内部横向滚动且页面 0px 横向溢出。右下角舞台控件距边 16px（bottom-4 right-4）。
- 响应式要求：保持桌面与 390px 移动端阅读呼吸感与零横向溢出。

## 层级与景深
- 界面层次：优先通过表面明暗对比、1px 细描边与克制的环境光影区分背景、卡片与浮层。
- 视觉与图像风格：100% 代码精密渲染的暗色 Bento 终端 UI 几何、带细微刻度线的等比 SVG/CSS 耗时瀑布条、自定义语法高亮 JSON 检视器与 Lucide 矢量图标（零照片、零第三方商标、零外部网络资源）。

## 形状与圆角
- 圆角规范：Bento 终端追踪主卡片 20px，凹陷 JSON 检视面板 12px，重放按钮、状态/耗时/Token 胶囊与瀑布条 9999px，类别微徽章 6px，右下角舞台控件胶囊 9999px，Controls 浮层 16px，Code 抽屉左侧 14px。（规范档位：`full`）

## 动效语言
- 60fps 重放追踪瀑布播放：点击「重放追踪」后 5 条工具瀑布条按序以 60fps 从左向右平滑扫动并带微亮前沿，同步实时滚算累计延迟（0ms -> 784ms）与 Token 数（0 -> 2,480 tok）。
- 时间轴状态节点演进：重放期间步骤节点由排队空心点 -> 天青色运行脉冲环 -> 翠绿对勾锁止顺滑切换。
- 丝滑手风琴 JSON 抽屉展开：点击任意工具行在 220ms cubic-bezier(0.22, 1, 0.36, 1) 内平滑展开或折叠语法高亮 JSON 面板，同步旋转箭头。
- 利落 Input/Output JSON 标签切换：140ms 交叉淡变切换输入与输出语法高亮视图，配一键复制 JSON 即时反馈。
- 手势门控 Web Audio 遥测微响：重放中每步锁定时响起清脆终端微滴答，5/5 通过时伴随柔和双音完成和弦，遵循静音与 prefers-reduced-motion。

## 品牌语气
锋利克制的暗色 Bento 终端工程美学——秩序严谨、极易扫读、微光通透且零冗余装饰。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/ai-agent-tool-trace-timeline-card · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
