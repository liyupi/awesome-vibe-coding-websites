> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 动态 KPI 滚动计数器与竞速条形图特效

严格按照以下规范构建此网站。将 [VARIABLES] 替换为你自己的值；保留其余所有内容。

## 简介
面向 [BRAND] 的纯净无冗余舞台 60fps 确定性数据叙事动效，用于展示「[METRIC_TITLE]」（单位格式「[KPI_FORMAT]」、领跑突围系列「[LEADER_SERIES]」、主强调色 [ACCENT_COLOR]），由导出的 renderAt(ctx, width, height, tSeconds, config) Canvas 2D 引擎与 window.__VF_RENDER_AT__(t) 驱动。将超大号滚动里程表式主 KPI 计数器与五条水平竞速条形图结合，具备阻尼弹簧排名反超换位、发光领跑拖尾、动态刻度网格线、里程碑提示横幅与无公历年份的阶段进度标尺。严格保证在任意时间戳 t 下，主里程表总数始终等于五条竞速柱数值的精确之和。内置 16:9 与 9:16 比例切换、无水印本地 60fps WebM 与 2x PNG 导出、可编辑系列标签与配色预设，以及实时同步的 Web / HyperFrames / Remotion 代码片段，全部收纳于右下角单个带 data-vf-stage-chrome 属性的悬浮控制胶囊与折叠式工作台抽屉中。

- 目标受众：需要制作高冲击力发布短片、融资复盘与数据叙事视频的 SaaS 创始人、产品营销团队、财经科普创作者、动效设计师与创意工程师。
- 核心目标：交付广播级 60fps 确定性 Canvas 2D 竞速条形图与里程表 KPI 工作台，初始加载直接停靠在明亮的峰值主画面帧（t = 5.60s），排版锐利无重叠；8 秒循环的每一帧都保持饱满构图（零空白帧）；在任意时间戳 t 下保持严格算术一致；在 1440x900 桌面端与 390x844 移动端均清晰适配 16:9 与 9:16 比例；全程零外部网络请求。
- 视觉调性：广播级暗黑编辑感未来主义——曜石遥测景深、高对比度等宽数字、发光电青领跑拖尾、极细刻度网格线与利落的弹簧阻尼排名编排。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource-variable/space-grotesk (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false, target: 'es2020' }。
  - 在 src/main.tsx 中引入 @fontsource-variable/space-grotesk、@fontsource-variable/jetbrains-mono 与 @fontsource-variable/inter，并在首次画布绘制前等待 document.fonts.ready，确保等宽数字与标题测量精确。
  - 在 src/content.ts 中集中管理全部默认变量（[BRAND]、[METRIC_TITLE]、[KPI_FORMAT]、[LEADER_SERIES]、[ACCENT_COLOR]）、5 条可编辑虚构数据系列（以 [LEADER_SERIES] 为首，另含「维克托云」、「北欧网格」、「层序运维」与「流明边缘」）、4 套未来编辑感强调色预设（电光青 #22D3EE、琥珀辉光 #F59E0B、翡翠疾速 #34D399、紫罗兰遥测 #A78BFA）、舞台背景模式（'obsidian'、'pitch'、'transparent'）以及画幅比例（'16:9'、'9:16'）。
  - 在 src/engine/renderBarRaceFx.ts 中构建纯确定性 60fps HTML5 Canvas 2D 动效渲染器，导出 renderAt(ctx, width, height, tSeconds, config) 与 DURATION_SECONDS = 8.0，严禁调用 Math.random() 且不依赖 WebGL，并在启动时挂载 window.__VF_RENDER_AT__ = (t: number) => void。
  - 通过分段平滑三次/Hermite 轨迹解析计算任意时刻 t 下各系列的数值，使每次排名反超都通过连续排名插值（结合柔和弹簧过冲的纵向槽位 smoothstep 过渡）丝滑换位，并严格按 total(t) = sum(values)（保留两位小数）计算主里程表总值，确保任意帧中各柱显示数值与主 KPI 计数器 100% 数学一致。
  - 为主 KPI 总值实现纵向裁剪遮罩的滚动里程表数字列，使数字在进位跨越时平滑滚动，而在稳定帧上保持锐利清晰、完全不透明（无模糊重影或被裁切的货币符号）。
  - 在 renderAt() 内分别设计 16:9 宽屏（顶部编辑感指标带 + 右侧里程碑横幅，下方全宽竞速赛道）与 9:16 竖屏短片（居中堆叠主里程表、紧凑里程碑徽章以及高辨识度标签置顶条形赛道）的专属响应式几何布局，确保 1440x900 桌面端与 390x844 移动端均留白充裕、零文本碰撞。
  - 在 src/engine/codeExport.ts 中构建实时参数同步代码生成器，输出 Web（使用本地/系统回退字体的独立 HTML5 Canvas 脚本，零 CDN 链接）、HyperFrames（确定性 8.0s 循环）与 Remotion（基于 useCurrentFrame 的 60fps TSX 合成组件）代码。

## 变量
- [BRAND] — 虚构工作室或平台名称（默认：「动量账本」）。画布顶部眉标中显示的虚构公司或广播遥测品牌（绝不使用真实品牌）。
- [METRIC_TITLE] — 主 KPI 指标标题（默认：「年化运行营收」）。滚动里程表计数器上方简洁的指标标题（严禁包含公历年份）。
- [KPI_FORMAT] — 主 KPI 单位格式（默认：「$M」）。简短显示格式标记，如 '$M'（渲染为 $18.42M）、'$K'、'M' 或 'GW'，统一应用于主里程表与每一条竞速柱。
- [LEADER_SERIES] — 领跑突围系列名称（默认：「螺旋核心」）。一路反超对手夺得第 1 名并点亮发光领跑拖尾的虚构旗舰产品或业务线。
- [ACCENT_COLOR] — 领跑拖尾与主强调十六进制色值（默认：「#22D3EE」）。驱动第 1 名条形渐变、领跑粒子拖尾、里程碑脉冲与当前阶段指示器的主发光强调色。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/morphing-kpi-counter-bar-race-fx 的小型「Template by VibeFather」署名链接（默认：是；删除此行可移除）

以下「页面与区块」中的文案按默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与画面文案，同时保持布局、配色、字体与动效不变。
将全部文案、素材路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/motion/morphing-kpi-counter-bar-race-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
