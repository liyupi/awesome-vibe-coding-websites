> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 语音 AI 联络中心路演 Deck

请严格按照以下规范构建本网站。将 [VARIABLES] 替换为你自己的内容，其余全部保持不变。

## 简介
为 [BRAND] 打造的 10 页 16:9 交互式 A/B 轮投资者路演 Deck，由其原生端到端语音运行时 [ENGINE_NAME] 驱动，兑现「[HERO_METRIC]」。结合高对比度暗黑声学演播室视觉美学与三大交互式投资演示模块（话轮切换延迟瀑布模拟器、可点击路由与安全护栏拓扑、实时分流 ROI 测算模型），并具备完整的键盘与 PDF 演示体验。

- 目标受众：AI 基础设施风险投资合伙人、企业客户体验（CX）高管及评估语音延迟、准确率与通话分流单位经济模型的 BPO 运营负责人。
- 目标：实证为何低于 350ms 的原生端到端语音能跨越真人对话体验阈值，并让企业在路演现场实时测算呼叫中心 ROI。
- 语气风格：声学级精密质感——权威、高信噪比、富有触感的暗黑音频工程美学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，确保 dist/index.html 始终输出相对路径 ./assets/...
  - 在 src/main.tsx 中本地引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)
  - 将全部 10 页文案、语音延迟管线耗时、多语言安全护栏层、分流 ROI 模型默认值与演讲者备注集中保存在 src/content.ts 中，并关联 [BRAND]、[BRAND_SLUG]、[ENGINE_NAME]、[ROUND_LABEL] 与 [HERO_METRIC]
  - 在 src/index.css 中配置专用 @media print 打印样式表，隐藏交互工具栏/弹窗/备注，并以精确的 16:9 横向页面尺寸配合 break-after: page 输出全部 10 页幻灯片

## 变量
- [BRAND] — 语音 AI 公司名称（默认值：「声脉智音 AI」）。虚构语音 AI 品牌
- [BRAND_SLUG] — 小写域名标识（默认值：「voxpulse」）。用于联系邮箱与 Webhook 模拟
- [ENGINE_NAME] — 自研语音运行时（默认值：「PulseNet-S2S 声学内核」）。核心语音引擎名称
- [ROUND_LABEL] — 融资阶段眉标（默认值：「A 轮 · 自主语音运营」）。机密路演徽标
- [HERO_METRIC] — 核心低延迟实证主张（默认值：「310ms 真人级话轮响应」）。封面页核心锚点指标
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/voice-ai-contact-center-pitch-deck 的小型「Template by VibeFather」署名链接（默认值：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。若你使用了自定义变量值，请同步改写所有标题、段落、标签与画面文案——保持相近长度、语气与结构；布局、配色、字体与动效保持原规范不变。
请将全部文案、图片路径与链接集中存放于单一内容文件（例如 `src/content.ts`），按区块键值索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/voice-ai-contact-center-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
