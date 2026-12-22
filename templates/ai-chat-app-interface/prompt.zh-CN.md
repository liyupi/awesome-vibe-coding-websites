> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AI 聊天应用界面

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [WORKSPACE] 构建完整的浏览器本地 AI 聊天工作区 [BRAND]。初始演示严格使用默认变量值。首屏即呈现一段已填充好的完整对话——内含高亮代码回答与 Markdown 对比表格、深梅紫色历史侧边栏以及鲜明珊瑚橙发送操作按钮。实现完整的交互闭环、浅色/深色主题切换、可编辑的助手角色配置以及持久化本地附件。

- 目标受众：希望在专注环境中推进 [PROJECT] 工作的 [AUDIENCE]。
- 核心目标：让 [USER_NAME] 能够条理清晰地整理对话、向 [ASSISTANT_NAME] 获取实用的本地示例回复、随时修订提问，并在多次访问间保留工作区状态。唯一预留的未来扩展接口是一个独立的 `sendMessage` 适配器；交付的静态站点不发出任何外部网络请求。
- 语调风格：温暖、简洁、周到且务实。结合具体的产品开发示例与克制的幽默感，不夸大 AI 能力，不堆砌营销式首屏横幅。

## 技术栈
- 框架：Vite + React + TypeScript
- 样式：Tailwind CSS 4 + CSS 变量
- 依赖库：react (MIT)、react-dom (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、react-markdown (MIT)、remark-gfm (MIT)、highlight.js (BSD-3-Clause)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - Vite 配置 `base: './'`、`build.sourcemap: false`，启用 React 与 Tailwind Vite 插件，直接将静态文件构建到 `dist/`。
  - 将全部界面文案、变量默认值、预置对话内容、角色默认配置与本地回复语料库集中在 `src/content.ts` 中；组件统一引用该数据源，切勿重复硬编码文案。
  - 使用强类型的 React reducer 或同等轻量的状态层管理对话列表、草稿、角色配置、附件以及当前活跃流标识，无需引入第三方状态管理库。
  - 在 `src/adapters/sendMessage.ts` 中将唯一的回复边界实现为可中止的异步生成器（abortable async generator）。所有发送、重试、重新生成与编辑重发均调用该接口；严禁调用真实模型 API。
  - 使用 `react-markdown` 配合 `remark-gfm`，并通过自定义代码渲染器仅对纯代码文本应用 `highlight.js`。禁用原始 HTML 渲染与不安全 URL 协议，绝不高亮或执行任意 HTML。
  - 仅按需引入本地字体字重：Space Grotesk 500/600/700、DM Sans 400/500/600/700、IBM Plex Mono 400/500。用 CSS 变量定义两套精确配色方案，并以自定义 keyframes 实现细腻的微动效。
  - 以 `index.html` 作为唯一页面，用客户端状态驱动整个工作区，无需路由库。将文档标题设为 [BRAND]，并绘制原创本地 SVG favicon。
  - 创建 `ASSETS.md`，记录本地打包的图标/字体包以及原创代码绘制图形的来源 URL、作者与许可协议；不包含任何远程视觉素材。
  - 当变量保持默认时，严格沿用全部默认值与预置项目文案；若后续修改了变量，则同步连贯地重写所有相关正文、系统提示词、代码片段、文件名与附件文本，同时保留原有结构、配色与功能。

## 变量
- [BRAND] — 助手应用名称（默认值："梅线"）。虚构产品名；由此推导 favicon 标识与本地存储命名空间。
- [WORKSPACE] — 工作区名称（默认值："杜松工作室"）。显示在侧边栏中的虚构团队或个人工作区名称。
- [USER_NAME] — 你的显示名称（默认值："林知夏"）。虚构的工作区成员名；空状态问候语中展示其名字简称。
- [ASSISTANT_NAME] — 助手名称（默认值："米拉"）。显示在助手回复旁的虚构助手名；与角色标签分开呈现。
- [AUDIENCE] — 核心受众（默认值："小型产品团队"）。据此调整示例对话、快捷开场白与角色简介。
- [PROJECT] — 示例项目（默认值："一款协作笔记应用"）。默认对话围绕该项目的上线清单展开；若修改该值，请同步调整示例数据、表格行与附件内容。
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」署名链接，指向 https://vibefather.ai/t/ai-chat-app-interface（默认值：yes；删除本行即可移除）

以下「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、语调与结构重写所有标题、段落、标签与图片说明；布局、色彩、字体与动效保持如下规范不变。
请将所有文案、图片路径和链接集中在同一个内容文件中（例如 `src/content.ts`），按区块建立键名，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ai-chat-app-interface?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
