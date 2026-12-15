> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 仓库货位规划履约孪生（Warehouse Slotting Fulfillment Twin）

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 构建一个超复杂、工业瑞士风格的仓库货位规划与履约数字孪生系统，预载 '[FACILITY_NAME]'（[FLEET_LABEL]，[CURRENCY]）。采用清晰的技术石板象牙色（`#F4F6F8`）、蓝图网格线、深工业海军蓝（`#0F1D2E`）、信号琥珀色 AMR（`#EA580C`）、翡翠绿高速区（`#059669`）以及热力拥堵叠加层，在 36×22 米校准仓库网格上运行真正的实时离散事件履约引擎：(1) 实时 A* 最短路径 AMR 仿真（可配置 `4–24` 台自主移动机器人车队，从充电桩生成，通过真实 A* 网格寻路绕过货架前往多 SKU 拣选箱，将拣选周转箱运至出库打包站，显示实时发光的规划路径轨迹、电池 SOC 条，以及点击查看机器人遥测）；(2) 交互式地面与货架货位编辑器（在地图上直接绘制/切换托盘货架、打包站、入库月台、充电桩，或重新分配任意货位的 SKU 流速等级 A/B/C/冷藏，即时 A* 重新寻路和 50 步撤销/重做，外加平滑的 **2D 俯视 ↔ 2.5D 等距投影** 切换！）；(3) 多层运营热力图（`None`、`ABC SKU Velocity`、`Aisle Travel Congestion`、`Pick Distance Cost`）；(4) 一键 **算法 ABC 货位优化器**，计算从每个货架货位到打包站的精确 A* 行驶距离，将 A 类快动品重新分配到成本最低的黄金区货位，并呈现即时的 **优化前后对比记分卡**（平均拣选距离 m、每小时拣选量、车队利用率 %、每单成本 `$`、年化节省 `$`！）；(5) 4 种完整设施拓扑（高速电商枢纽、冷链杂货微型履约中心、越库服装中心、窄巷道零件仓库）+ 实时订单波次流 + 同步 SVG 吞吐量与拥堵图表；以及 (6) 真正的离线导出（CSV 货位规划与 KPI 摘要、矢量设施地图 `.svg`、JSON 孪生保存/加载，以及 `@media print` 高管运营报告 PDF）。

- 受众：供应链总监、仓库工程师、3PL 运营商、工业机器人初创企业和物流 SaaS 团队。
- 目标：让运营人员观看实时 A* 拣选机器人、查看巷道拥堵热力图，并点击“优化货位”实时观察吞吐量跃升，从而在 5 秒内展示无可辩驳的商业 ROI。
- 基调：干净的瑞士工业工程精度、明亮的日光运营可读性、零科幻杂乱。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 在 vite.config.ts 中配置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符集的 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/ 下架构 14+ 个模块化 TypeScript 文件（warehouseTypes.ts、astar.ts 真正的 A* 寻路器，带从打包站预计算的距离场、simEngine.ts 离散事件订单波次生成器、AMR 状态机 Idle->Picking->Delivering->Charging、通道拥堵热量累加器、slottingOptimizer.ts 真实的贪心/最优 ABC 分配，最小化期望加权 A* 拣选距离并给出精确的前后指标）、src/presets/（facilities.ts 包含 4 个不同的真实仓库平面图，故意以次优货位分配开始，以便优化器带来戏剧性的可见收益！）、src/store/（twinStore.ts 带 50 步撤销/重做）、src/components/（TopBar.tsx、WarehouseCanvas.tsx 支持清晰高 DPI 的 2D 俯视和 2.5D 等距挤出货架/AMR、ControlRail.tsx、TelemetryDeck.tsx、OrderQueueDrawer.tsx、OptimizerModal.tsx）以及 src/exporters/（exportTwin.ts）。
  - 在 WarehouseCanvas.tsx 中，渲染清晰的建筑通道标签（`A1..A12`）、按 SKU 速度等级着色的货架隔间、带发光路径带和状态指示器的动画方向性 AMR 吊舱、月台编号，以及平滑 60fps 的半透明拥堵热力图块（尊重 prefers-reduced-motion，提供步进控制）。
  - 确保主按钮 'Optimize ABC Slotting' 实时执行真正的数学重新货位分配，可见地将发光的 Class-A 隔间移入打包站附近的黄金区域，并在 KPI 面板中固定一个清晰的前后 ROI 差值徽章（`-34% Travel · +28% Picks/Hr`）！
  - 实现真正的离线导出：CSV 货位清单和 KPI 日志、独立的 `.svg` 设施布局图、JSON 孪生保存/加载，以及 `@media print` 执行运营报告 PDF。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端以及 prefers-reduced-motion 下，跨 2D 和等距视图、全部 4 个设施、热力图开关、一键 ABC 货位优化器、车队滑块和导出功能进行彻底验证，零控制台错误。

## 变量
- [BRAND] — 物流平台名称（默认："StrataOps Twin"）。虚构的仓库仿真平台
- [FACILITY_NAME] — 默认配送中心（默认："Hub-04 E-Commerce DC"）。初始加载的履约中心名称
- [FLEET_LABEL] — 活跃车队徽章（默认："12 Autonomous AMRs"）。活跃 AMR 车队的摘要标签
- [CURRENCY] — 成本模型货币（默认："USD"）。用于每次拣选成本与 ROI 节省的货币代码
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/warehouse-slotting-fulfillment-twin（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/warehouse-slotting-fulfillment-twin?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
