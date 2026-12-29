> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 可拖拽双栏代码与实时预览面板组件

请严格按照下方规范构建此独立 UI 组件页面。将其中的 [VARIABLES] 替换为你自己的内容；其余架构、视觉与动效细节保持完全一致。

## 简介
面向 [BRAND] 的纯净摄影棚舞台（Pure Studio Stage）独立 UI 组件，居中呈现于均一纯色清透雪花瓷白画布（#F8FAFC）之上，不带任何常驻顶栏、导航栏、营销宣传文案、侧边栏或页脚。组件展示一张极简终端 Bento 风格的双栏代码与实时预览工作台卡片，包含：（1）清朗白色顶栏，展示设计令牌文件名（[TOKEN_FILE]）、三枚可点击快捷分栏比例胶囊（「35/65」「50/50」「65/35」，默认激活「50/50」）、实时比例读数以及一键「Copy CSS」按钮；（2）左侧交互式 CSS 令牌代码面板（在雪花瓷白外框内以深墨终端 #0F172A 营造利落对比），清晰排布带行号的 CSS 自定义属性（--accent、--radius、--blur、--ring-opacity），每项核心令牌值均为可直接点击的交互胶囊/色点：点击 --accent 在靛蓝（#4F46E5）、翠绿（#059669）、珊瑚红（#E11D48）与暖琥珀（#D97706）之间即时切换；点击 --radius 在 8px、16px 与 24px 间切换；点击 --blur 在 0px、12px 与 24px 间切换，代码行下方同步附带直觉单点色板与数值微胶囊；（3）带磁吸顿挫感的垂直拖拽分隔手柄（支持指针捕获拖拽与键盘左右方向键微调），内置三枚 35% / 50% / 65% 磁吸刻度点并在拖拽时浮现等宽实时比例胶囊；（4）右侧清亮瓷白实时预览面板，以细腻几何点阵与双层柔和色块衬底凸显半透明迷你 UI 组件卡片（展示 [PREVIEW_CARD_TITLE]、[PREVIEW_METRIC]、主强调色 CTA 按钮与状态脉动徽标），任一 CSS 令牌点击均实时丝滑响应；（5）严格由用户手势触发的克制 Web Audio 磁吸刻度与点击微响，并将声音静音、Controls 控制浮层与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一折叠收纳于右下角带有 data-vf-stage-chrome 属性的悬浮胶囊条中。

- 目标受众：构建交互式组件文档、设计令牌指南与极简在线代码演练场的设计系统工程师、前端组件库作者与技术文档设计师。
- 核心目标：在均一雪花瓷白摄影棚舞台上，以真实可复用的工作台尺寸呈现一张建筑感极简终端双栏分屏代码与实时预览卡片，让访客亲手拖拽磁吸分隔条、点击比例预设、轻点 CSS 令牌实时驱动右侧预览卡片变化并一键复制干净 TSX 代码。
- 视觉调性：建筑级雪花瓷白通透秩序融合深墨终端代码锋芒——触感精准、零冗余杂讯、一眼可读且即时反馈。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。零后端、零服务端代码、零外部 API 请求。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './'、plugins: [react(), tailwindcss()] 以及 build: { sourcemap: false, minify: 'esbuild' }。
  - 在 src/main.tsx 中本地自托管引入 @fontsource/plus-jakarta-sans (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)，严禁任何外部 CDN 链接。
  - 按清晰模块化结构组织源码：src/content.ts、src/types/workbench.ts、src/lib/tokenPresets.ts、src/lib/splitAudio.ts、src/lib/codeExport.ts、src/hooks/useReducedMotion.ts、src/components/ResizableSplitWorkbench.tsx、src/components/TokenCodePane.tsx、src/components/LivePreviewPane.tsx、src/components/StageCornerChrome.tsx、src/components/ControlsPopover.tsx、src/components/CodeDrawer.tsx、src/App.tsx、src/main.tsx 与 src/index.css。
  - 将右下角外层悬浮舞台控件容器（包含声音静音切换、Controls 按钮与浮层、Code 代码抽屉触发器与滑出抽屉）严格固定于 fixed bottom-4 right-4（距边 16px），并务必在该外层固定包装元素上添加精确的 HTML 属性 data-vf-stage-chrome，确保卡片缩略图与悬停预览视频自动隐藏角落控件，同时实时演示页保持 100% 可交互。
  - 在 ResizableSplitWorkbench.tsx 中通过指针捕获实现丝滑水平拖拽垂直分隔手柄，桌面端将左侧栏宽平稳限制在 30% 至 70% 区间（在 < 640px 窄屏移动端优雅切换为上代码、下预览的零溢出垂直堆叠布局）。在 35%、50%、65% 正负 2.5% 范围内触发磁吸吸附并点亮对应磁吸刻度点、拖拽时显示实时比例浮标、完整支持键盘无障碍操作（role='separator'、aria-valuenow、ArrowLeft/ArrowRight 步进 5%、Home 35%、End 65%），点击顶栏「35/65」「50/50」「65/35」胶囊时以平滑动画切换分栏。
  - 让左侧 CSS 代码面板无需任何键入即可零门槛交互：以等宽字体渲染逼真的 `:root { ... }` 与 `.preview-card { ... }` 代码片段，其中 `--accent`、`--radius` 与 `--blur` 数值均为自带清晰悬停外环的可点击内联高亮按钮，同时在代码区正下方整齐排布一键快捷微选择器（4 枚主色色点：靛蓝 #4F46E5、翠绿 #059669、珊瑚红 #E11D48、暖琥珀 #D97706；3 枚圆角胶囊：8px、16px、24px；3 枚模糊胶囊：0px、12px、24px）。点击代码内联值或下方胶囊均可立即更新实时 CSS 状态、轻闪对应代码行并同步刷新右侧预览卡片。
  - 精心构建 LivePreviewPane.tsx 使每项 CSS 令牌变动均呈现强烈且赏心悦目的视觉反馈：在右侧预览区内部铺设克制的建筑点阵与两枚位于迷你卡片正后方的柔和几何层次图形，使 `--blur` 在 0px、12px、24px 间切换时呈现一眼可辨的磨砂玻璃折射差异；将 `--radius` 直接绑定至迷你卡片及其内部主按钮圆角；将 `--accent` 实时驱动状态脉冲点、图标徽标、柔和描边、微型延迟进度条以及迷你卡片内可交互的「Deploy Token」按钮。
  - 在 src/lib/splitAudio.ts 中以纯 Web Audio API 合成细腻触感声效（零外部音频文件，严格在用户直接指针/键盘手势内初始化）：拖拽越过 35% / 50% / 65% 磁吸点或点击比例胶囊时触发清脆微动棘轮轻响，点击任意 CSS 令牌值时触发清透轻敲声，全面服从 data-vf-stage-chrome 内的静音开关。
  - 保持 src/components/ResizableSplitWorkbench.tsx、TokenCodePane.tsx、LivePreviewPane.tsx、tokenPresets.ts 与 splitAudio.ts 与 StageCornerChrome 完全解耦，使 Code 抽屉可导出干净、独立、零 CDN 的 shadcn/Tailwind + React TypeScript 组件代码（ResizableSplitPreview.tsx）并支持一键复制 TSX。

## 变量
- [BRAND] — 页面标题与导出 TSX 注释中的虚构设计系统品牌名（默认值：「构架界面」）。简短虚构 UI 组件库名，绝不使用真实设计工具或编辑器商标。
- [TOKEN_FILE] — 分屏工作台顶栏展示的 CSS 令牌文件名（默认值：「draftframe-tokens.css」）。不含日期的小写连字符 CSS 文件名。
- [PREVIEW_CARD_TITLE] — 右侧实时预览面板中渲染的迷你 UI 卡片标题（默认值：「实时同步节点」）。2–4 词的精炼虚构 UI 微件标题。
- [PREVIEW_METRIC] — 预览迷你卡片内展示的实时遥测数据（默认值：「14ms p95 · 运行正常」）。不含日期的简短产品指标文案。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/resizable-split-code-preview-pane 的小号「Template by VibeFather」署名链接（默认：yes；删除此行可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你替换了变量值，请同步改写所有标题、段落与标签文案，保持同等篇幅、语气与结构；布局、配色、字体与动效严格遵循设计规范。
将全部文案、令牌预设与链接集中在单一内容文件（例如 `src/content.ts`）中按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/resizable-split-code-preview-pane?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
