---
name: "可视化 AI 智能体工作流构建器"
name_en: "Visual AI Agent Workflow Builder"
colors:
  graphite_canvas: "#0D1017"
  panel_obsidian: "#131822"
  node_surface: "#1A202E"
  emerald_signal: "#22C55E"
  cyan_data_link: "#38BDF8"
  amber_branch: "#F59E0B"
  soft_rose_alert: "#F43F5E"
  grid_hairline: "#242C3D"
typography:
  studio_brand_workflow_title_and_modal_headers: { family: "Space Grotesk", weights: [600, 700] }
  node_titles_inspector_fields_and_template_selector: { family: "Inter", weights: [400, 500, 600] }
  node_ids_prompt_variables_latency_ms_token_counts_and_json_trace_payloads: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "1440x900 全视口桌面端工作室框架：顶部 52px 指挥栏、左侧 236px 节点组件库与模板栏、中央宽阔点阵画布（下方内嵌 176px 实时执行追踪条）以及右侧 336px 节点检视器。在 390x844 移动端平滑切换为三段式分页工作室（「画布」「检视器」「追踪日志」），确保每个面板都宽敞且无溢出。"
radius: "利落工程几何感：工作流节点 12px、检视器卡片与按钮 8px、端口锚点与状态胶囊 999px。"
---

# 可视化 AI 智能体工作流构建器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **石墨画布灰** `#0D1017` — 主全出血点阵网格工作流画布背景
- **黑曜石面板** `#131822` — 顶部工具栏、节点面板、右侧检视器与追踪日志抽屉
- **节点表层灰** `#1A202E` — 可拖拽节点卡片与 JSON 载荷代码块
- **翡翠信号绿** `#22C55E` — 「运行工作流」主按钮、执行完成状态与输出节点强调色
- **青色数据链** `#38BDF8` — 曲线 SVG 连线、实时信号流光点、LLM 提示词与触发器强调色
- **琥珀分支黄** `#F59E0B` — 条件分支与人工审批节点顶栏及决策边颜色
- **柔玫红告警** `#F43F5E` — 否/升级分支标签与删除操作警示色
- **网格细线** `#242C3D` — 锐利 1px 边框与画布点阵圆点

## 字体排版
- **工作室品牌、工作流标题与弹窗标题** — Space Grotesk（OFL），字重 600/700。请自托管字体文件。
- **节点标题、检视器表单项与模板选择器** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **节点 ID、提示词变量、毫秒延迟、Token 计数与 JSON 追踪载荷** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 全视口桌面端工作室框架：顶部 52px 指挥栏、左侧 236px 节点组件库与模板栏、中央宽阔点阵画布（下方内嵌 176px 实时执行追踪条）以及右侧 336px 节点检视器。在 390x844 移动端平滑切换为三段式分页工作室（「画布」「检视器」「追踪日志」），确保每个面板都宽敞且无溢出。
- 圆角：利落工程几何感：工作流节点 12px、检视器卡片与按钮 8px、端口锚点与状态胶囊 999px。

## 动效语言
- 跟手顺滑的指针节点拖拽，配合实时三次贝塞尔 SVG 连线动态重绘。
- 分步执行工作流期间，发光青色信号脉冲沿当前激活的 SVG 路径流动（在 prefers-reduced-motion 模式下切换为即时状态高亮）。

## 视觉与图像风格
纯粹的交互式工程节点图界面：自定义点阵网格 SVG 画布、带方向箭头的清晰贝塞尔连线、微光端口插槽、带迷你状态徽章的分色节点头部，以及语法着色的 JSON 执行追踪卡片。

## 品牌语气
极客工程感、手术刀般精准、灵敏迅捷的精密工作室工艺质感。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/visual-ai-agent-workflow-builder · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
