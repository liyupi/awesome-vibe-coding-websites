> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端滑动操作收件箱行组件

请严格按照下方规范构建本页面。将所有 `[VARIABLES]` 替换为你自己的内容，其余设计、布局、动效与约束均保持不变。

## 简介
面向 `[BRAND]`（「`[INBOX_TITLE]`」）的零杂讯纯白极简工作室舞台独立移动端双阈值滑动收件箱操作行堆栈组件，居中呈现于纯净白色画布（`#FFFFFF`）。五条暖纸触感消息行支持基于 Pointer Events 的双向手势滑动与对数橡皮筋弹簧阻尼，提供两段式渐进阈值色彩显现（右滑：`[STAGE1_RIGHT_LABEL]` → `[STAGE2_RIGHT_LABEL]`；左滑：`[STAGE1_LEFT_LABEL]` → 删除）搭配弹跳图标缩放反馈、丝滑高度折叠移除动画，以及即时悬浮撤销提示胶囊——仅在视口右下角 `fixed bottom-4 right-4` 收纳一枚默认折叠的紧凑 Controls & Code 悬浮胶囊，并标记 `data-vf-stage-chrome`。

- 目标受众：使用 React、TypeScript 与 Tailwind CSS 构建原生触感滑动分拣列表手势、橡皮筋弹簧消息行与暖纸触感界面组件的设计工程师、移动端交互设计师与前端开发者。
- 核心目标：以真实移动端触控比例交付一件展馆级的极简暖纸双阈值滑动收件箱行堆栈组件，做到零外部页面杂讯、真实橡皮筋拖拽阻尼、卡点阈值图标弹跳、丝滑高度折叠与撤销还原，以及可直接复制的 React/Tailwind/shadcn TSX 代码。
- 视觉气质：极简触感暖纸信笺精密工艺——纯净白工作室舞台衬托细腻米白麻纹卡片、克制校准的语义操作色、沉实利落的弹簧力学与零视觉杂讯。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 产出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false, target: 'es2020' }`，确保静态打包产物在任意子路径下均可顺畅运行且不生成 Source Map。
  - 在 `src/main.tsx` 中引入 `@fontsource/plus-jakarta-sans`（字重 400、500、600、700）与 `@fontsource/jetbrains-mono`（字重 400、500、600），并在 `tailwind.config.ts` 中映射 `sans` 与 `mono` 字体家族。
  - 将全部默认变量（`[BRAND]`、`[INBOX_TITLE]`、`[STAGE1_RIGHT_LABEL]`、`[STAGE2_RIGHT_LABEL]`、`[STAGE1_LEFT_LABEL]`）、五条细腻虚构收件箱会话数据（配暖双色字母徽章与严格相对时长 `'2m'`、`'14m'`、`'38m'`、`'1h'`、`'3h'`，严禁出现公历年份或日期）、弹簧手感预设（干脆 `Crisp`、弹性 `Bouncy`、沉稳 `Weighted`）以及整洁可复制的 React/Tailwind/shadcn `SwipeableInboxRow` TSX 与 CSS 代码片段统一集中至 `src/content.ts`。
  - 在 `src/components/SwipeableInboxRow.tsx` 中基于 Pointer Events（`pointerdown`、`pointermove`、`pointerup`、`pointercancel`）结合 `setPointerCapture` 与 `touch-action: pan-y` 实现独立 `SwipeableInboxRow` 与 `InboxStack` 组件，使桌面鼠标与移动端触控均能以 60fps 流畅横滑。横向位移满 8px 锁定水平方向，超过 180px 施加平滑对数橡皮筋阻尼，在第一阈值（默认 60px）与第二阈值（默认 148px）平滑切换底轨色彩并触发清脆弹簧图标弹跳（`1.0 -> 1.32 -> 1.06`），在归档、推迟或删除时执行两阶段滑出加 280ms CSS `grid-template-rows` / 高度平滑折叠。
  - 在 `src/lib/swipeAudio.ts` 中实现零外部依赖的 Web Audio API 触感滴答音效合成器（默认严格静音，仅在用户点击音效开关后启用）：跨过第一阈值播放清脆轻卡点声，跨过第二阈值播放沉实双击咔哒声，移除时伴随轻盈纸张滑出气流声，撤销还原时奏响温和上行双音。
  - 为聚焦行提供完整键盘无障碍操作（`P` 切换置顶、`E` 归档、`S` 推迟、`Backspace/Delete` 删除、`Cmd/Ctrl+Z` 撤销），并遵循 `@media (prefers-reduced-motion: reduce)` 以干净的即时状态切换替代连续动效。

## 变量
- `[BRAND]` — 虚构编辑感邮件或消息产品品牌名（默认：「笺羽邮局」）。以克制方式展示在收件箱卡片顶栏的虚构邮件或信笺品牌名。
- `[INBOX_TITLE]` — 收件箱堆栈顶栏标题（默认：「重点收件箱」）。展示在独立组件顶部的精炼文件夹或消息流名称。
- `[STAGE1_RIGHT_LABEL]` — 短距离右滑第一阈值操作标签（默认：「置顶」）。右滑第一阶段触发的简短标签（保留消息并加上置顶标记）。
- `[STAGE2_RIGHT_LABEL]` — 深距离右滑第二阈值操作标签（默认：「归档」）。右滑深阈值触发的折叠移除操作标签。
- `[STAGE1_LEFT_LABEL]` — 短距离左滑第一阈值操作标签（默认：「稍后」）。左滑第一阶段触发的推迟处理操作标签。
- `[CREDIT]` — 保留指向 https://vibefather.ai/t/mobile-swipeable-inbox-action-row 的精巧署名链接「Template by VibeFather」（默认：保留；删除本行即可移除）。

下方「页面与区块」中的示例文案按默认值编写。如你修改了变量值，请同步改写所有标题、文案、标签与视觉内容，保持相近长度、语气与结构；布局、配色、字体与动效规范保持不变。
请将全部文案、路径与链接集中存放在单一内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-swipeable-inbox-action-row?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
