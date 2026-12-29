> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 弹簧物理底部抽屉面板

请严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的值；其余设计、布局、交互与技术细节保持原样。

## 简介
为 [BRAND] 打造的纯粹极简工作室舞台，铺展于全屏 `100dvh` 锐利工作室纯白（`#FFFFFF`）画布之上，正中央以英雄级比例悬浮呈现单个雕塑感交互式「弹簧物理底部抽屉面板」（Spring Bottom Sheet Drawer）预览卡片。首屏首次绘制时，底部抽屉即**默认处于 58% 平衡停靠档位展开状态**，令精密加工触感拉手、可点选的 `40% / 65% / 90%` 吸附档位胶囊、带顶部橡皮筋过拉阻尼的连续指针下拉关闭物理、实时联动缩放的景深背景层，以及抽屉内部清爽可交互的操作行在第一时间即可触摸把玩。关闭抽屉后会立刻浮现居中的「重新打开抽屉」胶囊按钮，支持无限次测试展开、拖拽、吸附与关闭循环。全屏无顶部导航栏、无常驻展开的预设控制栏、无常驻代码条、无页脚——仅在右下角静置一枚高度不超过 40px、默认收拢的半透明悬浮胶囊（`Controls` + `Code`），点击展开玻璃态参数浮层（全站唯一统一的 4 套表面材质切换器、弹簧物理滑块、手势解锁的 Web Audio 音效开关）或右侧滑出的一键复制 TSX 代码抽屉，底层由干净解耦的独立 React 19 + Tailwind CSS 4 可复用组件驱动。

- 目标受众：需要在 React 中打造高质感手势底部抽屉、物理弹层与弹簧交互表面的前端工程师、设计工程师与产品团队。
- 核心目标：让访客在首屏第一时间即可拖拽已展开的底部抽屉、体验带速度惯性预测的 `40% / 65% / 90%` 档位吸附与顶部橡皮筋阻力、实时观察景深背景层连续缩放、无限次关闭与重新打开、在收拢的悬浮浮层中实时调校弹簧物理参数，并一键复制自包含的可复用 React TSX 模块。
- 视觉调性：博物馆级瑞士工作室极简美学——锐利建筑留白、精密硬件触感、丝滑阻尼弹簧物理与零冗余界面的纯粹克制。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT), react-dom (MIT), motion (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 以及 `build: { sourcemap: false, minify: 'esbuild' }`。
  - 在 `src/main.tsx` 中引入 `@fontsource/plus-jakarta-sans`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600），确保所有字体均本地打包、零外部 CDN 请求。
  - 在 `src/index.css` 中配置 Tailwind CSS v4 `@import "tailwindcss";`、自定义 `@theme` 字体变量、纯白工作室表面材质 CSS 自定义属性、触控设备自动隐藏快捷键提示的 `.kbd-chip` 规则（`@media (hover: none), (pointer: coarse) { .kbd-chip { display: none !important; } }`）以及 `prefers-reduced-motion` 降级规则。
  - 将代码库清晰拆分为 19 个模块化 TypeScript 与 React 文件：`src/main.tsx`、`src/App.tsx`、`src/index.css`、`src/content.ts`、`src/types/sheet.ts`、`src/data/presets.ts`、`src/lib/sheetPhysics.ts`、`src/lib/soundEngine.ts`、`src/lib/tsxGenerator.ts`、`src/lib/syntaxHighlight.ts`、`src/hooks/useReducedMotion.ts`、`src/hooks/useSheetDrag.ts`、`src/components/SpringBottomSheet.tsx`、`src/components/SheetBackdropScene.tsx`、`src/components/SheetActionList.tsx`、`src/components/StudioStage.tsx`、`src/components/FloatingStudioPill.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeSlideOverDrawer.tsx`。
  - 将独立可复用组件干净隔离在 `src/components/SpringBottomSheet.tsx` 中，提供清晰的 TypeScript 属性接口（`open`、`onOpenChange`、`initialDetent`、`snapDetents`、`stiffness`、`damping`、`rubberResistance`、`accentHex`、`finish`、`onSnap`、`onProgressChange`、`children`），且完全不含演示舞台外壳，方便开发者直接复制或导入使用。
  - 在 `src/lib/sheetPhysics.ts` 中实现确定性速度感知档位预测与对数型顶部橡皮筋过拉阻尼，并在 `src/hooks/useSheetDrag.ts` 中实现基于 Pointer Capture 的 60fps 连续拖拽追踪，让鼠标与触控屏拖拽均紧贴指针。
  - 将 [BRAND]、[WORKSPACE_LABEL]、[SHEET_TITLE]、[PRIMARY_ACTION]、[ACCENT_HEX] 以及示例抽屉操作行、90% 展开态扩展设置与材质配色令牌集中管理于 `src/content.ts`，确保修改变量时实时组件与生成的复制 TSX 代码同步生效。

## 变量
- [BRAND] — 虚构工作室产品名（默认：「素笺」）。显示在预览卡片景深工作区及 TSX 接入示例中的简短虚构产品名称。
- [WORKSPACE_LABEL] — 景深背景工作区标题（默认：「素笺文稿」）。呈现在展开抽屉后方实时缩放景深层上的 2-4 字简洁标题。
- [SHEET_TITLE] — 底部抽屉头部标题（默认：「分享与导出」）。位于抽屉内部触感拉手正下方的主标题。
- [PRIMARY_ACTION] — 首条置顶核心操作名称（默认：「发布实时链接」）。抽屉顶部使用 [ACCENT_HEX] 强调色徽标并在点击后即时确认反馈的首条可交互行。
- [ACCENT_HEX] — 主交互强调色值（默认：「#2563EB」）。用于当前激活吸附档位胶囊、核心操作徽标与复制 TSX 按钮的高对比度强调色。
- [CREDIT] — 在页脚保留一行小号「Template by VibeFather」链接指向 https://vibefather.ai/t/spring-bottom-sheet-drawer（默认：是；删除本行即可移除）

「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与画面描述；布局、色彩、排版与动效保持不变。
请将全部文案、图片路径与链接保存在单个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/spring-bottom-sheet-drawer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
