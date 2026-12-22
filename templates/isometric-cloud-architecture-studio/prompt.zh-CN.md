> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 等距云架构工作室

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [BRAND] 构建一款利落、达到出版级精度的 2.5D 等距云与微服务架构工作室，默认预载「[BLUEPRINT_NAME]」（目标吞吐 [TRAFFIC_TARGET]，计价币种 [CURRENCY]）。整体呈现 Stripe/Vercel 时代的技术建筑专著美学：温润绘图纸白（`#F6F7FA`）底色配干脆的 30° 立体等距平面、架构墨黑（`#0F172A`）、主流量钴蓝（`#2563EB`）、健康翡翠绿（`#059669`）、AI GPU 琥珀金（`#D97706`）以及故障爆炸半径深红（`#DC2626`）——同时内置一键切换的黑曜石暗色蓝图主题！核心能力包括：（1）**真正的 30° 等距 SVG 投影引擎**，配备精准的 Z 轴深度画家算法排序、半透明立体 VPC / 区域（Region）/ 可用区（Availability Zone）底垫，以及 18 种完全厂商中立的 2.5D 立体服务模块（边缘 CDN、API 网关、七层负载均衡、Kubernetes 集群、AI GPU 推理池、无服务器边缘 Worker、主关系型数据库、只读副本、内存缓存、事件流总线、对象存储、向量数据库、密钥保险库、指标与链路追踪栈、CI/CD 执行器、队列消费节点、WAF 防火墙、DNS 路由器），支持点击放置、网格吸附拖拽重排、节点连线、标签/副本数/规格编辑以及 50 步撤销/重做；（2）**实时流量动画与延迟引擎**，根据全局**峰值 QPS 流量滑块（`1K–100K req/s`）**按比例驱动发光数据包沿正交等距管道流动，并标注每条链路的协议徽章（`gRPC`、`HTTPS`、`SQL`、`Stream`）；（3）**交互式混沌故障与容灾爆炸半径模拟器**——开启混沌模式后点击任意节点即可将其切换为 `FAILED`；真实的图广度优先搜索（BFS）依赖分析器会立即将受影响的下游服务高亮为深红（降级 / 中断）或翡翠绿（存在冗余副本或跨区备援时的容灾切换），并实时汇报当前可用率 %、存活 QPS % 与影响爆炸半径！（4）**实时月度云基础设施 BOM 成本估算器**，随副本数与 QPS 伸缩动态汇总厂商中立的计算、GPU、数据库、缓存与出网流量单价及月度总开销；（5）**5 套生产级参考蓝图**；（6）**纯离线导出套件**（锐利独立的等距 `.svg`、带标题与成本图例的 2x 高清演示 `.png`、厂商中立的起步版 **Terraform HCL `.tf` 脚手架**，以及 JSON 架构图存取）。

- 目标受众：资深/首席软件工程师、云解决方案架构师、创业公司 CTO、技术文档作者以及开发者工具市场团队。
- 核心目标：将枯燥的技术架构文档与融资演讲页升级为令人惊艳的交互式 2.5D 等距架构图，并兼具真实的容灾推演与 BOM 成本核算能力。
- 语调风格：瑞士建筑技术制图风格：利落的 30° 等距几何、澄澈的层次感、扎实的系统工程严谨度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中本地打包纯拉丁字体 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 合理拆分为 13 个以上模块化 TypeScript 文件：`src/engine/`（`isoProjection.ts` 精确的 30° 等距坐标与屏幕坐标正反变换及深度排序比较器；`cloudCatalog.ts` 18 种厂商中立立体模块定义，含高度、顶/左/右三面受光色、单位小时/月成本与 QPS 容量；`chaosEngine.ts` BFS 可达性与故障切换传播分析器，精准区分单点故障与冗余容灾路径；`bomCost.ts` 逐节点与总月度云开销计算及 p99 延迟估算；`terraformGen.ts` 输出结构整洁的 Terraform HCL 资源与模块）、`src/presets/`（`blueprints.ts` 内置 5 套构图丰富的多可用区生产架构）、`src/store/`（`isoStore.ts` 支持 50 步撤销/重做与 `localStorage` 持久化）、`src/components/`（`TopBar.tsx`、`BlockCatalogRail.tsx`、`IsometricCanvas.tsx`、`InspectorChaosPanel.tsx`、`TerraformDrawer.tsx`），以及 `src/exporters/`（`exportIso.ts`）。
  - 在 `IsometricCanvas.tsx` 中渲染锐利的 2.5D 挤出等距棱柱，具备分明的顶/左/右三面明暗、VPC 区域底垫柔和投影、正交网格吸附拖拽、带协议标注的直角等距管道与流畅数据包动画（使用 `requestAnimationFrame` 或 SVG 动效并尊重 `prefers-reduced-motion`），以及混沌模式下醒目的悬浮故障/容灾徽章。
  - 在 1440×900 初始加载下，确保全部 5 套蓝图的节点文字清晰可读且零重叠，使画面一开屏就具备旗舰级技术插图质感。
  - 实现完整的离线导出：出版级独立等距 `.svg`、2x `.png` 渲染、起步版 Terraform HCL `.tf`、JSON 存取，以及 `@media print` 架构 RFC 打印单。
  - 使用 Playwright 在 1440x900、1920x1080、390x844 移动端以及 `prefers-reduced-motion` 模式下全面验证全部 5 套蓝图、明暗主题切换、混沌容灾点击、QPS 伸缩、Terraform 抽屉与 SVG/PNG 导出，确保零控制台报错。

## 变量
- [BRAND] — 架构工作室名称（默认：「等距云图 IsoCloud」）。虚构云架构绘图工具名称
- [BLUEPRINT_NAME] — 默认参考架构（默认：「多区域 AI 推理架构」）。初始加载的云架构图标题
- [TRAFFIC_TARGET] — 目标流量标签（默认：「12,500 req/s」）。峰值流量吞吐展示
- [CURRENCY] — 云成本 BOM 币种（默认：「USD」）。月度云基础设施成本估算币种代码
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/isometric-cloud-architecture-studio（默认：yes；删除此行可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请相应重写每一个标题、段落、标签与配图描述——保持相同的篇幅、语调与结构。布局、色彩、排版与动效保持原样不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/isometric-cloud-architecture-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
