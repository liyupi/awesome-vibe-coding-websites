> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 仓库货位优化履约数字孪生

请严格按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的内容；其余所有细节保持不变。

## 简介
为 [BRAND] 打造一座极高复杂度、瑞士工业美学风格的**仓库货位优化与履约数字孪生系统**，预载「[FACILITY_NAME]」（[FLEET_LABEL]，计价币种 [CURRENCY]）。界面采用清爽的技术岩灰象牙白（`#F4F6F8`）、工程网格线、深邃工业海军蓝（`#0F1D2E`）、信号橙 AMR 机器人（`#EA580C`）、翡翠绿高频黄金拣选区（`#059669`）以及热力拥堵叠加层，在经过校准的 36×22 米仓库网格上运行真正的实时离散事件履约仿真引擎：(1) 实时 A* 最短路径 AMR 机器人仿真（可配置 `4–24` 台自主移动机器人从充电位出发，通过真实 A* 网格寻路绕行货架前往多 SKU 拣选货位，运送已拣料箱至出库打包台，实时渲染发光规划路径轨迹、电量 SOC 进度条，并支持点击查看单车遥测详情）；(2) 交互式场地与货位规划编辑器（直接在地图上绘制/切换托盘货架、打包台、入库月台、充电位，或重新指派任意货位的 SKU 周转等级 A/B/C/冷链，即时触发 A* 路径重算并支持 50 步撤销/重做，更有丝滑的 **2D 俯视平面 ↔ 2.5D 等轴测立体投影**切换！）；(3) 多图层运营热力图（`无`、`ABC 周转速率`、`巷道通行拥堵度`、`拣选行走距离成本`）；(4) 一键**算法级 ABC 货位优化器**——精确计算每个货位到打包台的 A* 行走距离，将 A 类高频爆品自动重排至成本最低的黄金区货位，并即时呈现**优化前后对比评分卡**（平均拣选距离 m、每小时拣选件数、车队利用率 %、单笔订单成本与年化节省金额！）；(5) 4 套完整仓储拓扑预设（高频电商履约中心、生鲜冷链前置仓、越库服装分拨中心、窄巷道备件库）+ 实时订单波次流 + 同步 SVG 吞吐量与拥堵曲线图；以及 (6) 真实离线导出能力（CSV 货位调整方案与 KPI 汇总、矢量库区平面图 `.svg`、JSON 数字孪生保存/载入，以及 `@media print` 高管运营分析报告 PDF）。

- 目标受众：供应链总监、仓储规划工程师、第三方物流运营商、工业机器人创业团队及物流 SaaS 产品团队。
- 目标：在 5 秒内展现无可争议的商业 ROI——让运营人员直观目睹 A* 拣选机器人实时穿行、识别巷道拥堵热力，并点击「优化货位」亲眼见证吞吐量实时跃升。
- 语气与氛围：洁净的瑞士工业工程精度、通透明亮的日间运营可读性，拒绝浮夸科幻杂讯。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符集 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在以下目录架构 14 个以上模块化 TypeScript 文件：src/engine/（warehouseTypes.ts；astar.ts 真实 A* 寻路器并支持基于打包台的距离场预计算；simEngine.ts 离散事件订单波次生成器、AMR 状态机 Idle->Picking->Delivering->Charging 及巷道拥堵热力累加器；slottingOptimizer.ts 真实贪心/最优 ABC 货位分配算法，以最小化加权期望 A* 拣选距离并输出精确优化前后指标）、src/presets/（facilities.ts 包含 4 套刻意预设为次优货位分布的真实仓库平面图，确保点击优化器后产生肉眼可见的显著增益！）、src/store/（twinStore.ts 支持 50 步撤销/重做）、src/components/（TopBar.tsx、WarehouseCanvas.tsx 同时支持高 DPI 2D 俯视图与 2.5D 等轴测立体挤出货架/AMR、ControlRail.tsx、TelemetryDeck.tsx、OrderQueueDrawer.tsx、OptimizerModal.tsx）以及 src/exporters/（exportTwin.ts）。
  - 在 WarehouseCanvas.tsx 中以流畅 60fps 渲染锐利的建筑巷道编号（`A1..A12`）、按 SKU 周转等级分色的货架仓位、带发光路径丝带与状态指示灯的定向动态 AMR 车体、月台编号以及半透明拥堵热力瓦片（遵循 prefers-reduced-motion 并提供单步控制）。
  - 确保核心按钮「优化 ABC 货位」执行真实实时数学重排，让高亮 A 类货位肉眼可见地聚拢至靠近打包台的黄金区，并在 KPI 面板上固定呈现锐利的优化前后 ROI 增量徽章（`-34% 行走距离 · +28% 拣选/小时`）！
  - 实现真实离线导出：CSV 货位清单与 KPI 日志、独立 `.svg` 库区平面图、JSON 孪生体保存/加载，以及 `@media print` 高管运营分析报告 PDF。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 全面验证 2D 与等轴测视图、全部 4 套仓型、热力图切换、一键 ABC 货位优化器、车队规模滑块及导出功能，确保零控制台报错。

## 变量
- [BRAND] — 物流仿真平台名称（默认值："层域智仓孪生"）。虚构仓库数字孪生仿真平台
- [FACILITY_NAME] — 默认履约中心名称（默认值："华东 04 号电商履约中心"）。初始载入的履约仓库名称
- [FLEET_LABEL] — 活跃车队徽章（默认值："12 台自主 AMR 拣选车"）。当前 AMR 车队摘要标签
- [CURRENCY] — 成本模型币种（默认值："CNY"）。单件拣选成本与 ROI 节省金额计价币种代码
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/warehouse-slotting-fulfillment-twin（默认值：yes；删除此行即可移除）

以下「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写每一处标题、段落、标签与画面文案。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/warehouse-slotting-fulfillment-twin?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
