> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端三环同心运动活力圆环

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的独立无装饰（zero-chrome）暗黑移动端三层同心运动活力圆环组件，居中陈列于纯净曜石黑画布舞台（`#090A0E`）。具备三条发光渐变 SVG 圆环（[OUTER_METRIC]、[MIDDLE_METRIC]、[INNER_METRIC]）及发光圆角端帽与超额叠加景深、弹簧扫掠入场动效、交互式单环聚焦检视、带顺滑拖动滑块与 `+15%` 快捷增幅胶囊的实时指标拆解行、可选 Web Audio 达成和弦音效，以及右下角悬浮的 Controls & Code 工具胶囊。

- 目标受众：打造触感暗黑模式移动端进度圆环的健康科技产品设计师、运动应用工程师与数据可视化开发者。
- 核心目标：以利落的移动端比例呈现单一展馆级环形运动遥测卡片，提供实时 SVG 拖动物理反馈、目标达成庆祝动效与一键代码复制。
- 语气风格：富有运动张力、流光通透、精密工程感、聚焦清晰且充满活力。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/space-grotesk (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 以及 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/space-grotesk` 与 `@fontsource-variable/jetbrains-mono`。
  - 将全部可编辑变量默认值、圆环定义（目标值、单位、配色、初始进度）与活动档位预设集中保存在 `src/content.ts`。
  - 将纯 Web Audio API 拖动轻响与圆环闭合上行和弦合成逻辑独立封装在 `src/lib/sound.ts`，且仅在用户首次手势后解锁。
  - 将独立圆环遥测组件清晰封装在 `src/components/ActivityRingsCard.tsx`，并在 `src/components/StageControls.tsx` 中提供对应的干净可复制 TSX/CSS 代码片段。

## 变量
- [BRAND] — 运动遥测品牌名（默认：「动能仪」）。展示于紧凑卡片顶部的虚构运动或生物数据平台名。
- [OUTER_METRIC] — 外环指标名称与单位（默认：「燃脂 · kcal」）。格式为「名称 · 单位」，对应最外层绯红圆环（目标 600）。
- [MIDDLE_METRIC] — 中环指标名称与单位（默认：「节奏 · min」）。格式为「名称 · 单位」，对应中层电光青柠圆环（目标 45）。
- [INNER_METRIC] — 内环指标名称与单位（默认：「步频 · hrs」）。格式为「名称 · 单位」，对应最内层电光天青圆环（目标 12）。
- [GOAL_LABEL] — 中心汇总副标题（默认：「今日输出」）。显示在圆环中央读数下方的简短双词标注。
- [CREDIT] — 在 Controls 抽屉底部保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-circular-workout-activity-rings（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-circular-workout-activity-rings?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
