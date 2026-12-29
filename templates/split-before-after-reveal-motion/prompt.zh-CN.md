> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 前后对比玻璃滑动 60fps 动效

请严格按照下方规范构建本页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、参数与动效结构保持原样。

## 简介
一个纯舞台、零常驻工具栏的全出血摄影棚纯白（#FFFFFF）60fps 确定性动效模块，呈现一道光学玻璃对比滑轨丝滑掠过精致的前后对比视觉卡片（默认「线框规格图」→「精修光学界面」，并内置「原始 Log 灰片」→「电影级调色」场景预设），融合速度缓动曲线、发光细线透镜手柄、微妙折射边缘微光以及悬停/拖拽实时接管滑动。首屏加载时仅呈现居中实时循环的 60fps 对比舞台与右下角一枚折叠态半透明微型操作胶囊；悬浮玻璃态「控制 / 导出」弹层与右侧滑出多引擎代码抽屉均严格按需展开。

- 受众：产品设计师、设计工程师、SaaS 发布团队、调色师以及展示视觉升级、界面重构与色彩风格演变的动效创作者。
- 目标：打造首屏即显画廊级纯净质感的纯白 60fps 前后对比揭示模块，支持访客通过鼠标悬停或触控拖拽实时微调分割线，无缝切换 16:9、9:16、1:1 与 Alpha 透明画幅，可选手势触发光学滑轨微音效，并离线导出确定性 60fps WebM、2x 高清 PNG 及零 CDN 依赖的 HyperFrames、Remotion 与 React Motion 代码。
- 语气：建筑感、锐利通透、触感精密、光学级瑞士极简——纯净摄影棚纯白画廊审美，每一条细线与玻璃色散都克制到位。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`@vitejs/plugin-react`、`@tailwindcss/vite` 以及 `build: { sourcemap: false, target: 'es2020' }`，确保 `dist/` 以相对资源路径直接部署为纯静态站点。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字重（`@fontsource/plus-jakarta-sans/500.css`、`600.css`、`700.css`、`800.css`；`@fontsource/inter/400.css`、`500.css`、`600.css`；`@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`），并在 `src/index.css` 中通过 `@theme` 绑定展示体、正文字体与等宽字体变量。
  - 将项目划分为 18 个高内聚模块化源文件：`src/main.tsx`、`src/App.tsx`、`src/content.ts`、`src/types/reveal.ts`、`src/engine/easing.ts`、`src/engine/canvasRenderer.ts`、`src/engine/scenes/uiWireframeScene.ts`、`src/engine/scenes/uiPolishedScene.ts`、`src/engine/scenes/cinemaGradeScene.ts`、`src/engine/layers/opticalWiperLayer.ts`、`src/engine/layers/stageBadgesLayer.ts`、`src/audio/opticalSfx.ts`、`src/export/exporter.ts`、`src/export/codeGenerators.ts`、`src/components/SplitRevealStage.tsx`、`src/components/FloatingActionPill.tsx`、`src/components/ControlsPopover.tsx` 与 `src/components/CodeDrawer.tsx`。
  - 构建纯确定性 60fps 运动学曲线（默认 360 帧 = 6.0s 在 14% 与 86% 间无缝往返滑扫，采用柔和五次余弦弹簧加减速并解析输出瞬时速率幅值），确保实时自动播放、2x PNG 截图、Alpha 透明合成与 60fps WebM 录制逐帧完全一致。
  - 在 `src/content.ts` 中集中维护全部默认变量（[BRAND]、[SCENE_TITLE]、[BEFORE_LABEL]、[AFTER_LABEL]、[METRIC_CALLOUT]）、双场景预设（UI 重构与电影调色）、4 套光学浅色影棚配色主题、画幅尺寸预设（16:9 1920x1080、9:16 1080x1920、1:1 1080x1080、Alpha 1920x1080）及导出文件名辅助函数。

## 变量
- [BRAND] — 视觉卡片内的虚构品牌或产品名（默认：「光格视界」）。展示于前后对比视觉卡片顶部并用作导出文件名前缀的简短虚构产品名。
- [SCENE_TITLE] — 视觉卡片构图标题（默认：「光学质感重构」）。在线框层与精修光学层共用的精炼 4–8 字卡片主标题。
- [BEFORE_LABEL] — 左侧改造前对比徽章文案（默认：「线框规格图」）。标识左侧原始/线框状态的简洁角落胶囊标签。
- [AFTER_LABEL] — 右侧改造后对比徽章文案（默认：「精修光学界面」）。标识右侧精修/调色状态的简洁角落胶囊标签。
- [METRIC_CALLOUT] — 精修层核心高光指标文案（默认：「99.4% 光学保真度」）。高亮呈现在精修视觉卡片内的具体性能或工艺指标。
- [CREDIT] — 页脚保留小号 "Template by VibeFather" 署名链接指向 https://vibefather.ai/t/split-before-after-reveal-motion（默认：保留；删除此行可移除；注意本纯舞台动效模块按下方禁忌要求无页脚且界面不渲染任何署名文字）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写所有标题、标签与指标，保持相近字数、语气与结构不变；布局、配色、排版与动效规范严格按本文执行。
请将全部文案、场景预设与配置集中在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/split-before-after-reveal-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
