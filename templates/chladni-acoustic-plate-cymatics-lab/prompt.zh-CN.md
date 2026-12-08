> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# Chladni 声学板音流学实验室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余一切保持不变。

## 简介
一件令人着迷的 60fps HTML5 Canvas 与 Web Audio 克拉尼振动板声流物理乐器（[BRAND]，默认 '[DEFAULT_MODE]'、'[ENGINE_BADGE]'、'[EXPORT_HINT]'）。它将数千颗金色沙粒按精确的数学二维驻波节线散布到可选 `(n, m)` 模态上，同时合成与之匹配的纯净共振声学板音，并导出清晰的 PNG 曼陀罗快照。

- 受众：物理爱好者、声音艺术家、生成式设计师、STEM 教育工作者，以及探索触觉式交互浏览器实验的访客。
- 目标：在首次加载时即刻带来惊叹——打开后 2 秒内，4,500 颗发光的石英砂粒在哑光黑色板上舞动，并结晶成繁复的克拉尼几何曼陀罗。
- 基调：19 世纪声学展厅遇上现代实验室的暗色精密感——安静的哑光钢、温暖的金色沙光、锐利的波数学，以及零杂乱。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/fraunces（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务端代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/fraunces（500、600）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 实现一个丝滑的 60fps 类型化数组（`Float32Array`）粒子物理循环（`src/lib/chladniPhysics.ts`），计算 `val = a * cos(n*PI*x)*cos(m*PI*y) + b * cos(m*PI*x)*cos(n*PI*y)`（归一化 `x, y in [-1, 1]`），沿与 `|val| * amplitude` 成正比的随机搅动推动粒子，再加上朝向 `val = 0` 的细微负梯度漂移，使得每当 `(n, m)` 变化时，在 1.5–3 秒内自然形成清晰锐利的极细金色沙粒丝状结构——外加一个可选的微弱青色节点等值线热力图（Nodal Contour Heatmap）叠加开关。
  - 通过原生 Web Audio API 合成一个可选的平滑共振金属板摩擦音（`GainNode` 平缓渐变 + 基频正弦波 + 按 `(n² + m²)` 缩放的细微二次谐波，干净地映射到 `160–1,400 Hz`），默认关闭，直到用户点击 Audio On，并支持直接从 Canvas 一键下载真正的 Hi-Res PNG。

## 变量
- [BRAND] — Chladni 声波图案实验室名称（默认：“NodalPlate”）。虚构的声学物理工作室
- [BRAND_SLUG] — 小写域名标识（默认：“nodalplate”）。用于导出的 PNG 曼陀罗文件名
- [DEFAULT_MODE] — 初始共振模式标签（默认：“Mode (3, 5) · Symmetric · 640 Hz”）。加载的驻波图形
- [ENGINE_BADGE] — 模拟能力胶囊标签（默认：“2D Wave Eigenfunction · 4,500 Grains @ 60fps”）。页眉遥测徽章
- [EXPORT_HINT] — 快照下载 CTA 提示（默认：“Export 2x PNG Nodal Mandala”）。操作按钮标签
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/chladni-acoustic-plate-cymatics-lab（默认：是；删除此行即可移除）

页面与区块下的文案是为默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/chladni-acoustic-plate-cymatics-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
