> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# OKLCH 感知色彩渐变工作室

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个色彩中性、日光感的瑞士感知 OKLCH 色阶与设计令牌工作室（[BRAND]，默认色阶 '[TOKEN_NAME]'、'[DEFAULT_HUE]'、'[ENGINE_BADGE]'）。绘制真实的 2D 明度×彩度 sRGB/P3 色域 Canvas，构建感知均衡的 11 级 `50–950` 色阶，并带有色相漂移与彩度钟形曲线，为每一级实时计算 WCAG 对比度徽章，一键导出 Tailwind v4 `@theme` / CSS / JSON 令牌。

- 受众：设计系统工程师、产品设计师、正在迁移到 Tailwind v4 OKLCH 令牌的前端开发者，以及无障碍审计人员。
- 目标：让构建可访问、感知均匀的 50–950 品牌色阶变得毫不费力，同时直观展示鲜艳彩度在何处超出 sRGB 进入 Display-P3。
- 基调：中性的瑞士光学实验室——纯中性白/石板灰（slate）打样框架，让用户的色阶获得 100% 的视觉清晰度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 实现真实的 Bjorn Ottosson OKLab / OKLCH 到线性 sRGB 与 Display-P3 矩阵变换（`src/lib/oklchMath.ts`），针对每个 `(L, H)` 二分搜索最大在色域内的色度，使钳制操作保留精确的感知明度和色相，并实现真正的 WCAG 2.1 相对亮度对比度。
  - 以清晰分辨率渲染交互式二维明度（X）× 色度（Y）Canvas 色域包络，所有 11 个绘制的色阶点（`50..950`）可直接在色域曲线上拖动/点击，并将保存的色阶持久化到 localStorage。

## 变量
- [BRAND] — OKLCH 色彩工作室名称（默认："ChromaLoom"）。虚构的瑞士色彩工程工具
- [BRAND_SLUG] — 小写域名标识（默认："chromaloom"）。用于导出的 CSS 注释头部
- [TOKEN_NAME] — 默认 CSS token 前缀（默认："emerald"）。可编辑的 token slug，例如 --color-emerald-500
- [DEFAULT_HUE] — 初始起始预设标签（默认："162° · Alpine Emerald Ramp"）。加载的色彩渐变预设
- [ENGINE_BADGE] — 色彩空间精度徽章（默认："True OKLab Matrix · sRGB / P3 Boundary"）。顶栏描述文字
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/oklch-perceptual-color-ramp-studio（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/oklch-perceptual-color-ramp-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
