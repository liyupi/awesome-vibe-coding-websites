> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AI 语音智能体呼叫中心平台 SaaS

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND]（`[BRAND_SLUG]`，总部位于 [CITY]）打造的高转化精密暗黑开发者与企业级 AI 语音智能体平台 SaaS 旗舰官网。首屏内置基于 Web Audio 合成语音韵律与打断响应的实时通话演示台，正文完整呈现支持动态数据包路由与 JSON 载荷检视的交互式 SVG 呼叫流节点模拟器、覆盖全球边缘节点的 300ms 内低延迟波形基准对比组件、多标签开发者 SDK 快速接入区、按分钟与并发数实时测算的交互式定价滑块、企业级架构与安全合规板块以及纯前端静态沙盒申请弹窗。

- 目标受众：在企业级规模部署 300ms 内自主电话语音智能体的 CTO、语音工程负责人、联络中心运营总监与 SaaS 创始人。
- 核心目标：在单次连贯的交互浏览中直观验证超低对话延迟、自然插话打断响应、可观测呼叫流编排与清晰可预测的按分钟单价模型，促成技术决策者点击 [PRIMARY_CTA]。
- 语气风格：精密暗黑 SaaS 工程权威感：曜黑光学玻璃质感、清晰等宽遥测数字、锐利声学波形可视化与沉稳克制的企业级可信度，零空洞营销口号。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource-variable/space-grotesk (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 以及 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/space-grotesk`、`@fontsource-variable/inter` 与 `@fontsource-variable/jetbrains-mono`。
  - 将全部默认变量（[BRAND]、[BRAND_SLUG]、[LATENCY_METRIC]、[PRIMARY_CTA]、[CITY]）、3 组交互通话场景与对话脚本、3 套人声韵律配置、呼叫流节点/连线/JSON 载荷、全球边缘区域延迟基准表、基于 `[BRAND_SLUG]` 动态构造的 SDK 代码片段、定价滑块阶梯费率、企业安全合规卡片、虚构客户徽章及 FAQ 问答集中维护在 `src/content.ts`。
  - 在 `src/lib/voiceSynth.ts` 中构建零音频素材的程序化 Web Audio API 语音韵律合成器，针对不同音色角色（温和礼宾、干练客服、沉稳调度）合成差异化谐波语调节奏及清脆打断提示音，严格在用户显式点击后初始化并支持随时停止与静音。
  - 按清晰模块拆分交互组件：`src/components/HeroVoiceConsole.tsx`（Canvas 2D 实时声学波形 + 实时对话字幕 + 音色切换 + 模拟打断按钮）、`src/components/CallFlowSimulator.tsx`（交互式动态 SVG 节点编排图 + 实时 JSON 载荷检视面板）、`src/components/LatencyBenchmark.tsx`（Canvas/SVG 响应静默间隔对比波形 + 堆叠分阶段延迟条）、`src/components/PricingCalculator.tsx`（分钟数与峰值并发双滑块 + 3 档方案卡片）以及 `src/components/SandboxModal.tsx`（纯前端语音沙盒与模拟 API Token 生成弹窗）。

## 变量
- [BRAND] — 语音 AI 平台品牌名（默认：「声脉中继 AI」）。虚构的开发者与企业级 AI 语音智能体平台品牌名。
- [BRAND_SLUG] — CLI 与包名标识（默认：「voxrelay」）。用于 SDK 代码示例中的小写包名、CLI 与 Webhook 域名标识（如 `@voxrelay/voice-sdk`）。
- [LATENCY_METRIC] — 首屏中位往返延迟（默认：「248ms」）。展示于首屏遥测指标与基准测试中的 300ms 内端到端语音响应延迟。
- [PRIMARY_CTA] — 核心转化按钮文案（默认：「启动语音沙盒」）。顶部导航、首屏与定价卡片中的主行动号召按钮文案。
- [CITY] — 总部所在城市（默认：「西雅图」）。展示于企业页脚中的虚构公司总部地点。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/ai-voice-agent-call-center-saas（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ai-voice-agent-call-center-saas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
