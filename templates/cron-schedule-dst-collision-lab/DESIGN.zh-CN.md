---
name: "Cron 调度与夏令时冲突实验室"
name_en: "Cron Schedule & DST Collision Lab"
colors:
  clean_ledger_alabaster: "#F8FAFC"
  pure_console_white: "#FFFFFF"
  deep_slate_ink: "#0F172A"
  safe_utc_emerald: "#059669"
  dst_hazard_amber: "#D97706"
  overlap_collision_crimson: "#DC2626"
typography:
  swiss_engineering_headings_humanized_english_sentences_badges: { family: "Inter", weights: [400, 500, 600, 700] }
  5_field_cron_tokens_15_2_utc_offsets_yaml_durations: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "1440x900 桌面端采用利落的 12 列瑞士系统控制台，完整容纳 Cron 构建器 + 夏令时风险卡片 + 24 小时集群甘特图 SVG；390x844 移动端切换为清爽的纵向标签视图。"
radius: "精密的 6px 卡片与 4px Cron 字段筹码。"
---

# Cron 调度与夏令时冲突实验室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **洁净账本雪花白** `#F8FAFC` — 日光瑞士风工作区主背景
- **纯白控制台** `#FFFFFF` — Cron 编辑器、夏令时审计卡片、甘特图 SVG 与 YAML 导出器
- **深石板墨黑** `#0F172A` — 等宽 Cron 主字段、标题与锐利网格线
- **安全 UTC 翡翠绿** `#059669` — 无夏令时风险的调度、UTC 推荐方案与合法语法状态
- **夏令时隐患琥珀橙** `#D97706` — 春季拨快跳过执行与秋季拨慢重复执行告警
- **重叠冲突绯红** `#DC2626` — 语法错误与集群并发踩踏时间窗口

## 字体排版
- **瑞士工程标题、自然语言转译句与徽章** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **5 字段 Cron 词元 `15 2 * * *`、UTC 偏移、YAML 与耗时** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：1440x900 桌面端采用利落的 12 列瑞士系统控制台，完整容纳 Cron 构建器 + 夏令时风险卡片 + 24 小时集群甘特图 SVG；390x844 移动端切换为清爽的纵向标签视图。
- 圆角：精密的 6px 卡片与 4px Cron 字段筹码。

## 动效语言
- 每次按键即时重新解析、字段分段焦点高亮（`分钟 | 小时 | 日期 | 月份 | 星期`），并同步重算甘特图并发峰值
- 一键「切换至安全 UTC 并错峰分钟」自动修复，将风险徽章从琥珀橙/绯红流畅过渡为翡翠绿

## 视觉与图像风格
纯粹瑞士技术矢量图形：交互式 24 小时多任务集群并发重叠甘特图 SVG 与夏令时切换时间轴。

## 品牌语气
日光瑞士可靠性清晰感——洁净雪花白画布、精准的翡翠绿/琥珀橙/绯红风险标记、等宽对齐调度表，摒弃浮夸暗黑霓虹。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/cron-schedule-dst-collision-lab · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
