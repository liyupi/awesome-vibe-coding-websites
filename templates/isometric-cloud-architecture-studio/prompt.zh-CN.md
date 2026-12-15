> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 等距云架构工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 构建一个清晰、可直接发布的 2.5D 等距云与微服务架构工作室，预加载 '[BLUEPRINT_NAME]'（[TRAFFIC_TARGET]，[CURRENCY]）。风格仿照 Stripe/Vercel 时代的建筑技术专著，采用温暖的制图象牙白（`#F6F7FA`）搭配清晰的 30° 挤出等距平面、建筑墨色（`#0F172A`）、主流量钴蓝（`#2563EB`）、健康祖母绿（`#059669`）、AI GPU 琥珀色（`#D97706`）和故障爆炸半径绯红（`#DC2626`）——外加一键切换的 Obsidian 深色蓝图主题！功能包括：(1) 真正的 30° 等距 SVG 投影引擎，具备正确的 Z 深度画家排序、半透明挤出的 VPC / Region / Availability-Zone 基础垫板、18 个定制的厂商中立 2.5D 挤出服务块（Edge CDN、API Gateway、L7 Load Balancer、Kubernetes Cluster、AI GPU Inference Pool、Serverless Edge Worker、Primary Relational DB、Read Replica、In-Memory Cache、Event Stream Bus、Object Storage、Vector Database、Secrets Vault、Metrics/Tracing Stack、CI/CD Runner、Queue Worker、WAF Firewall、DNS Router），支持点击添加、网格吸附拖拽重新定位、节点间边缘连线、标签/副本/规格编辑，以及 50 步撤销/重做；(2) 实时动画流量流与延迟引擎，沿正交等距管道动画显示发光的请求数据包，速率与全局 **峰值 QPS 流量滑块（`1K–100K req/s`）** 成正比，并显示每条链路的协议徽章（`gRPC`、`HTTPS`、`SQL`、`Stream`）；(3) **交互式混沌与故障转移爆炸半径模拟器**——切换混沌模式并点击任意节点将其切换为 `FAILED`；实时 BFS 图依赖分析器会立即以绯红（`Degraded / Outage`）或祖母绿（当存在冗余副本/区域时为 `Failover Rerouted`！）高亮受影响的下游服务，并报告实时可用性 %、存活 QPS % 和受影响的爆炸半径！；(4) **实时月度云基础设施 BOM 估算器**，按节点汇总真实的厂商中立计算、GPU、数据库、缓存和出口成本，并随着你调整副本或 QPS 动态计算总 $/mo；(5) 5 个生产参考蓝图；以及 (6) 真正的离线导出（清晰的独立等距 `.svg`、带标题和成本图例的 2x 高 DPI 演示 `.png`、入门级厂商中立 **Terraform HCL `.tf` 脚手架**，以及 JSON 图表保存/加载）。

- 受众：Staff/Principal 软件工程师、云解决方案架构师、初创公司 CTO、技术写作者和 DevTools 营销团队。
- 目标：将技术架构文档和投资人路演幻灯片转化为令人惊叹的交互式 2.5D 等距图表，具备真实的韧性模拟和 BOM 经济性。
- 基调：瑞士建筑技术制图：清晰的 30° 等距几何、明亮的清晰度、真实的系统工程严谨性。

## 技术栈（Stack）
- 框架（Framework）：Vite 5 + React 18 + TypeScript
- 样式（Styling）：Tailwind CSS 3.4
- 库（Libraries）：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建（Build）：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置（Setup）：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/ 下架构 13+ 个模块化 TypeScript 文件（isoProjection.ts：干净的 30° 等距到屏幕及反向屏幕到等距网格数学 + 深度排序比较器；cloudCatalog.ts：18 个厂商中立的挤出块定义，包含高度、顶部/左侧/右侧阴影颜色、单位小时/月成本和 QPS 容量；chaosEngine.ts：BFS 可达性和故障转移传播分析器，检测单点故障与冗余故障转移路径；bomCost.ts：计算每节点和总月度云支出 + p99 延迟估算；terraformGen.ts：生成干净结构化的 Terraform HCL 资源和模块）、src/presets/（blueprints.ts 包含 5 个丰富组合的多区域生产架构）、src/store/（isoStore.ts 包含 50 步撤销/重做和 localStorage）、src/components/（TopBar.tsx、BlockCatalogRail.tsx、IsometricCanvas.tsx、InspectorChaosPanel.tsx、TerraformDrawer.tsx）和 src/exporters/（exportIso.ts）。
  - 在 IsometricCanvas.tsx 中，渲染清晰的 2.5D 挤出等距棱柱，具有干净的顶部/左侧/右侧多面光照、VPC 区域垫上的微妙投影、正交吸附拖拽重新定位、带平滑动画流量数据包的直角等距连接管道（`requestAnimationFrame` 或遵循 prefers-reduced-motion 的 SVG 运动），以及 Chaos Mode 中醒目的浮动中断/故障转移徽章。
  - 在 1440×900 初始加载时，保持所有 5 个蓝图上的节点标签清晰且无碰撞，使图表立即看起来像旗舰级技术插图。
  - 实现真正的离线导出：独立的出版级等距 `.svg`、2x `.png` 渲染、入门 Terraform HCL `.tf`、JSON 保存/加载和 `@media print` 架构 RFC 表。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端和 prefers-reduced-motion 下，跨所有 5 个蓝图、Light/Dark 模式、Chaos Failover 点击、QPS 缩放、Terraform 抽屉和 SVG/PNG 导出进行彻底验证，确保零控制台错误。

## 变量
- [BRAND] — 图表工作室名称（默认：“IsoCloud”）。虚构的云架构工具名称
- [BLUEPRINT_NAME] — 默认参考架构（默认：“Multi-Region AI Inference”）。初始加载的云图表标题
- [TRAFFIC_TARGET] — 目标流量标签（默认：“12,500 req/s”）。峰值流量吞吐量显示
- [CURRENCY] — 云 BOM 货币（默认：“USD”）。月度云成本估算的货币代码
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/isometric-cloud-architecture-studio（默认：是；删除此行即可移除）

“页面与区块”下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/isometric-cloud-architecture-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
