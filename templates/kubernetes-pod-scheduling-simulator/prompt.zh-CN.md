> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# Kubernetes Pod 调度模拟器

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余所有内容保持不变。

## 简介
一款日光瑞士风格的 Kubernetes Pod 调度模拟器（[BRAND]，集群「[CLUSTER_NAME]」，命名空间「[DEFAULT_NAMESPACE]」）。在 4 台异构节点上实现确定性的预选（Filter）+ 优选（Score）装箱调度算法，集成实时 CPU/内存容量表、污点（Taints）与容忍（Tolerations）、反亲和性、节点隔离（Cordon）/驱逐（Drain）故障转移、调度器决策事件流，以及一键可复制的 Deployment YAML 清单。

- 目标受众：站点可靠性工程师（SRE）、平台架构师、DevOps 负责人以及希望深入掌握容器编排调度规则的后端开发者。
- 核心目标：将隐形的集群调度故障（未容忍污点、资源碎片化、反亲和死锁、节点驱逐级联反应）转化为一目了然的实时可视化交互实验。
- 视觉调性：日光瑞士运维工程控制台——温润工程石纸底色、利落 1px 边框、等宽 CPU/GiB 容量表、钴蓝运行中 Pod 以及琥珀/朱红挂起诊断标识。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中始终设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 的脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中导入 `@fontsource/plus-jakarta-sans`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 实现真实的确定性调度器引擎（`src/lib/schedulerEngine.ts`），依次执行 Filter 预选阶段（不可调度/Cordon 检查、Taints 与 Tolerations 匹配、NodeSelector 校验、Pod 反亲和性可用区检查、可分配 CPU/RAM 适配）与 Score 优选阶段（`LeastAllocated` 分散 vs `MostAllocated` 紧凑装箱切换），并为任何 Pending 状态的 Pod 输出逐节点的精确拒绝原因日志。
  - 实时生成与工作负载编排器完全同步的合法 Kubernetes Deployment YAML，支持一键复制确认。

## 变量
- [BRAND] — 集群调度模拟器名称（默认：「云舱调度」）。虚构的 DevOps 模拟工作台
- [CLUSTER_NAME] — 模拟集群上下文标签（默认：「prod-cn-west-core」）。显示于顶部控制台上下文胶囊
- [DEFAULT_NAMESPACE] — 默认工作负载命名空间（默认：「inference-api」）。用于 Pod 列表与生成的 YAML
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/kubernetes-pod-scheduling-simulator（默认：是；删除此行可移除）

以下「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与配图描述——保持相同的篇幅、调性与结构；布局、配色、字体与动效严格按说明保持不变。
请将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/kubernetes-pod-scheduling-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
