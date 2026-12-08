> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# WebSocket 事件流调试器

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个面向 [BRAND] 的日光瑞士风实时 WebSocket 与 SSE 事件流调试器，目标为 '[ENDPOINT]'（'[PROTOCOL_TAG]'，起始数据源 '[DEFAULT_SCENARIO]'）。它流式呈现确定性的实时协议帧，计算 p50/p99 帧间抖动，对连续 JSON 载荷做差异对比，并在本地导出 NDJSON 抓包。

- 受众：全栈工程师、AI 流式开发者、金融科技行情数据团队，以及实时多人系统构建者。
- 目标：为开发者提供一个极速、零噪声的日光帧工作台，在检查流式载荷、突发流量和重连间隙方面，胜过局促的浏览器 DevTools 网络标签页。
- 语气：日光瑞士工程精度——清晰细线、等宽计时偏移、即时的信号高于噪声的清晰度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 挂载时预加载 24 个逼真的初始帧，使检查器、JSON 差异树和 p50/p99 抖动图在加载时立即呈现丰富内容，同时允许用户流式接收实时帧、触发 50 帧突发、模拟 socket 断开、发送自定义出站 JSON 帧并接收确定性 ACK 回复，以及离线下载 NDJSON。

## 变量
- [BRAND] — WebSocket 调试器名称（默认："SocketLens"）。虚构的开发者流检查器品牌
- [ENDPOINT] — 模拟的 WebSocket 端点 URL（默认："wss://edge.socketlens.local/v1/stream"）。显示在连接栏中的虚构端点
- [PROTOCOL_TAG] — 协议合规徽章（默认："WEBSOCKET · SSE · JSON-RPC"）。技术协议胶囊标签
- [DEFAULT_SCENARIO] — 默认加载的协议流预设（默认："LLM Token SSE Stream"）。初始模拟场景
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/websocket-event-stream-debugger（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/websocket-event-stream-debugger?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
