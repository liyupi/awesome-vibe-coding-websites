> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 水墨液态笔刷转场擦除 60fps 动效工坊

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的纯舞台 60fps 确定性（`renderAt(t)`）东方书法水墨晕染与液态笔刷全画幅视频转场工坊。多股程序化狼毫笔触、干笔飞白肌理、湿润毛细墨韵与飞溅微墨滴在温润宣纸（#F5EFE4）上凌厉横扫，并于 `t = 0.5s–0.9s` 区间即已呈现极具张力的笔锋轨迹并同步揭开场景 B 的醒目编辑风标题（[SCENE_TITLE]），同时配备清脆 Web Audio 挥毫破风拟音、四种可切换矿物墨色（墨黑 Obsidian / 朱砂 Vermilion / 靛青 Indigo / 泥金 Gold）、四向笔触走势、完整场景转场与透明 Alpha 遮罩双模式切换、支持真实透明通道的 60fps WebM 与 2x PNG 导出、Web / HyperFrames / Remotion 代码标签页及 390px 移动端优雅适配。

- 目标受众：创作有机水墨擦除转场与透明视频叠加遮罩的动效设计师、片头创作者、独立影像导演、新中式品牌视觉工作室与创意工程师。
- 核心目标：渲染占据 85% 以上视口面积、拥有真实多笔锋物理与 `t = 0.5s–0.9s` 即刻高张力画面的确定性 60fps 书法笔刷转场画布，支持透明通道 60fps WebM 与 2x PNG 本地导出、390px 移动端清爽适配且零外部资源请求。
- 语气风格：新中式编辑气韵、松烟墨沉厚质感、温润宣纸触感、高对比度衬线大字与书法动势韵律。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL)、@fontsource/plus-jakarta-sans (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保相对静态路径解析稳定且不输出 source maps。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/cormorant-garamond`（字重 500、600、700）、`@fontsource/plus-jakarta-sans`（字重 500、600、700）与 `@fontsource/jetbrains-mono`（字重 400、500），并在首帧绘制前等待 `document.fonts.ready`。
  - 在 `src/content.ts` 中集中维护默认工作室标识（[BRAND]）、场景 A 开篇章名（[SCENE_A_TITLE]）、场景 B 主标题（[SCENE_TITLE]）、副标题（[SCENE_SUBLINE]）、传统方形朱印文字（[SEAL_MARK]）、默认墨色键（[INK_PIGMENT]）、四种矿物墨色调色板（Obsidian、Vermilion、Indigo、Gold）、四个笔刷扫掠方向与画幅比例。
  - 在 `src/engine/inkMath.ts` 中构建缓存式离屏宣纸纤维纹理生成器与确定性种子伪随机数引擎，确保笔锋轨迹、毛细渗墨边缘、干笔飞白肌理与飞溅墨滴在任意时刻 `t` 均 100% 可复现。
  - 在 `src/engine/renderInkWipeFx.ts` 中构建确定性 60fps HTML5 Canvas 2D 水墨转场引擎，暴露 `renderAt(ctx, width, height, tSeconds, config)`，借助缓存离屏遮罩与场景合成画布（`source-in` / `destination-out`）使完整场景转场与透明 Alpha 遮罩双模式均流畅 60fps 渲染并导出真实透明 WebM/PNG。
  - 在 `src/engine/sound.ts` 中通过 Web Audio API 合成清脆毛笔挥毫扫纸拟音（带通扫频粉红噪声 + 宣纸摩擦气流感 + 细腻落墨轻点），默认静音且严格在用户首次交互后解锁。
  - 在 `src/engine/codeExport.ts` 中实现参数实时同步的 Web（Canvas/JS）、HyperFrames 与 Remotion（TSX）代码片段生成器。

## 变量
- [BRAND] — 编辑工作室或影业眉标（默认：「山水映画」）。克制呈现在场景 A 宣纸画面的虚构专刊或影像工作室标识。
- [SCENE_A_TITLE] — 场景 A 开篇章名（默认：「卷一 · 静水微澜」）。墨笔横扫前铺陈于暖宣纸上的精致开篇题名。
- [SCENE_TITLE] — 场景 B 醒目揭幕主标题（默认：「墨岭幽岚」）。在挥洒水墨遮罩中震撼显露的高对比度编辑大字主标题。
- [SCENE_SUBLINE] — 场景 B 专刊副标题（默认：「秋日映像志 · 第四辑」）。位于 [SCENE_TITLE] 下方舒展字距的无日期无年份副标。
- [SEAL_MARK] — 传统朱文印章字符（默认：「墨韵」）。镌刻于传统方形朱砂印章内的 1–2 字诗意印文。
- [INK_PIGMENT] — 默认墨色预设键（默认：「obsidian」）。四种精选矿物墨色键之一：`obsidian`、`vermilion`、`indigo` 或 `gold`。
- [CREDIT] — 在页脚（展开的 Studio 抽屉底部）保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/liquid-ink-brush-transition-wipe-fx（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/liquid-ink-brush-transition-wipe-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
