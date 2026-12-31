> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AI 提示词栏绽放应用动效

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为 [BRAND]（「[PROMPT_TEXT]」，工作台「[APP_TITLE]」，核心 KPI「[METRIC_LABEL]: [METRIC_VALUE]」，极光主色 [AURORA_HEX]）构建一款纯展台 60fps 确定性 AI 产品发布片头动效工作室，暴露 renderAt(ctx, width, height, tSeconds, config) 与 window.__VF_RENDER_AT__(t)。一条流光磨砂玻璃提示词栏自 t=0.4s 起即居中清晰亮相并实时键入指令，随后释放利落的同心光学脉冲波，平滑绽放为悬浮于 3D 透视空间的多层暗色 SaaS 仪表板玻璃卡片，内置动态曲线、仪表盘与菲涅尔玻璃边缘高光。支持实时编辑提示词/标题/指标、4 套极光配色预设、16:9 / 1:1 / 9:16 比例切换、黑曜暗黑 / 透明 Alpha / 磨砂珠光底色切换、无水印本地 60fps WebM 与 2x PNG 导出，以及收纳于单一右下角 data-vf-stage-chrome 浮动胶囊内的 Web / HyperFrames / Remotion 代码标签页。

- 目标受众：AI 产品创始人、开发者工具团队、SaaS 增长营销团队与动态视觉设计师，用于制作旗舰产品发布预告片、更新日志短片与首屏产品片头。
- 核心目标：交付一款确定性 60fps 高清 HTML5 Canvas 2D 光学玻璃极光产品片头工作室，确保在 t=0.4s-0.85s（居中发光提示词栏配合精致蓝图地平线）与 3D 仪表板绽放阶段（t=2.3s-5.8s）均达到美术馆级视觉完成度，画面上下留白均衡居中、每张卡片严格圆角裁切，在 1440px 桌面端与 390px 移动端均响应式利落无裁切、无胶囊重叠，支持真透明通道本地 WebM/2x PNG 导出且零外部请求。
- 语气与风格：精密暗色 SaaS 光学玻璃美学：深空黑曜景深、丝滑极光青紫渐变色散、锐利 1px 菲涅尔微光描边，以及富有分量感的弹簧编排。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/plus-jakarta-sans (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false, target: 'es2020' }。
  - 在 src/main.tsx 中引入 @fontsource-variable/inter、@fontsource-variable/plus-jakarta-sans 与 @fontsource-variable/jetbrains-mono，并在首次画布绘制前等待 document.fonts.ready。
  - 将默认变量（[BRAND]、[PROMPT_TEXT]、[APP_TITLE]、[METRIC_LABEL]、[METRIC_VALUE]、[AURORA_HEX]）、4 套极光光学预设（极光青 #38BDF8/#818CF8、紫外绽放 #A78BFA/#38BDF8、翠光棱镜 #34D399/#22D3EE、曜阳琥珀 #F59E0B/#FB7185）、画幅比例（'16:9'、'1:1'、'9:16'）以及展台底色模式（'obsidian'、'transparent'、'pearl'）集中维护在 src/content.ts。
  - 在 src/engine/renderPromptBloomFx.ts 中构建确定性高清 HTML5 Canvas 2D 光学玻璃绽放引擎，导出 renderAt(ctx, width, height, tSeconds, config)，严禁调用 Math.random() 且零 WebGL 依赖，并在挂载时注册 window.__VF_RENDER_AT__ = (t: number) => void。
  - 通过显式 2.5D/3D 仿射投影卡片变换（微倾透视斜切/缩放/Z 轴悬浮配从后向前的画家排序）呈现真实空间景深，并且对每一张卡片与提示词栏的绘制严格套用圆角矩形裁剪守卫 `ctx.save(); roundedRectPath(...); ctx.clip(); ... ctx.restore()`，确保曲线、进度条、高光掠影与标签绝不溢出卡片边框。
  - 在绽放阶段排布四块极其利落且互不重叠的玻璃仪表板组件：（1）中央主分析画布卡片，展示 `[APP_TITLE]`、顶部 3 枚 KPI 微卡片（`[METRIC_LABEL]`/`[METRIC_VALUE]`、`UPTIME 99.98%`、`THROUGHPUT 4.8x`）以及带实时读数光点的发光多段三次样条面积图（横轴 `W1`..`W6`，严禁公历年份）；（2）左侧微倾遥测队列玻璃卡片，含 3 条清晰流水线条目（`Ingest Stream`、`Vector Index`、`Edge Sync`）及动态翠绿/冰青进度条；（3）右侧微倾效能环玻璃卡片，含发光 270 度环形仪表（`94%`）、精致迷你柱状直方图及 `+38.4%` 翡翠增幅胶囊；（4）前景上方停靠的命令提示词栏，与绽放后的工作台清晰分离零重叠。在 9:16 竖屏或 390px 窄屏下自动重排为视觉均衡的三层纵向堆叠结构并保持充分可读性。
  - 在 src/engine/sound.ts 中通过 Web Audio API 合成极克制的极光谐波绽放和弦与清脆按键微响，于 Generate 脉冲触发瞬间轻响，默认静音且仅在用户手势后解锁。
  - 在 src/engine/codeExport.ts 中构建与当前参数实时同步的 Web（HTML5 Canvas）、HyperFrames（确定性 7.0s 发布片头）与 Remotion（60fps TSX 合成）代码生成器。

## 变量
- [BRAND] — 虚构 AI 产品或工作室名称（默认：「帆影工坊」）。展示于提示词栏徽标胶囊与仪表板顶栏的虚构 AI 工作台品牌名。
- [PROMPT_TEXT] — 实时键入的可定制提示词文案（默认：「生成一个带延迟曲线与迭代速率的实时遥测工作台」）。在发光玻璃命令栏内实时打字呈现的 8-13 词简练产品需求描述。
- [APP_TITLE] — 绽放生成的应用工作台标题（默认：「帆影遥测工作台」）。展示于绽放后中央主玻璃卡片顶部的 2-4 词应用标题。
- [METRIC_LABEL] — 核心主 KPI 标签名（默认：「P99 响应延迟」）。展示于首张玻璃 KPI 微卡片上的简短大写指标名。
- [METRIC_VALUE] — 核心主 KPI 数值（默认：「14.2 ms」）。与主 KPI 卡片配对的清晰等宽数值指标。
- [AURORA_HEX] — 极光主高光色值（默认：「#38BDF8」）。驱动核心光学脉冲波环、样条曲线发光与玻璃边缘色散的主色调。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/ai-prompt-bar-to-app-bloom-fx（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与数据；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/motion/ai-prompt-bar-to-app-bloom-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
