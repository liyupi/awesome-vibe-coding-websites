> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

## 纯净极简 60fps 动效舞台（最高优先级视觉与架构规范）
- **全屏纯净电影舞台**：首屏加载时（桌面端 1440×900 与移动端 390×844）以纯粹极黑全屏舞台（#040507），让 4 节点 AI 智能体光子数据流管线占据 75% 以上视觉焦点铺满视口，默认直接丝滑循环播放 60fps 核心动效。
- **首屏零剪辑软件杂讯**：默认界面**不要**常驻顶部工具栏、**不要**常驻右侧属性侧边栏、**不要**占屏的底部轨道面板，**绝对不要**出现页脚或 "Template by VibeFather" 字样，让纯粹的 60fps 动效一眼抓住注意力。
- **角落极简折叠胶囊**：仅在右下角放置一枚极轻盈的半透明悬浮控制胶囊（播放/暂停、`Controls`、`Export`、`Code`，高度 ≤ 40px，默认收起）。点开后在悬浮面板中切换画幅（`16:9 / 9:16 / 1:1 / 透明通道`）、修改文案配色、导出 60fps 无水印 WebM 与 2x 透明 PNG，或一键复制 `HTML+GSAP (HyperFrames)` / `Remotion TSX` / `React Motion` 代码（零外部 CDN）。

---

# AI 智能体工作流节点流光动效

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的内容；其余设计、结构与交互细节保持不变。

## 简介
面向 [BRAND] 的独立原子级 60fps AI 动效工作台，专注于呈现 [PIPELINE_TITLE] 的高能发光数据光束流水线，光束在四个可定制 AI 智能体工作流节点（[NODE_1_LABEL]、[NODE_2_LABEL]、[NODE_3_LABEL] 与 [NODE_4_LABEL]）之间高速流转，并伴随彗尾数据包与径向脉冲光爆。用户可实时定制节点标题、遥测副标、矢量图标、强调色、流水线拓扑、明暗光子主题与光束物理参数，拖拽确定性 60fps 时间轴逐帧检视，离线导出真实 60fps WebM 视频或 2x 透明 PNG 叠层静帧，并一键复制纯净的 HTML+GSAP、Remotion TSX 或 React Motion 代码。

- 目标受众：需要制作产品发布片、技术文档循环演示、主题演讲视觉与科普短视频的 AI 创始人、开发者工具团队、开发者关系工程师及技术视频制作人。
- 核心目标：页面加载即自动流畅渲染极具吸引力的 60fps 光子级 AI 智能体节点流光动效，同时在零后端条件下提供直观的四节点实时编辑、自适应 16:9/9:16/1:1/Alpha 画幅切换、离线 WebM/PNG 导出与无外部 CDN 的多引擎代码片段。
- 气质基调：高质感光子遥测清晰度、光纤能量级精度、雕塑感建筑界面几何美学，杜绝冗余营销修饰。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC)、@tailwindcss/vite (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 vite.config.ts 中配置 base: './'、plugins: [react(), tailwindcss()] 以及 build: { sourcemap: false, outDir: 'dist' }。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600, 700)，并在执行 Canvas 2D 节点标签与徽章尺寸测量前等待 document.fonts.ready。
  - 将项目组织为 18 个清晰模块化的 TypeScript 与 React 文件：src/content.ts、src/types.ts、src/engine/topologyLayout.ts、src/engine/bezierMath.ts、src/engine/pulseBursts.ts、src/engine/nodeGlyphs.ts、src/engine/pipelineRenderer.ts、src/engine/presets.ts、src/engine/audioSynth.ts、src/engine/exporter.ts、src/engine/codeSnippets.ts、src/components/StudioHeader.tsx、src/components/CinemaStage.tsx、src/components/TransportBar.tsx、src/components/NodeDeckEditor.tsx、src/components/InspectorPanel.tsx、src/components/CodePanel.tsx 以及 src/components/StudioFooter.tsx。
  - 实现严格受归一化进度 t ∈ [0, 1] 驱动的纯确定性 Canvas 2D 合成器 renderAgentPipelineFrame(ctx, width, height, t, state)，精确解算自适应四节点拓扑几何、三次贝塞尔光学波导、发光彗尾数据包、节点端口点亮光晕、带随机种子的径向菱形脉冲光爆以及全链路完成冲击波——确保 60fps 实时播放、Alpha 透明合成（alpha=0）、2x PNG 抓拍与 60fps WebM 录制完全一致。
  - 将全部默认变量、四节点工作流预设、色彩主题色票、图形图标定义与导出文件名前缀集中在 src/content.ts 中，使替换 [BRAND]、[PIPELINE_TITLE]、[NODE_1_LABEL]、[NODE_2_LABEL]、[NODE_3_LABEL] 或 [NODE_4_LABEL] 时画布、编辑控件与生成代码保持整体同步。

## 变量
- [BRAND] — 智能体动效工作台品牌（默认：「光跃工坊」）。展示在顶栏并作为导出文件名前缀的简短虚构工作台品牌名。
- [PIPELINE_TITLE] — 工作流流水线标题徽章（默认：「智能分诊代理流水线」）。以克制遥测样式展示在四节点画布图谱上方的流水线标题。
- [NODE_1_LABEL] — 第一工作流节点标题（默认：「信号接入」）。位于步骤 01 的入口触发节点标签。
- [NODE_2_LABEL] — 第二工作流节点标题（默认：「意图规划」）。位于步骤 02 的推理或规划节点标签。
- [NODE_3_LABEL] — 第三工作流节点标题（默认：「工具执行」）。位于步骤 03 的工具调用或检索节点标签。
- [NODE_4_LABEL] — 第四工作流节点标题（默认：「动作确认」）。位于步骤 04 的校验或结果派发节点标签。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/ai-agent-workflow-node-flow-motion（默认保留；删除此行即可移除）

以下「页面与区块」中的文案按默认值撰写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与画面文案，保持布局、配色、字体与动效不变。
将所有文案、图片路径与链接集中在同一份内容文件中（例如 `src/content.ts`），按区块键名组织，便于后续替换内容而不必修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ai-agent-workflow-node-flow-motion?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
