> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 系统架构图工作室

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容；其余一切保持不变。

## 简介
一款纯客户端离线 2x PNG、矢量 SVG 与 Mermaid 系统架构图工作室（[BRAND]，默认架构「[DEFAULT_ARCH]」，导出能力「[EXPORT_BADGE]」，底部遥测「[SLA_FOOTER]」）。支持自动排布清爽的正交 4 层 SaaS 架构卡片（客户端/边缘层 → API/网关层 → 异步工作节点/队列 → 主数据库与缓存），内置可编辑节点名称、技术栈标签、延迟胶囊，以及 4 款瑞士/蓝图/黑曜视觉主题。

- 受众：撰写 RFC 技术文档的资深工程师、准备技术路演幻灯片的初创 CTO、绘制 README 架构图的开源维护者与开发者布道师。
- 目标：无需手动拖拽箭头，30 秒内即可生成清晰锐利、严格对齐的工程架构图，并确保离线稳定导出 2x PNG + SVG + Mermaid 代码。
- 基调：瑞士工程蓝图般的清晰秩序——精准的正交连线、等宽协议标签、零干扰的校样画布，以及即点即得的导出体验。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 构建共享的确定性正交 SVG 架构图渲染器（`src/lib/archRenderer.ts`），自动排布 4 列架构层级（边缘/客户端、计算/API、异步/流处理、数据/存储），整洁地路由带箭头标记与协议胶囊（`HTTPS`、`gRPC`、`TLS`、`SQL`、`Pub/Sub`）的正交 SVG 连接线，并同步支持独立 `.svg`、离屏 2x HTML5 Canvas `.png` 与合法 `flowchart LR` Mermaid 语法导出。
  - 使用 localStorage 持久化用户自定义保存的架构图，且绝不使用任何专有云厂商的商标 Logo。

## 变量
- [BRAND] — 架构图工作室名称（默认值：「层图工坊」）。虚构的瑞士工程架构图绘制工具
- [BRAND_SLUG] — 小写域名标识（默认值：「tierdraft」）。用于导出的 PNG/SVG 文件名前缀
- [DEFAULT_ARCH] — 默认初始架构图标题（默认值：「现代多区域边缘 SaaS 技术栈」）。可编辑的架构图标题
- [EXPORT_BADGE] — 导出格式能力胶囊（默认值：「2x 视网膜 PNG · 锐利 SVG · Mermaid」）。顶栏能力标签
- [SLA_FOOTER] — 默认架构图底部遥测栏（默认值：「全球 P99 38ms · 零停机故障切换」）。可编辑的底部横幅遥测指标
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/system-architecture-diagram-studio 的小号「Template by VibeFather」链接（默认：保留；删除此行即可移除）

「页面与区块」下的文案均按默认值编写。如果你的变量值不同，请按相同长度、基调与结构重写每一条标题、段落、标签与画面说明。布局、色彩、字体与动效保持原样。
请将所有文案、图片路径与链接集中存放在一个内容文件中（例如 `src/content.ts`），按区块键值索引，以便日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/system-architecture-diagram-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
