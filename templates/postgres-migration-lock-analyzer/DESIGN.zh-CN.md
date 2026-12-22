---
name: "Postgres 迁移锁分析器"
name_en: "Postgres Migration Lock Analyzer"
colors:
  crisp_ledger_alabaster: "#F8FAFC"
  pure_console_white: "#FFFFFF"
  deep_slate_ink: "#0F172A"
  lock_danger_crimson: "#DC2626"
  safe_concurrent_emerald: "#059669"
  caution_amber: "#D97706"
typography:
  swiss_engineering_headings_badges_risk_explanations_labels: { family: "Inter", weights: [400, 500, 600, 700] }
  sql_statements_lock_modes_qps_blast_radius_ms_durations: { family: "JetBrains Mono", weights: [400, 500, 600] }
spacing: "利落的 12 列瑞士系统控制台，在 1440x900 桌面端完整容纳 SQL 编辑器 + 风险诊断 + 锁时间轴；在 390x844 移动端切换为分页签纵向布局。"
radius: "精密 6px 容器圆角与 4px 锁模式胶囊标签。"
---

# Postgres 迁移锁分析器 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **利落账本雪白** `#F8FAFC` — 主日光瑞士工作台背景
- **纯净控制台白** `#FFFFFF` — SQL 编辑器、锁兼容矩阵、时间轴 SVG 与安全重写面板
- **深岩板墨** `#0F172A` — 主等宽 SQL 文字、标题与边框
- **锁危警示红** `#DC2626` — ACCESS EXCLUSIVE 锁隐患、被阻塞的业务流量条与宕机风险
- **并发安全翠** `#059669` — SHARE UPDATE EXCLUSIVE 安全操作与已验证的零停机重写
- **警告琥珀** `#D97706` — SHARE 锁警告（阻塞写入）与缺少 lock_timeout 提醒

## 字体排版
- **瑞士工程标题、徽章、风险说明与标签** — Inter（OFL），字重 400/500/600/700。请自托管字体文件。
- **SQL 语句、锁模式、QPS 影响半径、毫秒耗时** — JetBrains Mono（OFL），字重 400/500/600。请自托管字体文件。

## 间距与圆角
- 间距：利落的 12 列瑞士系统控制台，在 1440x900 桌面端完整容纳 SQL 编辑器 + 风险诊断 + 锁时间轴；在 390x844 移动端切换为分页签纵向布局。
- 圆角：精密 6px 容器圆角与 4px 锁模式胶囊标签。

## 动效语言
- 交互式播放头扫过锁队列争用时间轴 SVG，实时展示涌入的 SELECT/INSERT/UPDATE 请求如何在等待中的 ACCESS EXCLUSIVE DDL 语句之后排起长队
- 危险 SQL 与生成的扩展-收缩安全 SQL 之间的即时对比切换

## 视觉与图像风格
纯瑞士技术矢量图形：Postgres 锁兼容性矩阵、交互式锁队列争用时间轴 SVG 与影响半径仪表盘。

## 品牌语气
权威严谨的瑞士系统工程清晰感——利落的雪花石膏白画布、外科手术般精准的深红/翡翠绿风险语义、等宽 SQL 精确排版，杜绝一切暗黑霓虹噱头。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/postgres-migration-lock-analyzer · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
