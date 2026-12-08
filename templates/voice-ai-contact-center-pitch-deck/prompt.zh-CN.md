> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 语音 AI 联络中心推介演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余一切保持不变。

## 简介
一份面向 [BRAND] 的 10 页 16:9 交互式 A/B 轮投资者演示文稿，由其原生语音到语音运行时 [ENGINE_NAME] 驱动，实现“[HERO_METRIC]”。融合高对比度声学暗室视觉设计与三个交互式投资者模块（轮流对话延迟瀑布模拟器、可点击路由与护栏网格、实时呼叫转移 ROI 模型），并具备完整的键盘/PDF 演示人体工学。

- 受众：AI 基础设施风险投资合伙人、企业 CX 高管，以及评估语音延迟、准确性和呼叫转移单位经济的 BPO 运营负责人。
- 目标：证明为何低于 350ms 的原生语音到语音跨越了人类对话阈值，并让企业能够在路演现场实时建模即时呼叫中心 ROI。
- 基调：声学精准——权威、高信号、触感十足的暗色音频工程美学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 始终输出相对的 ./assets/... 路径
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）
  - 将所有 10 张幻灯片、语音延迟流水线时序、多语言护栏层、 deflection ROI 模型默认值和演讲者备注集中到 src/content.ts 中，以 [BRAND]、[BRAND_SLUG]、[ENGINE_NAME]、[ROUND_LABEL] 和 [HERO_METRIC] 为键
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏交互栏/模态框/备注，并以精确的 16:9 横向页面尺寸输出所有 10 张幻灯片，使用 break-after: page

## 变量
- [BRAND] — 语音 AI 公司名称（默认："VoxPulse AI"）。虚构的语音 AI 品牌
- [BRAND_SLUG] — 小写域名标识（默认："voxpulse"）。用于联系邮箱和 webhook 模拟
- [ENGINE_NAME] — 专有语音运行时（默认："PulseNet-S2S Acoustic Core"）。核心语音引擎名称
- [ROUND_LABEL] — 融资阶段眉标（默认："Series A · Autonomous Voice Operations"）。机密演示文稿徽章
- [HERO_METRIC] — 主打延迟证明声明（默认："310ms Human-Speed Turn Taking"）。封面幻灯片上的锚点指标
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/voice-ai-contact-center-pitch-deck（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/voice-ai-contact-center-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
