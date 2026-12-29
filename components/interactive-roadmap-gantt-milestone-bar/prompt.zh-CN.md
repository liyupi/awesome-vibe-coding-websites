> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 交互式路线图甘特里程碑条

严格按照以下规范构建此页面。将所有 [VARIABLES] 替换为你的业务内容，其余设计、布局、色彩与动效细节保持不变。

## 简介
为 [BRAND] 打造的博物馆级独立交互式产品路线图甘特里程碑条组件，居中呈现于零干扰的静谧工作区工作室画布（`#FBFBF9`）之上。支持水平拖拽并按网格吸附的里程碑进度条、左右边缘工期缩放手柄、可实时拖动的内部完成度调节滑块、常青的季度与月度缩放切换（零公历年份与具体日期）以及即时状态胶囊筛选。右下角配备带 `data-vf-stage-chrome` 属性的极简悬浮工具胶囊，提供 Web Audio 吸附滴答音效开关、布局重置、明暗画布切换以及可一键复制的 React / Tailwind TSX 代码抽屉。

- 目标受众：需要直接操纵式交互路线图时间线小组件的产品工程师、SaaS 开发者与设计系统团队。
- 核心目标：在真实卡片比例内提供丝滑的指针驱动甘特拖拽、边缘缩放与进度擦洗体验，确保移动端零横向溢出并提供可直接复用的 React TSX 代码。
- 视觉语气：静谧、有序、具编辑感与触感——将淡雅纸墨层次与精准物理网格段落感融为一体。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、framer-motion (MIT)、@fontsource/dm-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态产物在任意相对路径下稳定运行。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体包：`@fontsource/dm-sans/400.css`、`@fontsource/dm-sans/500.css`、`@fontsource/dm-sans/600.css`、`@fontsource/dm-sans/700.css`、`@fontsource/ibm-plex-mono/400.css`、`@fontsource/ibm-plex-mono/500.css`。
  - 在 `tailwind.config.js` 中配置 `fontFamily` 令牌：`sans -> ['DM Sans', 'system-ui', 'sans-serif']`、`mono -> ['IBM Plex Mono', 'monospace']`。
  - 将全部初始里程碑数据、负责团队、状态元数据、常青季度/月度时间刻度与品牌变量统一存放于 `src/content.ts`。
  - 编写纯 Web Audio API 振荡器合成的 `src/sound.ts`（时间单位吸附或每调节 5% 进度时播放柔和机械滴答声；默认静音，仅在用户开启音效后生效）。
  - 采用 Pointer Events（`onPointerDown` + `setPointerCapture`）在鼠标与触屏设备上实现流畅拖拽、边缘缩放与进度滑块擦洗，并外包 Framer Motion `MotionConfig reducedMotion='user'`。

## 变量
- [BRAND] — 工作区或产品名称（默认值：「云隼平台」）。展示于路线图顶栏与可复制 TSX 默认配置中的虚构工作区名。
- [ROADMAP_TITLE] — 时间线卡片主标题（默认值：「平台版本发布路线图」）。独立甘特小组件内部的主标题。
- [ACTIVE_HORIZON] — 当前周期标记文案（默认值：「第 3 周期进行中」）。固定于纵向当前进度基准线的常青标签（不含任何公历日期）。
- [SUMMARY_LABEL] — 底部汇总指标名称（默认值：「加权完成度」）。显示于底部实时汇总里程碑完成率读数旁的标签。
- [CREDIT] — 保留底部轻量的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/interactive-roadmap-gantt-milestone-bar（默认保留；删除此行即可移除）

以下「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按同等篇幅、语气与结构重写全部标题、说明与标签；布局、配色、字体与动效保持不变。
请将所有文案、资源路径与链接集中存放于单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/interactive-roadmap-gantt-milestone-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
