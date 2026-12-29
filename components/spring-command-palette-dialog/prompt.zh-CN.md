> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

## 纯净极简单品展示舞台（最高优先级视觉与架构规范）
- **全屏极简纯色画布**：首屏加载时（桌面端 1440×900 与移动端 390×844）铺满 100dvh 的纯粹深邃极黑画布（#040507），仅在悬浮指令栏背后保留极柔和的光学高光晕。
- **零干扰居中主角（杜绝工具台杂讯）**：画面正中央只放大陈列**这一个可交互原子组件本体**（占画面视觉重心 55%～68%，四周留足高级呼吸留白）。首屏**不要**放通栏顶部导航条，**不要**铺开多排预设与滑块控制面板，**不要**展开底部代码条，**绝对不要**出现任何页脚或 "Template by VibeFather" 字样。
- **角落极简折叠胶囊**：仅在右下角放置一枚克制轻盈的半透明悬浮胶囊（`Controls` 调参 + `Code` 源码按钮，高度 ≤ 40px，默认收起）。点击 `Controls` 弹出轻盈玻璃浮层（含唯一统一材质/主题切换、实时参数调节与点击触发式音效开关）；点击 `Code` 滑出极简源码抽屉，支持一键复制自包含的 React 19 + Tailwind CSS v4 TSX（零外部 CDN 链接）。
- **组件即拿即用**：将单品组件完整封装为独立可导出模块，确保开发者和 AI 编程工具可直接粘贴复用，无需拆解任何外围展示脚手架。

---

# 弹簧物理命令面板弹窗

请严格按照以下规范构建该网站。将所有 `[VARIABLES]` 替换为你自己的值；其余设计、布局、交互与技术细节保持原样。

## 简介
为 [BRAND] 打造的博物馆级独立原子 UI 组件工作室，聚焦于一个尺寸舒展、居中呈现且首屏默认展开即可直接交互的「弹簧物理命令面板弹窗」（Spring Command Palette Dialog）。核心特性包括：实时模糊搜索与匹配字符高亮、共享布局（shared-layout）弹簧滑动选中高亮行、带动态面包屑与 `Escape`/`Backspace` 逐级返回能力的嵌套子页面（Themes 主题、Shortcuts 快捷键、Recent 最近记录）、触控设备自动隐藏的快捷键徽章、手势触发的 Web Audio 机械导航音效、统一联动的黑曜石/瓷白/微光玻璃背景主题切换器、实时弹簧物理与行距密度控制栏，以及底部滑出的可复制 shadcn 兼容 React TSX 代码抽屉。

- 目标受众：需要打造键盘优先命令启动器与高质感交互弹窗的前端工程师、设计工程师与开发者工具团队。
- 核心目标：让访客在首屏第一时间即可输入模糊关键词、使用方向键上下浏览、钻取进入 Themes/Shortcuts/Recent 嵌套子页面、体验 `Cmd+K` 开关弹簧物理、实时调节弹簧刚度与列表密度，并一键复制自包含的 React + Tailwind v4 + Motion TSX 代码。
- 视觉调性：精密瑞士仪器工艺——克制、锐利、丝绒般柔和的工作室景深、灵敏的物理弹簧反馈、零视觉杂讯。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT), react-dom (MIT), motion (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, minify: 'esbuild' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/plus-jakarta-sans`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600），确保所有字体均本地打包、零外部 CDN 请求。
  - 在 `src/index.css` 中声明 Tailwind CSS v4 `@import "tailwindcss";`、自定义 `@theme` 字体变量、Obsidian/Porcelain/Glass 三套柔和工作室径向背景令牌、在触控设备上隐藏快捷键徽章的 `.kbd-chip` 工具类（`@media (hover: none), (pointer: coarse) { .kbd-chip { display: none !important; } }`），以及 `prefers-reduced-motion` 降级样式。
  - 将项目清晰拆分为 20 个模块化 TypeScript 与 React 文件：`src/main.tsx`、`src/App.tsx`、`src/index.css`、`src/content.ts`、`src/types/palette.ts`、`src/data/commands.ts`、`src/data/themes.ts`、`src/lib/fuzzySearch.ts`、`src/lib/physics.ts`、`src/lib/sound.ts`、`src/lib/codeGenerator.ts`、`src/lib/syntaxHighlight.ts`、`src/hooks/useCommandPalette.ts`、`src/hooks/useReducedMotion.ts`、`src/components/StudioHeader.tsx`、`src/components/StudioBackdrop.tsx`、`src/components/CommandPaletteDialog.tsx`、`src/components/CommandRow.tsx`、`src/components/ActionToast.tsx`、`src/components/ControlDock.tsx` 与 `src/components/CodeExportDrawer.tsx`。
  - 在 `src/lib/fuzzySearch.ts` 中实现确定性子序列模糊搜索算法，返回按相关度排序的命令列表及匹配字符索引数组，使每条命令的标题和副标题中所有命中字符都能精准高亮。
  - 将 [BRAND]、[WORKSPACE_NAME]、[SEARCH_PLACEHOLDER]、[PRIMARY_ACTION]、[ACCENT_HEX] 以及示例命令、快捷键列表和相对时间最近记录集中存放在 `src/content.ts` 中，确保修改变量时实时弹窗与生成的 TSX 代码同步更新。

## 变量
- [BRAND] — 虚构工作台品牌名（默认：「星纬」）。显示在顶部工作室栏、面包屑根节点与 TSX 使用示例中的简短虚构产品名。
- [WORKSPACE_NAME] — 当前工作区上下文标签（默认：「星纬核心空间」）。显示在命令执行确认提示和示例命令中的虚构项目工作区名称。
- [SEARCH_PLACEHOLDER] — 命令输入框占位提示语（默认：「搜索命令、子页面或主题...」）。命令面板顶部搜索框内简洁的单行引导提示。
- [PRIMARY_ACTION] — 置顶核心快捷动作名称（默认：「部署预览分支」）。页面初始加载时「快捷操作」分组下默认高亮的首条可执行命令。
- [ACCENT_HEX] — 主焦点与匹配高亮色值（默认：「#2563EB」）。用于选中行左侧高亮导轨、模糊匹配字符强调与主 CTA 按钮的高对比度强调色。
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」链接指向 https://vibefather.ai/t/spring-command-palette-dialog（默认：是；删除本行即可移除）

「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与画面说明；布局、色彩、排版与动效严格保持不变。
将全部文案、资源路径与链接集中保存在单个内容文件（例如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/spring-command-palette-dialog?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
