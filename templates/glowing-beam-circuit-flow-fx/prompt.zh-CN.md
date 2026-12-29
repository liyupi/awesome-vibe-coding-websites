> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 发光电路光束流转特效

请严格按照以下规范构建本页面。将 [VARIABLES] 替换为你自己的值；其余设计、布局与动效细节保持不变。

## 简介
一个纯净工作室舞台级的深曜石黑 SaaS 架构动效模块：多道发光能量脉冲沿精密三次贝塞尔电路轨迹，从左侧四个实时输入触发节点顺滑汇聚至中央 AI 编排核心，再辐射分发至右侧四个实时目标节点；支持鼠标悬停高亮与点击突发脉冲触发、确定性 60fps window.__vfRenderAt(t) 逐帧播放、本地离线 60fps WebM 与 2x PNG 导出，以及可直接复制的 Web、HyperFrames 与 Remotion 源码。

- 目标受众：AI 与 SaaS 创始人、设计工程师、开发者关系团队及动效创作者，适用于在产品官网、演示文稿或发布视频中呈现高辨识度发光电路架构流转视觉。
- 目标：交付一款极具转化力、锐利现代的 SaaS 架构光束动效——在 t=0 首帧即有多道光束穿梭于轨迹之中，支持触感十足的节点点击脉冲联动，无缝自适应桌面与移动端，且一键导出网页代码或视频。
- 气质：精密工程感、通透发光、锐利利落的暗黑 SaaS 基础设施美学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保任意子路径静态部署正常且不生成 source maps。
  - 在 src/main.tsx 中引入自托管字体 @fontsource/space-grotesk (600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)，并在首次绘制前等待 document.fonts.ready。
  - 将默认品牌标识、中央枢纽名称、4 个输入节点名、4 个输出节点名、配色主题与光束动力学参数统一存放于 src/content.ts，任意自定义改动都会同步更新实时电路画面以及 Web/HyperFrames/Remotion 代码片段。
  - 将完整电路架构（架构范围内的精微点阵底纹、贝塞尔轨迹、多通道叠加发光彗星光束、旋转中央核心光环、到达冲击波涟漪、磨砂玻璃节点卡片、极简几何矢量图标与清晰排版）统一绘制在全视口 HiDPI HTML5 Canvas 2D（devicePixelRatio 上限为 2）上，确保实时渲染、window.__vfRenderAt(t)、2x PNG 导出与 60fps MediaRecorder WebM 录制逐像素完全一致。
  - 采用带弧长查找表（LUT）的精确参数化三次贝塞尔曲线求值，使每道发光脉冲沿曲线保持丝滑恒定的视觉线速度，并绘制平滑渐隐的渐变彗星尾迹。
  - 挂载 window.__vfRenderAt = (t: number) => void，将 4.8s 无缝确定性循环精准步进至任意时刻 t（单位：秒）并同步重绘画布。
  - 直接基于画布提供本地离线导出：通过 canvas.toBlob('image/png') 下载清晰 2x PNG 静图，通过 canvas.captureStream(60) + MediaRecorder 确定性录制完整 4.8s 循环导出无水印 60fps WebM 视频。

## 变量
- [BRAND] — 精微蚀刻于中央核心徽章上的虚构平台名称（默认值：「轴枢网格」）。简短凝练的虚构平台标识（严禁真实品牌名）。
- [HUB_LABEL] — 发光中央编排核心内部的主标签名称（默认值：「神经调度核」）。简洁专业的中央路由或 AI 枢纽名称。
- [INPUT_NODES] — 左侧 4 个输入触发节点名称，以逗号分隔（默认值：「事件流入口, 向量索引库, 消息队列, 边缘网关」）。每个节点名称保持简短精练，以维持精致胶囊比例。
- [OUTPUT_NODES] — 右侧 4 个目标输出节点名称，以逗号分隔（默认值：「实时接口, 分析网格, 智能体集群, 审计账本」）。保持简短凝练以达成左右视觉均衡。
- [PRIMARY_BEAM] — 主发光光束能量色（默认值：「#38BDF8」）。通透鲜明的电光青、翡翠绿、靛蓝或琥珀光束色。
- [CREDIT] — 在页脚或抽屉底部保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/glowing-beam-circuit-flow-fx（默认值：yes；删除本行即可移除）

以下「页面与区块」中的示例文案均基于默认值撰写。若你的变量值不同，请按相同字数、语气和结构重写每一处标题、段落、标签与画面文案，同时保持布局、配色、字体与动效不变。
将所有文案、资源路径与链接集中存放于单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件代码即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/glowing-beam-circuit-flow-fx?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
