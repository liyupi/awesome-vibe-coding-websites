---
name: "分布式任务队列 Cron 调度器 UI"
name_en: "Distributed Job Queue Cron Scheduler UI"
colors:
  control_obsidian: "#0B0E14"
  console_panel: "#141923"
  panel_border: "#242C3D"
  worker_cobalt: "#3B82F6"
  success_emerald: "#10B981"
  backoff_amber: "#F59E0B"
  dead_letter_coral: "#F43F5E"
  console_chalk: "#F1F5F9"
typography:
  console_title_view_headings: { family: "Space Grotesk", weights: [500, 600, 700] }
  queue_descriptions_tab_labels: { family: "Inter", weights: [400, 500, 600] }
  5_field_cron_expressions_job_ids_latencies_json_payloads: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 桌面端采用舒展的 3 区基础设施控制台布局：232px 左侧队列导航栏 + 吸顶集群遥测顶栏 + 主交互标签工作台（任务队列与死信处理台 | 可视化 Cron 调度构建器 | 工作节点并发监控）；390x844 移动端呈现清爽堆叠导航。"
radius: "利落工程风 8px 卡片、4px 等宽 Cron 字段输入框与清晰状态胶囊。"
---

# 分布式任务队列 Cron 调度器 UI — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **控制台黑曜石** `#0B0E14` — 主全屏基础设施控制台画布
- **面板深岩灰** `#141923` — 队列卡片、任务行、Cron 构建台与 JSON 检查器
- **面板边框蓝灰** `#242C3D` — 锐利 1px 布局分隔线与表格线
- **工作节点钴蓝** `#3B82F6` — 运行中任务、主要触发/保存按钮与当前选中的 Cron 字段
- **成功翡翠绿** `#10B981` — 已完成任务、健康吞吐迷你折线图与合法 Cron 语法徽章
- **退避琥珀黄** `#F59E0B` — 延迟/重试中任务与已暂停队列徽章
- **死信珊瑚红** `#F43F5E` — 失败死信任务、错误堆栈跟踪与非法 Cron 警告
- **控制台粉笔白** `#F1F5F9` — 高对比度任务 ID 与 Cron 表达式字符

## 字体排版
- **控制台标题与视图大标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **队列说明与标签页文案** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **5 字段 Cron 表达式、任务 ID、延迟耗时与 JSON 载荷** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端采用舒展的 3 区基础设施控制台布局：232px 左侧队列导航栏 + 吸顶集群遥测顶栏 + 主交互标签工作台（任务队列与死信处理台 | 可视化 Cron 调度构建器 | 工作节点并发监控）；390x844 移动端呈现清爽堆叠导航。
- 圆角：利落工程风 8px 卡片、4px 等宽 Cron 字段输入框与清晰状态胶囊。

## 动效语言
- 点击“重试任务”或“立即触发运行”时呈现即时任务状态流转动画（平滑从 死信 -> 执行中 -> 已完成，并弹出轻提示反馈）
- 每次按键输入时实时更新 Cron 自然语言翻译并重算未来 8 次触发计划

## 视觉与图像风格
纯 DevOps 遥测界面，包含实时 SVG 每分钟任务吞吐迷你折线图、可视化工作节点并发槽位条，以及语法着色的 JSON 载荷与堆栈跟踪面板。

## 品牌语气
基础设施级可靠性——锐利的黑曜石面板、高对比度状态胶囊与精确等宽遥测数据。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/distributed-job-queue-cron-scheduler-ui · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
