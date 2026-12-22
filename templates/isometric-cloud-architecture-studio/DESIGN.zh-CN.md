---
name: "等距云架构工作室"
name_en: "Isometric Cloud Architecture Studio"
colors:
  architectural_paper: "#F6F7FA"
  panel_white: "#FFFFFF"
  systems_ink: "#0F172A"
  packet_cobalt: "#2563EB"
  healthy_emerald: "#059669"
  chaos_crimson: "#DC2626"
typography:
  studio_brand_mark_diagram_headers: { family: "Space Grotesk", weights: [500, 600, 700] }
  node_catalog_inspector_legend_ui: { family: "Inter", weights: [400, 500, 600] }
  qps_p99_ms_monthly_bom_replica_counts_terraform_hcl: { family: "JetBrains Mono", weights: [400, 500] }
spacing: "铺满 1440x900 的全屏架构工作室：顶部 52px 命令栏、左侧 248px 的 18 模块等距目录与区域色板、中央开阔的可平移缩放 2.5D 等距画布（底部悬浮缩放 + 混沌模式 + 数据包流动 + 浅/深色胶囊条），以及右侧 300px 选中服务检查器 / 实时云 BOM / 混沌韧性遥测与 Terraform HCL 抽屉。390x844 移动端将交互式等距画布紧凑排布在上方 46vh，下方以标签页切换模块、混沌与 BOM、Terraform 面板。"
radius: "瑞士技术制图精度：代码与 BOM 卡片 4px、模块瓷砖 6px、模式与混沌切换胶囊 999px。"
---

# 等距云架构工作室 — 设计系统与配色规范

将这套设计系统直接应用到你的现有项目中。本文档仅定义色彩、字体、间距与动效视觉规范；如需从零构建完整站点，请使用中文提示词或英文原版 prompt.md。

## 色彩规范
- **绘图纸白** `#F6F7FA` — 主等距绘图画布底色（默认浅色模式）
- **面板纯白** `#FFFFFF` — 模块目录栏、属性检查卡与成本遥测面板
- **系统墨黑** `#0F172A` — 标题、等距描边轮廓与标签文字
- **流量钴蓝** `#2563EB` — 活跃流量管道、计算类模块与主操作按钮
- **健康翡翠** `#059669` — 容灾弹性路径、正常 SLA 指标与数据库层级
- **混沌深红** `#DC2626` — 注入故障的节点与下游爆炸半径告警

## 字体排版
- **工作室标志与架构图标题** — Space Grotesk（OFL），字重 500/600/700。请自托管字体文件。
- **节点目录、检查器与图例界面** — Inter（OFL），字重 400/500/600。请自托管字体文件。
- **QPS、p99 毫秒延迟、月度 BOM 费用、副本数与 Terraform HCL** — JetBrains Mono（OFL），字重 400/500。请自托管字体文件。

## 间距与圆角
- 间距：铺满 1440x900 的全屏架构工作室：顶部 52px 命令栏、左侧 248px 的 18 模块等距目录与区域色板、中央开阔的可平移缩放 2.5D 等距画布（底部悬浮缩放 + 混沌模式 + 数据包流动 + 浅/深色胶囊条），以及右侧 300px 选中服务检查器 / 实时云 BOM / 混沌韧性遥测与 Terraform HCL 抽屉。390x844 移动端将交互式等距画布紧凑排布在上方 46vh，下方以标签页切换模块、混沌与 BOM、Terraform 面板。
- 圆角：瑞士技术制图精度：代码与 BOM 卡片 4px、模块瓷砖 6px、模式与混沌切换胶囊 999px。

## 动效语言
- 发光数据包沿正交等距管道持续平稳流动（在 prefers-reduced-motion 下干脆暂停）。
- 在混沌容灾模式下点击节点时即刻触发爆炸半径波纹高亮。
- 干脆的等距网格吸附重排与丝滑的明暗画布切换。

## 视觉与图像风格
100% 锐利 30° 2.5D 挤出等距 SVG 架构图、VPC 区域底垫与动态流量粒子流。

## 品牌语气
瑞士建筑技术制图风格：利落的 30° 等距几何、澄澈的层次感、扎实的系统工程严谨度。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/isometric-cloud-architecture-studio · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
