> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AI 语音配音云端 SaaS 官网

请严格按照下方规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、交互与工程约束保持原样。

## 简介
为 [BRAND] 打造的旗舰级温暖人文风 SaaS 官网——面向 AI 多语种语音配音与声学云端工作室平台，内置基于 Web Audio API 的实时合成人声试听工作台、交互式多语种口型同步时间轴拖拽条、开发者 SDK 演示区以及实时分钟数/席位用量计价器。

- 目标受众：影视与媒体本地化团队、纪录片制作人、内容创作者工作室，以及需要集成多语种语音配音 API 的产品工程师。
- 核心目标：让访客在落地页第一时间试听并拖拽体验工作室级配音交互，并在开启试用前直观测算每月本地化制作成本。
- 语气风格：温暖、清晰、富有触感的编辑出版与模拟母带控台质感——沉稳专业，避免冰冷刻板的传统企业软件气息。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 工程配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/` 在任意静态子路径下正常运行且不产出 Source Map。
  - 在 `src/main.tsx` 中直接本地引入 `@fontsource/fraunces`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 将全部页面文案、声线角色预设、多语种配音音轨、定价方案、SDK 代码片段、客户证言与 FAQ 条目统一集中存放在 `src/content.ts`，并绑定 [BRAND]、[BRAND_SLUG]、[HEADLINE]、[PRIMARY_CTA] 与 [CONTACT_EMAIL]。
  - 在 `src/audio/voiceSynth.ts` 中使用纯前端 Web Audio API 实现共振峰人声韵律合成；严禁在页面挂载时自动播放，仅在用户主动点击后创建或恢复 AudioContext，并提供干净的资源释放与静音切换控制。
  - 在所有 CSS 过渡动效与 Canvas `requestAnimationFrame` 循环中完整遵循 `prefers-reduced-motion` 媒体查询。

## 变量
- [BRAND] — 平台名称（默认："织声云"）。虚构的 AI 语音配音 SaaS 品牌短名。
- [BRAND_SLUG] — CLI 与 SDK 标识（默认："zhishengyun"）。用于包名、接口端点和代码示例的小写标识符。
- [HEADLINE] — 首屏主标题（默认："用同一种不可替代的声音，向三十种语言讲述每个故事。"）。位于首屏左栏的衬线展示标题。
- [PRIMARY_CTA] — 主行动按钮文案（默认："进入配音工作台"）。导航栏与首屏主按钮文字。
- [CONTACT_EMAIL] — 联系邮箱（默认："studio@cadenceloom.example"）。页脚与企业咨询弹窗中展示的联系地址。
- [CREDIT] — 在页脚保留一行小字 "Template by VibeFather" 并链接至 https://vibefather.ai/t/ai-voice-dubbing-cloud-saas-website（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值编写。若你修改了变量值，请同步重写所有标题、段落、标签与图示内容，保持相近篇幅、语气与信息结构；版式、色彩、排版与动效规则严格按规范保留。
请将全部文案、素材路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ai-voice-dubbing-cloud-saas-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
