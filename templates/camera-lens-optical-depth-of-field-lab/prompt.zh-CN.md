> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 相机镜头景深光学实验室

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余部分请保持不变。

## 简介
为 [BRAND] 打造的富有机械触感的旁轴与电影光学镜头模拟器（铭文「[ENGRAVING]」，初始参数 [DEFAULT_FOCAL]mm f/[DEFAULT_APERTURE]）。将实时机械 SVG 光圈叶片、薄透镜光学光路追踪图、镜筒超焦距刻度尺，以及实时 HTML5 Canvas 多边形焦外散景预览无缝联动。

- 目标受众：摄影师、摄影指导（DP）、跟焦员、光学设计工程师与相机工艺爱好者。
- 核心目标：让光学物理规律触手可及——拨动精密铣削光圈环，亲眼观看真实的机械光圈叶片枢轴开合，观察镜筒上精确到厘米的景深区间扩张与收缩，并实时检视高光散景的几何形态。
- 视觉与语气：德系韦茨拉尔精密光学仪器美学——滚花哑光阳极氧化金属机身、清晰镌刻的乳白/琥珀/红色距离标尺、微妙的翠绿/品红镜片镀膜反光，以及严谨诚实的光学计算。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中始终设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中本地引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在纯 TypeScript 中实现精确的薄透镜光学公式：超焦距 H = f^2 / (N * c) + f、前景深极限 Dn = (H * s) / (H + (s - f))、后景深极限 Df = (H * s) / (H - (s - f))（当 s >= H 时为无穷远 Infinity）、背景弥散圆（Circle of Confusion）直径，以及涵盖 4 种传感器画幅的 35mm 等效视角（FOV）。

## 变量
- [BRAND] — 光学仪器品牌名称（默认：「光衡工坊 M-50」）。虚构精密光学仪器名称
- [ENGRAVING] — 镜筒铭文规格行（默认：「光学景深与光圈实验台」）。面板镌刻技术副标题
- [DEFAULT_FOCAL] — 初始焦距（mm）（默认：「50」）。介于 24 至 135 之间的定焦焦距
- [DEFAULT_APERTURE] — 初始光圈 F 值（默认：「1.4」）。起始光圈值，如 1.2、1.4、2.0
- [CREDIT] — 在页脚保留一行小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/camera-lens-optical-depth-of-field-lab（默认：yes；删除本行即可移除）

「页面与区块」中的文案均围绕默认值撰写。如果你的变量值不同，请按相同的篇幅、语气和结构重写每一处标题、段落、标签与画面文案。布局、配色、字体与动效须严格保持不变。
请将所有文案、图片路径与链接集中存放在同一份内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/camera-lens-optical-depth-of-field-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
