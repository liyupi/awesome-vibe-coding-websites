> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 轻提示与模态浮层组件套件

请严格按照以下规范构建该网站。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与技术细节保持不变。

## 简介
为「[KIT_NAME]」构建一座利落、即点即用的 **10 组件弹簧浮层与通知工作室**，围绕「[PROJECT_NAME]」提供实时交互演示触发器（示例轻提示为「[TOAST_TITLE]」）。顶部工作室工具栏配备浅色/暗黑模式切换、动效物理预设（`干脆 Snappy / 顺滑 Smooth / 弹跳 Bouncy`）、Toast 弹出方位选择器（`右上 / 右下 / 底部居中`）以及「触发演示序列」（`Fire Demo Sequence`）按钮。以 2 列 / 3 列 Bento 展示网格呈现 **10 张交互式预览卡片**，每款浮层既可在卡片展台内直接实时预览，也可按需全视口呼出体验：(1) **堆叠可扩展轻提示栈**（悬停扇形展开叠放通知，点击触发信息/成功/警告/Promise 轻提示，支持滑动或点击关闭）；(2) **可拖拽底部抽屉**（支持指针拖拽手柄与半屏/全屏/关闭三档吸附档位）；(3) **共享原点变形弹窗**（从源卡片丝滑扩张为模态框）；(4) **4 步交互式聚光灯导览**（深色 SVG 镂空高亮依次引导页面控件）；(5) **上下文锚定气泡卡片**（自动翻转指示箭头 + 快捷设置项）；(6) **长按确认危险操作弹窗**（持续按住 1.2s 期间环形进度条动态填满）；(7) **异步 Promise 全生命周期轻提示**（加载旋转态 → 平滑变形宽度过渡为成功对勾）；(8) **侧滑详情检视抽屉**，内置嵌套标签页；(9) **悬浮批量撤销通知胶囊**，附带倒计时进度环；(10) **右键 / 按钮上下文菜单**，支持嵌套子菜单飞出展开。每张卡片均提供干净的「复制 TSX」（`Copy TSX`）与「复制 AI 提示词」（`Copy AI Prompt`）弹窗。

- 目标受众：致力于打磨通知、弹窗与抽屉交互体验的前端工程师与设计系统作者。
- 核心目标：让开发者现场调试富有触感的浮层物理动效，并免去样板代码直接复制无障碍的 React/Tailwind 实现方案。
- 视觉基调：利落的设计系统工艺：沉静遮罩幕布、弹簧阻尼层级浮升与顺畅的 Esc 键关闭体验。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 调用。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中导入并本地自托管全部 `@fontsource` 字体包；零外部字体或 CDN 请求。
  - 规划 18+ 个模块化文件，合理划分至 `src/components/overlays/`（10 个独立交互式浮层与轻提示组件，均支持 ESC 键与遮罩点击关闭）、`src/data/`（`overlaySnippets.ts` TSX 代码与提示词导出数据）以及 `src/components/`（`OverlayToolbar.tsx`、`LiveToastHost.tsx`、`CodeModal.tsx`）。
  - 在每张展示卡片内部预渲染清晰精致的浮层微缩实景，确保未点击任何按钮前的初始画面同样鲜活且富有表现力。
  - 在所有可复制的代码片段展示界面中，始终呈现干净的 npm/ESM 导入语法（例如 `import ... from 'react'`），严禁在源码任何位置出现外部 CDN URL（禁止出现 jsdelivr、unpkg、cdnjs 或 fonts.googleapis 字符串）。
  - 零控制台报错、零公历年份、零真实商业商标名，且不得出现 `<a href='./'>` 链接。确保在 1440x900 桌面端与 390x844 移动端视口下均具备利落的响应式对齐。

## 变量
- [KIT_NAME] — 浮层组件库名称（默认值："叠界组件"）。虚构组件库名称
- [TOAST_TITLE] — 示例轻提示文案（默认值："设计令牌已无损同步"）。实时 Toast 通知栈内显示的标题文案
- [PROJECT_NAME] — 演示项目名称（默认值："星轨控制台"）。展示于模态框与抽屉顶栏的项目名
- [CREDIT] — 在页脚保留一枚小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/toast-modal-overlays-kit（默认：保留；删除本行即可移除）

「页面与区块」中的文案均基于上述默认值撰写。若替换为其他值，请同步改写每一处标题、段落、标签与视觉文案——保持相近长度、语气与结构。布局、配色、字体排版与动效规格保持不变。
请将全部文案、图片路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键值索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/toast-modal-overlays-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
