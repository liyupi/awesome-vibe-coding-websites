> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# OKLCH 感知色彩渐变生成器

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值，其余所有内容保持不变。

## 简介
一款色彩中性的日光瑞士感知 OKLCH 色阶与设计 Token 工作台（[BRAND]，默认色阶「[TOKEN_NAME]」、「[DEFAULT_HUE]」、「[ENGINE_BADGE]」）。实时绘制真实的二维明度×彩度（Lightness×Chroma）sRGB/P3 色域画布，通过色相偏移与彩度钟形曲线生成感知均匀的 11 级 `50–950` 色阶，为每一级色块实时计算 WCAG 对比度徽标，并支持一键导出 Tailwind v4 `@theme` / CSS / JSON Token。

- 目标受众：设计系统工程师、产品设计师、正在迁移至 Tailwind v4 OKLCH Token 的前端开发者及无障碍合规审计员。
- 核心目标：让构建符合无障碍标准、感知均匀的 50–950 品牌色阶变得轻松直观，同时清晰呈现高彩度色块何时突破 sRGB 进入 Display-P3 色域。
- 视觉调性：中性瑞士光学实验室——纯净无偏色的白/灰校色画框，让用户调试的品牌色阶拥有 100% 的视觉主导权与清晰度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中始终设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 的脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中导入 `@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 实现真实的 Bjorn Ottosson OKLab / OKLCH 到线性 sRGB 与 Display-P3 矩阵转换（`src/lib/oklchMath.ts`），对每组 `(L, H)` 二分查找色域内最大彩度，使色域裁切严格保持感知明度与色相不变，并实现真实的 WCAG 2.1 相对亮度对比度计算。
  - 以高清晰度渲染交互式二维明度（X）× 彩度（Y）Canvas 色域包络图，在色域曲线上标出全部 11 个色阶圆点（`50..950`）供直接点击/拖拽查看，并将保存的色阶持久化至 `localStorage`。

## 变量
- [BRAND] — OKLCH 色彩工坊名称（默认：「色织工坊」）。虚构的瑞士色彩工程工具
- [BRAND_SLUG] — 小写域名标识（默认：「chromaloom」）。用于导出 CSS 文件头部注释
- [TOKEN_NAME] — 默认 CSS Token 前缀（默认：「emerald」）。可编辑的 Token 标识，如 `--color-emerald-500`
- [DEFAULT_HUE] — 初始预设标签（默认：「162° · 阿尔卑斯翠绿阶梯」）。默认加载的色阶预设
- [ENGINE_BADGE] — 色彩空间精度徽标（默认：「真实 OKLab 矩阵 · sRGB / P3 色域边界」）。顶栏技术标识
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/oklch-perceptual-color-ramp-studio（默认：是；删除此行可移除）

以下「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与配图描述——保持相同的篇幅、调性与结构；布局、配色、字体与动效严格按说明保持不变。
请将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/oklch-perceptual-color-ramp-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
