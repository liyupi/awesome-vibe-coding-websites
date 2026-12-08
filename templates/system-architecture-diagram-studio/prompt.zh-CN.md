> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 系统架构图工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个纯客户端、离线的 2x PNG、矢量 SVG 和 Mermaid 系统架构图工作室（[BRAND]，默认 '[DEFAULT_ARCH]'、'[EXPORT_BADGE]'、'[SLA_FOOTER]'）。自动布局生成整洁的正交 4 层 SaaS 架构卡片（客户端/边缘 → API/网关 → 异步 Worker/队列 → 主数据库与缓存），支持可编辑标签、技术栈标签、延迟胶囊，以及 4 种瑞士/蓝图/黑曜石主题。

- 受众：撰写 RFC 的资深工程师、制作技术路演幻灯片的初创公司 CTO、为 README 配图的开源维护者，以及 DevRel 演讲者。
- 目标：在 30 秒内生成清晰、完美对齐的工程架构图，无需手动拖拽箭头，并保证离线导出 2x PNG + SVG + Mermaid。
- 基调：瑞士工程蓝图的清晰感——正交线条的精准、等宽字体的协议标签、无干扰的校对界面，以及即时下载。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个共享的确定性正交 SVG 图表渲染器（`src/lib/archRenderer.ts`），自动布局 4 个架构列（Edge/Client、Compute/API、Async/Streaming、Data/Storage），干净地路由带箭头标记和协议标签（`HTTPS`、`gRPC`、`TLS`、`SQL`、`Pub/Sub`）的正交 SVG 连接线，并导出独立的 `.svg`、离屏 2x HTML5 Canvas `.png` 以及有效的 `flowchart LR` Mermaid 语法。
  - 将自定义保存的图表持久化到 localStorage，绝不使用专有云厂商商标标识。

## 变量
- [BRAND] — 架构图工作室名称（默认："TierDraft"）。虚构的瑞士工程图工具
- [BRAND_SLUG] — 小写域名标识（默认："tierdraft"）。用于导出的 PNG/SVG 文件名
- [DEFAULT_ARCH] — 默认起始图标题（默认："Modern Multi-Region Edge SaaS Stack"）。可编辑的图标题
- [EXPORT_BADGE] — 导出格式能力胶囊标签（默认："2x Retina PNG · Crisp SVG · Mermaid"）。顶栏能力标签
- [SLA_FOOTER] — 默认图遥测页脚（默认："P99 38ms Global · Zero-Downtime Failover"）。可编辑的底部横幅遥测信息
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/system-architecture-diagram-studio（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/system-architecture-diagram-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
