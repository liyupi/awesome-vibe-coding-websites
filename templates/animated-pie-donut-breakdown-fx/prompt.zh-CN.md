> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动态环形图数据拆解动效

请严格按照下方规范构建本网站。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、交互与架构细节保持不变。

## 简介
一个纯工作室舞台式的 60fps 流光金融科技与精密深色 SaaS 分段环形/饼图拆解动效工作室，主画布占据视口 85% 以上空间。画面包含四段带弹性过冲的径向流光弧线、精密 5 度刻度表盘、居中滚动等宽数字里程表总计、带百分比标注卡片的动态径向折线引导线、纯代码合成的金融科技 Web Audio 玻璃滴答与锁定和弦音效、实时 4 分段数据与色彩编辑、环形/细环/实心饼图三种几何形态切换、透明/实色背景切换、浏览器本地无水印 60fps WebM 与 2x PNG 导出，以及实时参数同步的 Web / HyperFrames / Remotion 代码片段。

- 目标受众：金融科技市场团队、商业视频创作者、创业公司创始人、投资者关系团队以及制作演播室级数据构成与营收拆解动画的 SaaS 产品解说者。
- 核心目标：交付一个极具辨识度的全视口 60fps 流光金融科技环形/饼图拆解工作室，确保在 t=0.8s–1.5s 区间内即可清晰展现扫掠弧线、滚动里程表总计与动态折线标注，在 1440x900 桌面端与 390x844 移动端均无标签碰撞裁切，支持本地导出真实 60fps WebM 与 2x PNG，并提供实时同步的 Web / HyperFrames / Remotion 代码。
- 视觉调性：高工艺流光金融科技精度——深邃黑曜石丝绒质感、克制的电光青/靛紫/翡翠绿/琥珀金光晕、清晰等宽数字排版、干脆弹簧物理手感与零视觉冗余。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保相对静态路径解析稳定且不输出 source map。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/plus-jakarta-sans`（字重 500、600、700、800）、`@fontsource/inter`（字重 400、500、600）与 `@fontsource/jetbrains-mono`（字重 500、600、700），并在首帧画布渲染前等待 `document.fonts.ready`。
  - 将默认品牌、图表标题、中心指标说明、增长角标、货币/单位配置、四个可编辑拆解分段（核心平台 2024、企业接口 1350、财资收益 868、结算服务 578）、几何形态预设与背景主题集中存放在单一的 `src/content.ts` 文件中。
  - 在 `src/engine/renderDonutBreakdownFx.ts` 中构建确定性 HTML5 Canvas 2D 渲染器，暴露 `renderAt(ctx, width, height, tSeconds, config)` 接口，确保实时 60fps 播放、手动拖动时间轴、2x PNG 快照与 60fps WebM 录制 100% 逐帧一致，严禁调用 `Math.random()`。
  - 在 `src/engine/sound.ts` 中纯粹通过 Web Audio API 合成细腻的金融科技触觉音效（计数滚动期间的轻柔玻璃滴答声、弧线落位时的低频柔和泛音涌动，以及标注卡片弹出时的清透晶格提示音），严格在用户交互后解锁。
  - 在 `src/engine/codeExport.ts` 中实现参数实时同步的 Web (Canvas/JS)、HyperFrames 与 Remotion (TSX) 代码生成器。

## 变量
- [BRAND] — 公司或数据分析品牌名（默认值："翠微账簿"）。以宽字距大写柔和呈现于图表标题上方的虚构金融科技或 SaaS 品牌标识。
- [CHART_TITLE] — 数据拆解图表标题（默认值："营收结构拆解"）。简短有力的粗体标题，说明四个环形分段所衡量的核心指标（严禁出现公历日期或年份）。
- [METRIC_LABEL] — 中心里程表说明（默认值："年化总额"）。置于环形中心滚动数字正上方的精炼说明标签。
- [DELTA_BADGE] — 中心增长胶囊标签（默认值："+24.6% 净扩张率"）。展示在中心滚动总计正下方的简短增长指标（避免使用公历年份或日期）。
- [CURRENCY_PREFIX] — 数值前缀符号（默认值："$"）。附加在滚动总额与分段标注数值前的货币或单位符号（例如 $、€，或留空用于计数）。
- [CREDIT] — 在折叠工作室抽屉页脚保留小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/animated-pie-donut-breakdown-fx（默认保留；删除此行可移除）。

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同的篇幅、语气与结构重写所有标题、标签与说明文字；布局、配色、字体与动效保持原规范。
将全部文案、素材路径与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/animated-pie-donut-breakdown-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
