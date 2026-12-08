> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Kubernetes Pod 调度模拟器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个日光瑞士风格的 Kubernetes Pod 调度模拟器（[BRAND]，集群 '[CLUSTER_NAME]'，命名空间 '[DEFAULT_NAMESPACE]'）。在 4 个异构节点上实现确定性的 Filter + Score 装箱放置，配有实时 CPU/RAM 仪表、污点/容忍、反亲和性、Cordon/Drain 故障转移、调度器事件流，以及可复制的 Deployment YAML。

- 受众：站点可靠性工程师、平台架构师、DevOps 负责人，以及精通容器编排调度规则的后端开发者。
- 目标：让不可见的集群调度失败（未容忍的污点、资源碎片化、反亲和性死锁、节点排空级联）立即可视化且可交互。
- 基调：日光瑞士运维工程控制台——温暖的技術石材画布、清晰的 1px 边框、表格化 CPU/GiB 仪表、钴蓝色运行中 Pod，以及琥珀色/朱红色待处理诊断。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/plus-jakarta-sans（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 实现一个真正的确定性调度器引擎（`src/lib/schedulerEngine.ts`），执行 Filter 阶段（Unschedulable/Cordoned 检查、Taints 与 Tolerations 检查、NodeSelector 匹配、Pod Anti-Affinity 区域检查、Allocatable CPU/RAM 适配）和 Score 阶段（LeastAllocated 与 MostAllocated 装箱切换），为任何 Pending pod 输出清晰的逐节点拒绝日志。
  - 生成与用户工作负载编排器同步的实时有效 Kubernetes Deployment YAML，并支持一键复制确认。

## 变量
- [BRAND] — 集群调度模拟器名称（默认："KubePack"）。虚构的 DevOps 模拟器工作台
- [CLUSTER_NAME] — 合成集群上下文标签（默认："prod-us-west-core"）。显示在顶部控制台上下文胶囊中
- [DEFAULT_NAMESPACE] — 默认工作负载命名空间（默认："inference-api"）。用于 Pod 和生成的 YAML
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/kubernetes-pod-scheduling-simulator（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/kubernetes-pod-scheduling-simulator?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
