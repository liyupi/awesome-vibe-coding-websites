> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 股票组合翠绿突破曲线动效

请严格按照以下规范构建此网站。用你自己的业务内容替换 [VARIABLES] 中的变量默认值；其余视觉、布局与交互规范保持不变。

## 简介
为 [BRAND]（「[TICKER]」「[CHART_LABEL]」，目标涨幅「[GAIN_TARGET]」，目标读数「[PRICE_TARGET]」，电光主题色 [ACCENT_COLOR]）构建一款纯展台 60fps 确定性金融科技与 SaaS 增长曲线突破动效工作室，暴露 renderAt(ctx, width, height, tSeconds, config) 与 window.__VF_RENDER_AT__(t)。一条流光翠绿净值曲线在 t=0.45s 起即已在精密暗黑遥测卡片中清晰璀璨地向上拉升，果断突破水平虚线阻力位并激发同心突破冲击波、悬浮里程碑提示卡片、璀璨彗尾光头以及等宽滚动 ROI 里程表。集成实时参数编辑、黑曜暗黑 / 透明 Alpha / 碳灰网格展台切换、16:9 / 1:1 / 9:16 比例切换、无水印本地 60fps WebM 与 2x PNG 导出，以及收纳于右下角单个 data-vf-stage-chrome 浮动胶囊内的 Web / HyperFrames / Remotion 代码标签页。

- 目标受众：金融科技创始人、SaaS 增长营销团队、动态视觉设计师与财经视频创作者，用于制作透明通道 60fps 突破走势叠加层、里程碑拉升图表与融资汇报动效素材。
- 核心目标：交付一款确定性 60fps 高清 Canvas 2D 金融科技突破走势工作室，确保在 t=0.4s-0.85s 已明亮细腻、清晰拉升（零空白首帧、零黑屏循环断层），在 1440x900 桌面端与 390x844 移动端均利落适配且零角标裁切、零胶囊重叠，支持真透明通道本地 60fps WebM 与 2x PNG 导出，且零外部网络请求。
- 语气与风格：高能精密暗黑金融科技：黑曜玻璃面板、发丝级遥测坐标网格、电光翠绿动能光晕、清晰等宽数字排版与机构级干练动势。

## 技术栈
- Framework: Vite 5 + React 18 + TypeScript
- Styling: Tailwind CSS 3.4
- Libraries: lucide-react (ISC), @fontsource-variable/space-grotesk (OFL-1.1), @fontsource-variable/inter (OFL-1.1), @fontsource-variable/jetbrains-mono (OFL-1.1)
- Build: `npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- Setup:
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false, target: 'es2020' }。
  - 在 src/main.tsx 中引入 @fontsource-variable/space-grotesk、@fontsource-variable/inter 与 @fontsource-variable/jetbrains-mono，并在首次画布绘制前等待 document.fonts.ready。
  - 将全部默认变量（[BRAND]、[TICKER]、[CHART_LABEL]、[GAIN_TARGET]、[PRICE_TARGET]、[ACCENT_COLOR]）、4 套电光金融科技配色预设（电光翠绿 #10F5A0、高能青柠 #A3E635、赛博冰青 #38BDF8、曜金琥珀 #FBBF24）、底色模式（'dark'、'transparent'、'carbon'）、画幅比例（'16:9'、'1:1'、'9:16'）与确定性归一化净值曲线控制点集中维护在 src/content.ts。
  - 在 src/engine/renderBreakoutFx.ts 中构建纯确定性 HTML5 Canvas 2D 动效引擎，导出 renderAt(ctx, width, height, tSeconds, config)，严禁 Math.random() 调用且零 WebGL 依赖（确保无头 Chromium 稳定渲染及 WebM/PNG 真实透明通道），并在启动时挂载 window.__VF_RENDER_AT__ = (t: number) => void。
  - 沿 28 个确定性净值曲线控制点采用 Catmull-Rom 或三次样条插值与响应式坐标投影，确保图表卡片、顶部标题行、虚线阻力阈值、突破冲击波环、两枚悬浮磨砂里程碑提示卡、带径向微星火的流光彗尾光头与滚动等宽 ROI 里程表在 1440x900 桌面端与 390x844 移动端均严格处于安全区内，无裁切、无重叠。
  - 在 src/engine/sound.ts 中纯通过 Web Audio API 合成克制清脆的突破脉冲与上行谐波泛音，严格默认静音且仅在用户明确点击后解锁。
  - 在 src/engine/codeExport.ts 中构建与当前参数实时同步的 Web（独立 Canvas/HTML，仅使用本地/系统字体，严禁 CDN URL）、HyperFrames（确定性 6.0s 循环）与 Remotion（60fps TSX 合成）代码生成器。

## 变量
- [BRAND] — 虚构基金或 SaaS 公司名（默认：「维策资本」）。低调呈现在遥测卡片底部标注处的虚构金融科技基金或软件品牌。
- [TICKER] — 虚构代码或指标简称（默认：「VTRX」）。显示于图表顶部的 3-5 位虚构大写代码徽标。
- [CHART_LABEL] — 主净值系列标签（默认：「核心成长指数」）。紧邻代码徽标的简短组合或指标名称。
- [GAIN_TARGET] — 突破峰值 ROI 读数（默认：「+148.6%」）。滚动等宽 ROI 里程表最终定格的涨幅数值。
- [PRICE_TARGET] — 峰值估值或价格读数（默认：「$428.90」）。突破行情顶端抵达的格式化价格或里程碑读数。
- [ACCENT_COLOR] — 主电光突破光晕色值（默认：「#10F5A0」）。驱动流光净值曲线、曲线下渐变填充、突破冲击波环与彗尾光头的电光翠绿主题色。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/stock-portfolio-green-breakout-fx（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按变量默认值撰写。若替换为其他业务值，请按同等篇幅、语气与结构重写所有标题、标签与数据；布局、色彩、排版与动效保持不变。
请将全部文案、资源路径与链接集中维护在单一内容文件（如 `src/content.ts`）中并按区块组织，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/stock-portfolio-green-breakout-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
