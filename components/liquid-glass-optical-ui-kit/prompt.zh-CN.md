> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 液态玻璃光学 UI 套件

请严格按照以下规范构建本网站。请将 [VARIABLES] 替换为你自己的内容，其余全部保持不变。

## 简介
为「[KIT_NAME]」打造一套 100% 原创、深度可交互的**光学液态玻璃 Web 组件工作台**，主标题为「[HERO_TITLE]」。整体布局采用精致的顶部工作室控制栏（含品牌字标、4 套背景切换：`晨曦植境`暖色渐变网格 / `深海焦散`钴蓝光波 / `画廊瓷白`洁净浅色 / `曜石网格`暗色、全局 `玻璃模糊度` + `折射率 IOR` + `镜面边缘高光` 实时调参滑块、静音开关，以及分类筛选 `全部 / 媒体 / 控件 / 浮层 / 表单`），下方承接非对称 Bento 比例的三栏展示网格，在首屏即刻呈现 **12 款高度实用且完全原创的玻璃态 Web 组件**：(1) **玻璃音频播放控制条**，播放「[TRACK_TITLE]」合成环境音和弦，配备实时 Canvas 频谱均衡柱与可拖拽进度时间轴；(2) **折射通知轻提示（Toast）堆叠**，支持带弹簧物理动效的新增、展开与关闭交互；(3) **磨砂四步引导步骤条**，配备带折射动效的进度填充条；(4) **镜面计费方案切换器**（基础版 / 工作室版 / 规模版切换，联动实时数字滚动计价）；(5) **半透明工作区搜索弹窗**（支持模板、配色板与键盘快捷键的实时模糊检索）；(6) **棱镜文件上传拖放区**（支持点击或拖拽模拟上传，并展示色散进度环）；(7) **开尔文色温智能灯具调光器**，用于控制「[ROOM_LABEL]」（从 2700K 暖琥珀光到 6500K 清冷日光，拖拽纵向玻璃光柱实时改变环境光晕）；(8) **磨砂日期区间选择器**（交互式月历网格，支持选定入住/离店日期跨度）；(9) **悬浮五辐径向操作轮盘**（按压展开圆形玻璃扇叶菜单）；(10) **分层玻璃在线状态与团队名片**（支持实时切换在线 / 专注 / 离开状态）；(11) **折射手风琴 FAQ 面板**（平滑弹簧高度展开与收起）；(12) **四段式半透明音频均衡器**（可拖拽的低频 / 中频 / 临场感 / 空气感纵向玻璃推子，直连 Web Audio 音频节点）。点击任意卡片上的「检视与代码」，即可打开居中的单组件独立沙盒弹窗，支持一键复制规范的 JSX/Tailwind 源码与 AI 构建提示词。

- 目标受众：打造触感通透、半透明 Web 界面的设计工程师、SaaS 开发者与 UI 设计师。
- 核心目标：提供 12 款开箱即玩、贴近生产环境的光学玻璃 Web 组件，配备实时物理/光学参数调节与整洁可复制的 React/Tailwind 代码。
- 视觉调性：建筑级光学仪器质感：澄澈宁静的玻璃通透度、细腻的弹簧触感反馈、克制的编辑级排版、零视觉杂讯。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 输出纯静态文件至 `dist/`。无后端、无服务端代码、无任何外部 API 请求。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入全部自托管 `@fontsource` 字体包；严禁任何外部字体或 CDN 请求。
  - 搭建 20+ 个模块化 TypeScript 文件，清晰划分目录结构：`src/optics/`（`OpticalFilters.tsx` 封装 SVG `feDisplacementMap` 折射滤镜与镜面边缘工具，`backdrops.ts` 提供 4 套丰富的程序化 CSS/Canvas 背景）、`src/audio/`（`glassSynth.ts` 实现 Web Audio 和弦合成播放及清脆晶面点击/滑块棘轮音效）、`src/components/widgets/`（12 个独立组件源码文件）、`src/data/`（`componentSnippets.ts` 存放整洁的 React/Tailwind TSX 源码与提示词文本），以及 `src/components/`（`StudioTopBar.tsx`、`WidgetTile.tsx`、`SandboxInspectorModal.tsx`）。
  - 在 1440x900 桌面端首屏折线之上，确保前 6 款玻璃组件在「晨曦植境」/「画廊瓷白」背景上边缘锐利、高对比清晰可读且立即可交互。
  - 任何可复制的代码片段展示界面中，一律使用规范的 npm/ESM 导入语法（如 `import ... from 'react'`），严禁在源码任何位置出现外部 CDN URL（禁止出现 jsdelivr、unpkg、cdnjs 或 fonts.googleapis 字符串）。
  - 零控制台报错、零公历年份、零注册商标品牌名、零 `<a href='./'>` 链接。确保在 1440x900 桌面端与 390x844 移动端视口下均保持严谨的响应式对齐。

## 变量
- [KIT_NAME] — UI 系统品牌名（默认：「棱镜工坊」）。虚构的组件库名称
- [HERO_TITLE] — 工作台主标题（默认：「光学玻璃 UI 工作台」）。简短展示型主标题
- [TRACK_TITLE] — 演示音频曲目名（默认：「晨光折射」）。玻璃音频播放控制条内显示的曲目名
- [ROOM_LABEL] — 智能灯具标签（默认：「工作室吊灯」）。开尔文色温调光组件内的灯具名称
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/liquid-glass-optical-ui-kit（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。若你替换了变量值，请同步改写所有标题、段落、标签与画面内容，并保持相近的篇幅、语调与结构。布局、色彩、字体与动效则严格按规范保持不变。
请将所有文案、图片路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续替换内容而无需修改组件逻辑。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/liquid-glass-optical-ui-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
