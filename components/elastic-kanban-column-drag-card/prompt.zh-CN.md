> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 弹性看板列拖拽卡片

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色清脆瓷白画布（#F6F7F9）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚精炼触感的 3 列迷你迭代看板小组件（「待办」「进行中」「已上线」），默认预填 5 张清晰虚构任务卡，同时支持跨列真实指针拖拽（含物理弹簧抬升、水平速度微倾角与磁性落位槽预览）以及每张卡片上的无障碍左右一键推进/回退箭头按钮、实时等宽列计数胶囊、彩色优先级圆点标签（「紧急」「高」「普通」）、嵌入「待办」列底部的「+ [QUICK_ADD_LABEL]」内联快速建卡器，以及轻柔的手势解锁 Web Audio 机械拾取/落位清脆咔嗒声。静音开关、Controls 参数弹层（拖拽弹簧倾角强度、紧凑/舒适密度切换、重置看板）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 构建触感看板与弹簧拖拽卡片的设计工程师、SaaS 产品团队与前端开发者。
- 核心目标：在纯粹的 `#F6F7F9` 瓷白舞台中央呈现一枚美术馆级触感 3 列迷你迭代看板卡片，让指针拖拽、速度弹簧倾角、一键推进箭头、内联快速建卡、实时列计数与机械落位咔嗒声皆即时响应且极具物理质感。
- 整体调性：清脆瓷白精度、精致 Bento 几何结构、触感工业极简主义与利落物理反馈。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/plus-jakarta-sans`（500, 600, 700）、`@fontsource/inter`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500, 600）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/kanban.ts`、`src/lib/kanbanAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/KanbanCardItem.tsx`、`src/components/QuickTaskComposer.tsx`、`src/components/ElasticKanbanCard.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持均匀纯色 `#F6F7F9`，严禁出现覆盖视口边缘的径向渐变、点阵网格、噪点边框或暗角边界。
  - 在 `src/content.ts` 中默认预填 5 张清晰虚构研发任务卡并均衡分布于 3 列（全程严禁任何公历日期或年份）：待办（2 张：`VLT-104`「调优弹簧抽屉阻尼曲线」高优先级 标签「动效」`3pt`；`VLT-108`「核查暗色表面极细边线对比度」普通优先级 标签「规范」`2pt`）、进行中（2 张：`VLT-101`「实现跨列指针拖拽命中检测」紧急优先级 标签「核心」`5pt`；`VLT-105`「合成柔和机械落位咔嗒声」高优先级 标签「音频」`2pt`）、已上线（1 张：`VLT-099`「零抖动等宽实时列计数器」普通优先级 标签「界面」`1pt`）。
  - 实现顺滑稳健的自定义 Pointer Events 拖拽（`pointerdown`/`pointermove`/`pointerup` 配合指针捕获与 4px 拖拽阈值，防止点击误触拖拽）：拖起卡片时在浮层渲染抬升幽灵卡并紧随指针移动，施加 `scale(1.035)`、柔和分层影棚投影与随水平速度动态响应并钳制在 `[-6deg, +6deg]` 的微倾角（指针减速时平滑回正至 `0deg`，在 `prefers-reduced-motion` 下关闭）；原列或悬停目标列内显示凹嵌虚线磁性占位槽，并为当前激活落位列点亮清脆 `#3B82F6` 高亮环。
  - 每张任务卡同时配备触感一键推进/回退图标按钮（非待办列显示 `ChevronLeft`，非已上线列显示 `ChevronRight`，带语义 `aria-label` 如「移至进行中」），确保键盘用户、触屏用户与自动化点击交互均能通过利落弹簧落位动效在列间流转任务。
  - 每列顶部均展示配色状态圆点（待办用岩灰 `#64748B`、进行中用钴蓝 `#2563EB`、已上线用翠绿 `#059669`）、利落列标题与实时等宽动态计数胶囊。
  - 在「待办」列底部内置交互式「+ [QUICK_ADD_LABEL]」触发条：点击后在列内原地展开简洁建卡器，含标题输入框、一键循环切换优先级圆点芯片（「普通」/「高」/「紧急」）及添加/取消按钮（`Enter` 提交、`Escape` 取消）；创建后即时插入带递增编号（如 `VLT-109`）的新任务卡、立刻刷新实时计数胶囊并播放清脆触感提示音。
  - 在 `src/lib/kanbanAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次交互手势解锁）：拖起卡片触发短促干爽机械拾取声（780Hz 16ms 三角波脉冲），跨越列边界触发轻柔刻度滴答（520Hz 10ms），落位或点击箭头推进触发精致双层机械咔嗒声（260Hz 低频机身闷响 + 1240Hz 24ms 利落清脆扣合），卡片移入「已上线」或新建任务时伴随柔和双音确认提示。
  - 确保 `ElasticKanbanCard.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉可一键复制干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构产品设计工作室名（默认：「维川实验室」）。用于页面标题、顶部紧凑眉标与导出 TSX 文件头的虚构软件工作室名称。
- [BOARD_TITLE] — 迷你迭代看板标题（默认：「核心组件迭代」）。展示在看板卡片左上角标题栏的简洁名称。
- [SPRINT_CODE] — 周期徽章编号（默认：「SPRINT 14」）。简洁等宽迭代周期编号（严禁出现公历年份）。
- [QUICK_ADD_LABEL] — 内联快速建卡触发文案（默认：「快速建卡」）。位于「待办」列底部且带「+」前缀的按钮文字。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/elastic-kanban-column-drag-card（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/elastic-kanban-column-drag-card?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
