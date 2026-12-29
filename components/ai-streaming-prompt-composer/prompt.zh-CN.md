> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

## 纯净极简单品展示舞台（最高优先级视觉与架构规范）
- **全屏极简纯色画布**：首屏加载时（桌面端 1440×900 与移动端 390×844）铺满 100dvh 的纯粹极黑画布（#040507），正中央聚焦展示悬浮玻璃 AI 流式对话输入框。
- **零干扰居中主角（杜绝工具台杂讯）**：画面正中央只放大陈列**这一个可交互原子组件本体**（占画面视觉重心 55%～68%，四周留足高级呼吸留白）。首屏**不要**放通栏顶部导航条，**不要**铺开多排预设与滑块控制面板，**不要**展开底部代码条，**绝对不要**出现任何页脚或 "Template by VibeFather" 字样。
- **角落极简折叠胶囊**：仅在右下角放置一枚克制轻盈的半透明悬浮胶囊（`Controls` 调参 + `Code` 源码按钮，高度 ≤ 40px，默认收起）。点击 `Controls` 弹出轻盈玻璃浮层（含唯一统一材质/主题切换、实时参数调节与点击触发式音效开关）；点击 `Code` 滑出极简源码抽屉，支持一键复制自包含的 React 19 + Tailwind CSS v4 TSX（零外部 CDN 链接）。

---

# AI 流式提示词输入器

严格按照以下规范构建本网站。将文中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局与交互规范保持不变。

## 简介
这是一个面向 [BRAND] 的博物馆级独立原子 UI 组件工作台，核心聚焦于一个大尺寸、首屏即可直接交互的多模态 AI 提示词输入器，内置形变模型选择胶囊、可移除多模态附件芯片、动态语音波形录制可视化、带可折叠推理轨迹的客户端模拟流式 Token 回复预览、Cmd+Enter 触感物理发送动效、Web Audio 合成点击音、实时背景与质感预设，以及可一键复制 React TSX、Tailwind v4 与 shadcn 代码的上滑代码抽屉。

- 目标受众：需要开箱即用的多模态提示词输入与流式回复组件的 AI 应用工程师、前端开发者与产品设计师。
- 核心目标：让访客在首屏第一时间输入提示词、增删附件、切换语音波形采集、切换虚构 AI 模型、按下 Cmd+Enter 触发模拟 Token 流式输出，实时微调视觉预设与组件属性，并一键复制纯净自包含的 TSX 与 Tailwind 代码。
- 整体气质：精密 AI 硬件与触感仪表工作台质感——利落、灵敏、通透、克制纯粹。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、motion (MIT)、lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)、tailwindcss (MIT)、@tailwindcss/vite (MIT)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中配置 `base: './'`、`@vitejs/plugin-react`、`@tailwindcss/vite`，以及 `build: { sourcemap: false, minify: 'esbuild' }`。
  - 直接在 `src/main.tsx` 中引入 `@fontsource/plus-jakarta-sans`（字重 500、600、700）、`@fontsource/inter`（字重 400、500、600）和 `@fontsource/jetbrains-mono`（字重 400、500、600），确保全部字体本地打包自托管，零外部网络请求。
  - 在 `src/index.css` 中定义 Tailwind CSS v4 的 `@import 'tailwindcss';` 与 `@theme` 字体家族、极光流光边框扫描关键帧、流式光标脉冲、语音波形阻尼及 `prefers-reduced-motion` 降级规则。
  - 将项目清晰拆分为至少 18 个模块化 TypeScript 文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/composer.ts`、`src/data/models.ts`、`src/data/presets.ts`、`src/data/responses.ts`、`src/lib/audio.ts`、`src/lib/tokenStreamer.ts`、`src/lib/codeGenerator.ts`、`src/lib/syntaxHighlight.ts`、`src/hooks/useTokenStream.ts`、`src/hooks/useReducedMotion.ts`、`src/components/StudioHeader.tsx`、`src/components/StudioBackdrop.tsx`、`src/components/PromptComposer.tsx`、`src/components/ModelSelectorPill.tsx`、`src/components/AttachmentChipBar.tsx`、`src/components/VoiceWaveformBar.tsx`、`src/components/StreamingReplyPreview.tsx`、`src/components/StudioControlDock.tsx` 与 `src/components/CodeExportDrawer.tsx`。
  - 将全部可替换的品牌标签、虚构模型角色、快捷提示语、附件样本与模拟流式回复集中在 `src/content.ts` 与 `src/data/` 中，确保修改提示词变量即可一致适配整个工作台。

## 变量
- [BRAND] — 虚构 AI 工作室名称（默认：「隼影智核」）。显示在顶部工作台栏与默认模型系列中的简洁虚构品牌名。
- [STUDIO_TITLE] — 组件工作台顶栏标题（默认：「提示词输入工作台」）。位于顶栏品牌图标旁的简短标题。
- [DEFAULT_MODEL] — 默认虚构前沿模型名（默认：「隼影-4 全模态」）。预选中在形变模型选择胶囊中的虚构模型名称。
- [ASSISTANT_ROLE] — 默认智能体专长角色（默认：「系统架构助手」）。显示在模拟流式回复卡片顶部的简短角色副标。
- [PLACEHOLDER_PROMPT] — 输入框占位提示语（默认：「向隼影提问：排查边缘延迟、重构组件，或解析附件文档…」）。空输入框中富有引导感的单行提示文案。
- [CREDIT] — 在页脚保留一个低调的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/ai-streaming-prompt-composer（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你替换了变量值，请同步按同等篇幅、语气和结构改写所有标题、文案、标签与视觉内容；布局、色彩、排版与动效规范保持不变。
请将所有文案、素材路径与链接集中在单一内容文件（如 `src/content.ts`）中并按区块索引，方便日后无需改动组件代码即可直接换皮。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/ai-streaming-prompt-composer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
