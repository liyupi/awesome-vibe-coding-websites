> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# Chladni 声学板克拉德尼图形实验室

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一款令人着迷的 60fps HTML5 Canvas 与 Web Audio 克拉德尼（Chladni）振动声学板声波显形物理实验仪器（[BRAND]，默认「[DEFAULT_MODE]」、「[ENGINE_BADGE]」、「[EXPORT_HINT]」）。物理驱动数千粒金色细沙在可选的 `(n, m)` 模态下精确落位到二维驻波数学节线上，同时合成对应的纯净金属板共鸣音色，并支持导出高清 PNG 曼陀罗快照。

- 目标受众：物理爱好者、声音艺术家、生成式设计师、STEM 教育者以及热衷探索触感交互式浏览器实验的访客。
- 核心目标：首屏瞬间带来惊叹感——打开页面后 2 秒内，4,500 粒微光石英细沙在哑光黑钢板上跃动，迅速凝结成繁复精密的克拉德尼几何曼陀罗。
- 整体调性：19 世纪声学陈列馆邂逅现代暗室精密实验室——沉静哑光钢板、温润金沙微光、精准驻波数学，且零视觉干扰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 始终在 `vite.config.ts` 中设置 `base: './'` 和 `build.sourcemap: false`，确保 `dist/index.html` 通过相对路径 `./assets/...` 加载脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（500、600）、`@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 实现丝滑 60fps 类型化数组（`Float32Array`）粒子物理循环（`src/lib/chladniPhysics.ts`），计算 `val = a * cos(n*PI*x)*cos(m*PI*y) + b * cos(m*PI*x)*cos(n*PI*y)`（归一化 `x, y in [-1, 1]`），以正比于 `|val| * amplitude` 的随机振动扰动叠加指向 `val = 0` 的细腻负梯度漂移，使每当 `(n, m)` 改变时都在 1.5–3 秒内自然结晶出锐利纤细的金沙纹丝——同时提供可选的淡青色节线等高热力图叠加开关。
  - 通过原生 Web Audio API 合成可选的顺滑金属板拉弓共鸣音色（`GainNode` 柔和包络 + 基频正弦波 + 随 `(n² + m²)` 缩放并平滑映射至 `160–1,400 Hz` 的轻柔二次谐波），默认静音直至用户点击开启音频，并支持直接从 Canvas 一键下载真实高分辨率 PNG。

## 变量
- [BRAND] — 克拉德尼声波实验室名称（默认：「节线音板」）。虚构声学物理工作室名称
- [BRAND_SLUG] — 小写域名标识（默认：「nodalplate」）。用于导出的 PNG 曼陀罗文件名
- [DEFAULT_MODE] — 初始共振模态标签（默认：「模态 (3, 5) · 对称 · 640 Hz」）。初始加载的驻波图形
- [ENGINE_BADGE] — 仿真能力徽章（默认：「二维驻波本征函数 · 4,500 沙粒 @ 60fps」）。页眉遥测徽章
- [EXPORT_HINT] — 快照下载按钮提示（默认：「导出 2x 高清 PNG 节线曼陀罗」）。导出操作按钮文案
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/chladni-acoustic-plate-cymatics-lab（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步改写每一处标题、段落、标签与配图说明——保持相近长度、语气与结构。布局、配色、字体与动效保持原样。
请将所有文案、图片路径和链接集中存放在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便日后直接替换内容而无需改动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/chladni-acoustic-plate-cymatics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
