> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# WebSocket 事件流调试工作台

请严格按照下方规范完整构建此网站。用你自己的值替换所有 [VARIABLES]；其余架构、视觉与交互细节均保持原样。

## 简介
面向 [BRAND] 打造的瑞士日间精密风格开发者控制台，专为 [PRIMARY_DOMAIN] 本地模拟实时双向 WebSocket 与 SSE 事件流，集多格式 JSON / 二进制 Hex / Protobuf 帧检视器、结构化载荷 Diff 对比树、带 p50/p99 抖动遥测的实时 SVG 延迟瀑布图、突发流回放、自定义载荷发射器与离线 NDJSON 导出于一体。

- 目标受众：日常排查实时双向套接字、诊断长尾延迟与验证协议载荷结构的实时系统工程师、后端与协议开发者、DevTools 团队及 SRE 工程师。
- 核心目标：交付一个开箱即有丰富样本帧、零后端依赖的客户端事件流调试工作台，让工程师可直接过滤数据帧、检视底层字节与解码结构、对比状态变更 Diff、回放突发流量、发送自定义载荷并一键导出规范的 NDJSON 日志。
- 整体气质：瑞士日间工程精密感——明晰利落、高信息密度而呼吸感充足、易于扫读、强诊断导向且零营销空话。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS v4
- 依赖库：lucide-react (ISC), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/ibm-plex-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中直接引入自托管的 Fontsource 字体字重（Space Grotesk 500/600/700、IBM Plex Sans 400/500/600/700、JetBrains Mono 400/500/600）。
  - 在 `src/index.css` 中定义 Tailwind CSS v4 `@theme` 令牌、1px 细线边框工具类、等宽数字对齐（`tabular-nums`）样式以及 `prefers-reduced-motion` 降级规则。
  - 按 22 个以上模块化 TypeScript 文件组织工程：`src/content.ts`（集中管理品牌元数据、默认模拟端点、频道列表、业务负载模板、发射器预设与快捷键图例）、`src/types/stream.ts`、`src/lib/streamSimulator.ts`（首屏确定性 24 帧初始种子、JSON/Binary/Protobuf 实时帧生成器、SSE 与 WSS 传输模式、突发回放脚本及抖动/丢包故障注入）、`src/lib/hexEncoder.ts`（UTF-8 与二进制字节流转 16 列十六进制与 ASCII 视图）、`src/lib/protobufDecoder.ts`（合成 wire-tag 与 varint/length-delimited 字段表编解码器）、`src/lib/payloadDiff.ts`（递归结构化 JSON Diff 引擎，区分新增/删除/修改/未变路径）、`src/lib/telemetry.ts`（p50/p95/p99 分位延迟、抖动方差、吞吐 KB/s 与多阶段瀑布耗时计算）、`src/lib/exporters.ts`（离线 NDJSON 文件下载与通用重放命令片段生成器）、`src/hooks/useStreamEngine.ts`（流式播放循环、速率预设、突发回放队列、自定义出站帧发送与自动模拟服务端 ACK 回复）、`src/hooks/useFrameFilters.ts`（方向/格式/频道/延迟阈值/正则多维筛选）、`src/hooks/useKeyboardNav.ts`，以及 `src/components/` 下的模块化界面组件：`ConsoleHeader.tsx`、`TelemetryStrip.tsx`、`LatencyWaterfallSvg.tsx`、`FilterRibbon.tsx`、`FrameLedger.tsx`、`FrameInspector.tsx`、`JsonTreeView.tsx`、`BinaryHexView.tsx`、`ProtobufTableView.tsx`、`PayloadDiffPanel.tsx`、`PayloadEmitter.tsx` 与 `ConsoleFooter.tsx`。

## 变量
- [BRAND] — 控制台品牌名（默认：「帧探控制台」）。显示在控制台顶部工具栏、页面标题及导出 NDJSON 会话头中的原创产品名。
- [BRAND_SLUG] — 小写短标识（默认：`frameprobe`）。小写连字符标识，用于导出文件名（`[BRAND_SLUG]-capture.ndjson`）与 `localStorage` 状态键名。
- [STREAM_ENDPOINT] — 模拟 WebSocket/SSE 端点地址（默认：`wss://edge.gridpulse.internal/v2/stream`）。显示在连接工具栏与重放脚本中的虚构内网流地址（完全在本地模拟，永不发起真实网络建连）。
- [PRIMARY_DOMAIN] — 模拟事件流业务负载（默认：「实时订单撮合与风控引擎」）。用于生成 JSON、Binary 与 Protobuf 数据帧的虚构分布式系统场景。
- [DEFAULT_CHANNELS] — 默认频道主题列表（默认：`orderbook.delta, risk.margin, exec.fill, sys.heartbeat`）。以逗号分隔的主题名，驱动筛选栏、帧流水台账与自定义载荷发射器。
- [CREDIT] — 在页脚保留一行精致的「Template by VibeFather」署名链接并指向 https://vibefather.ai/t/websocket-stream-debugger-workbench（默认：保留；删除此行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同字数体量、语气与信息结构全面改写所有标题、段落、标签与样例数据；布局、配色、字体与动效保持原规范不变。
请将全部文案、端点预设与样例模板集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，确保后续替换内容时无需修改任何组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/websocket-stream-debugger-workbench?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
