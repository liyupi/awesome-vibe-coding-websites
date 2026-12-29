> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端长按浮起预览上下文菜单

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的独立零装饰（zero-chrome）移动端长按 / 轻点预览（Peek）上下文菜单 UI 组件，置于「[LIBRARY_TITLE]」暗色媒体工作区中（默认聚焦「[FEATURED_ASSET]」· [ASSET_SPEC]），纯净居中陈列于深邃曜黑工作室画布（#090B10）。加载即处于标志性激活预览态：通过弹簧抬升将聚焦媒体卡片浮出模糊磨砂背景之上，释放细腻触感脉冲波纹与 Web Audio 轻震反馈，并在下方弹出半透明烟熏玻璃分组操作菜单（置顶 Pin / 分享 Share / 复制 Duplicate / 归档 Archive / 删除 Delete），同时在 `fixed bottom-4 right-4` 严格固定唯一紧凑的暗色玻璃 Controls & Code 悬浮工具胶囊（标注 `data-vf-stage-chrome`）。

- 目标受众：打造原生感长按预览浮层与半透明分组上下文菜单的移动端交互设计师、暗色模式前端工程师与设计系统团队。
- 核心目标：以真实可复用的移动端比例，居中呈现单一博物馆级精密曜黑玻璃长按预览上下文菜单，加载即处于抬升预览态，零外围页面杂质并支持一键复制干净的 TSX/CSS 代码片段。
- 语气风格：深邃曜黑玻璃质感、精密暗色 SaaS 工艺、利落镜面边缘高光、物理弹簧抬升与克制细腻的触感反馈。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/plus-jakarta-sans`、`@fontsource-variable/inter` 与 `@fontsource-variable/jetbrains-mono`，并在 `tailwind.config.ts` 中完成字体映射。
  - 在 `src/content.ts` 中集中维护全部可配置默认值（[BRAND]、[LIBRARY_TITLE]、[FEATURED_ASSET]、[ASSET_SPEC]、[COLLECTION_META]）、4 组程序化暗色工作室媒体磁贴（含定制画作 ID、技术规格、时长与标签）、触发模式预设（长按 + 轻点、仅长按）、长按阈值预设（`220ms`、`350ms`、`550ms`）、背景模糊强度预设以及干净可复制的 TSX 与 CSS 代码片段。
  - 在 `src/lib/hapticPulse.ts` 中实现零依赖 Web Audio API 细腻触感脉冲合成器（卡片浮起时触发轻柔 115Hz 低频触感弹音，选中操作时发出清脆微咔嗒声，并配可选 `navigator.vibrate` 兼容降级；严格在首次用户交互后延迟初始化并受静音状态控制）。
  - 在 `src/components/MediaTileArt.tsx` 中绘制 4 幅定制流光暗色工作室 SVG 媒体封面，在 `src/components/PeekContextWorkspace.tsx` 中构建支持长按与轻点预览的媒体网格、弹簧抬升浮层及烟熏玻璃分组操作单，并在 `src/components/StageControls.tsx` 中封装右下角暗色玻璃悬浮 Controls & Code 工具栏（严格标注 `data-vf-stage-chrome`）。

## 变量
- [BRAND] — 虚构移动端媒体素材库品牌（默认：「映匣工坊」）。低调呈现在紧凑暗色媒体库顶栏的虚构精密媒体工作室品牌。
- [LIBRARY_TITLE] — 媒体库合集标题（默认：「调色母片卷轴」）。暗色移动媒体工作区容器内的主标题。
- [FEATURED_ASSET] — 默认长按浮起预览媒体文件名（默认：「夜幕地平线.mov」）。首次加载时默认抬升于预览态的首张媒体磁贴文件名。
- [ASSET_SPEC] — 聚焦媒体技术参数规格（默认：「4K RAW · 01:42 · 186 MB」）。简短等宽格式、时长与文件体积读数（严禁出现公历日期）。
- [COLLECTION_META] — 媒体库摘要说明（默认：「4 段工作室素材 · 本地缓存」）。显示在媒体库主标题下方的简短次级状态文案。
- [CREDIT] — 在页脚（Controls 抽屉底部）保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-context-long-press-peek-menu（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-context-long-press-peek-menu?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
