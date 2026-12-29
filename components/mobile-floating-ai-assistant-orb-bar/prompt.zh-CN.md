> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端悬浮 AI 语音光球交互栏

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的独立无装饰（zero-chrome）暗黑炫光 AI 语音光球与变形提示词胶囊组件，居中陈列于纯净曜石黑画布舞台（`#090A0E`）。具备呼吸感多层虹彩等离子光球，通过弹簧物理动效在紧凑悬浮光球胶囊与展开态磨砂玻璃实时聆听声波栏之间丝滑变形，内置实时模拟流式转写、快捷建议芯片、内联输入模式与本地 Web Audio 音效合成。

- 目标受众：打造语音优先助手栏与变形指令原语的移动端产品设计师、AI 交互工程师与前端团队。
- 核心目标：以舒展的陈列比例呈现单一可复用的触感移动端 AI 语音光球栏，兼具流畅变形物理、真实感流式转写模拟与干净可复制的 React/Tailwind 源码。
- 语气风格：炫光通透、克制沉静、触感灵敏、响应果断、零冗余干扰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 以及 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/plus-jakarta-sans` 与 `@fontsource-variable/jetbrains-mono`。
  - 将全部可配置默认值（品牌名、助手角色、模拟流式转写脚本、快捷建议芯片与光球配色主题）集中维护在 `src/content.ts`。
  - 将纯 Web Audio API 提示音、展开渐强和弦与轻触滴答合成逻辑独立封装在 `src/lib/sound.ts`，且仅在用户首次手势后解锁。
  - 在 `src/components/LuminousOrb.tsx` 中构建程序化呼吸虹彩光球，在 `src/components/FloatingOrbBar.tsx` 中构建变形语音助手栏，在 `src/components/StageControls.tsx` 中构建角落 Controls/Code 抽屉。

## 变量
- [BRAND] — 助手工作区名称（默认：「流光助手」）。精炼展示于助手状态顶栏的虚构产品名。
- [ASSISTANT_ROLE] — 助手专长标签（默认：「财务语音副驾」）。2-3 词精炼描述助手所属领域的标签。
- [DEFAULT_PROMPT] — 初始流式语音提问（默认：「汇总本月资金消耗速率并标出前三项支出变动」）。语音栏展开时展示的实时模拟转写内容。
- [CHIP_ONE] — 第一枚建议芯片（默认：「对比跑道档位」）。转写区下方短小可点击的快捷提示词芯片。
- [CHIP_TWO] — 第二枚建议芯片（默认：「起草董事会纪要」）。第二枚短小可点击的快捷提示词芯片。
- [CREDIT] — 在 Controls 抽屉底部保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-floating-ai-assistant-orb-bar（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-floating-ai-assistant-orb-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
