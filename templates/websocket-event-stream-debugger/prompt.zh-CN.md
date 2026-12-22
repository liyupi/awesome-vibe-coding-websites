> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# WebSocket 事件流调试器

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一款面向 [BRAND]、采用瑞士日间工程风格的实时 WebSocket 与 SSE 事件流调试器，目标端点为「[ENDPOINT]」（协议标签「[PROTOCOL_TAG]」，默认加载流预设「[DEFAULT_SCENARIO]」）。支持确定性实时协议帧流式推送、计算帧间 p50/p99 抖动、对比连续 JSON 载荷差异，并在本地导出 NDJSON 捕获文件。

- 受众：全栈工程师、AI 流式输出开发者、金融科技行情数据团队以及实时多人系统构建者。
- 目标：为开发者提供极速、零噪点的日间帧级调试工作台，在排查流式载荷、突发流量与重连断层时远胜局促的浏览器 DevTools 网络面板。
- 调性：瑞士日间工程精度——利落细线分隔、等宽毫秒级时间偏移、高信噪比的即时洞察力。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 和 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/inter`（400、500、600、700）和 `@fontsource/jetbrains-mono`（400、500、600）。
  - 挂载时预加载 24 条逼真的初始帧，使检查器、JSON 差异树与 p50/p99 抖动图在首屏即呈现饱满信息；同时支持实时流式推帧、触发 50 帧突发注入、模拟断线重连、发送自定义出站 JSON 帧并接收确定性 ACK 回复，以及离线下载 NDJSON 文件。

## 变量
- [BRAND] — WebSocket 调试器名称（默认：「镜流 SocketLens」）。虚构的开发者事件流检查器品牌
- [ENDPOINT] — 模拟 WebSocket 端点 URL（默认：「wss://edge.socketlens.local/v1/stream」）。连接栏中显示的虚构端点
- [PROTOCOL_TAG] — 协议合规徽章（默认：「WEBSOCKET · SSE · JSON-RPC」）。技术协议标签
- [DEFAULT_SCENARIO] — 默认加载的协议流预设（默认：「大模型 Token SSE 流」）。初始模拟场景
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/websocket-event-stream-debugger 的小号「Template by VibeFather」链接（默认：保留；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请相应重写每处标题、段落、标签和图像说明——保持相同篇幅、调性与结构。布局、配色、字体与动效保持原样。
请将所有文案、图像路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/websocket-event-stream-debugger?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
