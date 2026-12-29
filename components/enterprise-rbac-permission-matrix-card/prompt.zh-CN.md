> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 企业级 RBAC 权限矩阵卡片

严格按照以下规范构建此页面。将所有 [VARIABLES] 替换为你的业务内容，其余设计、布局、色彩与动效细节保持不变。

## 简介
为 [BRAND] 打造的博物馆级独立 B2B SaaS 角色访问控制（RBAC）权限矩阵卡片，居中呈现于零干扰的纯色暖羊皮纸工作室画布之上。默认直接以高辨识度活跃状态打开，展示展开的权限分组、支持全选/半选/关闭三态的级联角色总开关、带有物理弹簧手感的开关胶囊、已修改单元格的细微差异标记，以及配备重置与保存确认动效的实时未保存变更操作栏。右下角配备带 `data-vf-stage-chrome` 属性的极简悬浮工具胶囊，提供 Web Audio 音效开关、画布明暗主题预览以及可一键复制的 React / Tailwind TSX 代码抽屉。

- 目标受众：需要在工作区设置中集成企业级角色与权限控制的前端工程师、设计系统团队及 B2B SaaS 产品开发者。
- 核心目标：交付一款比例真实、即插即用的 RBAC 矩阵组件，兼顾物理弹簧触感工艺、精准的级联状态联动、390px 移动端零溢出体验以及可直接复用的 React TSX 代码。
- 视觉语气：温润、专业、具触感且克制考究——将人文编辑排版清晰度与企业级安全控制精度融为一体。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、framer-motion (MIT)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态产物可在任意相对子路径下正常运行。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字重：`@fontsource/fraunces/500.css`、`@fontsource/fraunces/600.css`、`@fontsource/plus-jakarta-sans/400.css`、`@fontsource/plus-jakarta-sans/500.css`、`@fontsource/plus-jakarta-sans/600.css`、`@fontsource/plus-jakarta-sans/700.css`、`@fontsource/jetbrains-mono/400.css`、`@fontsource/jetbrains-mono/500.css`。
  - 在 `tailwind.config.js` 中配置 `fontFamily` 令牌：`serif -> ['Fraunces', 'Georgia', 'serif']`、`sans -> ['Plus Jakarta Sans', 'system-ui', 'sans-serif']`、`mono -> ['JetBrains Mono', 'monospace']`。
  - 将所有品牌文案、角色定义、权限分组、初始基线状态、预置差异覆盖项与策略预设统一集中管理于 `src/content.ts`。
  - 编写轻量的 `src/sound.ts` 工具模块，仅使用 Web Audio API 振荡器（零外部音频文件）合成细腻的机械切换咔嗒声、分组级联提示音与保存确认音；默认静音，仅在用户主动开启音效后播放。
  - 通过 Framer Motion `MotionConfig reducedMotion='user'` 与 CSS 媒体查询全面遵循 `prefers-reduced-motion`。

## 变量
- [BRAND] — 工作区或产品名称（默认值：「青杉协同」）。展示于卡片范围标签与可复制 TSX 默认配置中的虚构工作区名。
- [WORKSPACE_SCOPE] — 权限策略标题（默认值：「工作区访问权限矩阵」）。独立 RBAC 卡片内部的主标题。
- [POLICY_PRESET] — 默认预设标签（默认值：「均衡协作方案」）。卡片顶栏高亮展示的当前角色预设标签。
- [SECURITY_NOTE] — 底部审计说明（默认值：「策略更新将在数秒内同步至所有活跃令牌。」）。无未保存修改时展示的简短运行状态说明。
- [CREDIT] — 保留底部轻量的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/enterprise-rbac-permission-matrix-card（默认保留；删除此行即可移除）

以下「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按同等篇幅、语气与结构重写全部标题、说明与标签；布局、配色、字体与动效保持不变。
请将所有文案、资源路径与链接集中存放于单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/enterprise-rbac-permission-matrix-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
