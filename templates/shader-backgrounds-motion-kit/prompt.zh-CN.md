> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# Shader 动态背景动效套件

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容；其余规范保持不变。

## 简介
为「[STUDIO_NAME]」构建一个通透流光的 **12 着色器确定性 WebGL/GLSL 动态背景工作室**，默认开启预设「[PRESET_TITLE]」。核心配备硬件加速的真实 WebGL2/WebGL1 片元着色器视口（采用确定性 `u_time = (loopPhase * 2π)` 周期噪波算法，确保每次导出均可无缝循环、零跳切），并在 WebGL 不可用时提供干净的 Canvas 2D 降级渲染。内置 **12 款风格迥异的原创程序化 Shader**：(1) **极光丝绸网格（Borealis Silk Mesh）**（流动的翠绿/青蓝光带）；(2) **液态阳极氧化铬（Liquid Anodized Chrome）**（镜面熔银波纹）；(3) **地形等高线（Topographic Contour Lines）**（发光海拔等值线）；(4) **棱镜光学焦散（Prism Optical Caustics）**（阳光折射水波与玻璃光束）；(5) **瑞士半调网点波（Swiss Halftone Dot Wave）**（富有韵律的光学点阵）；(6) **暖陶土肌理颗粒（Warm Terracotta Clay Grain）**（有机哑光颜料漂移）；(7) **日冕等离子体（Solar Corona Plasma）**（琥珀金磁力电弧）；(8) **磨砂玻璃拟态流体团（Frosted Glass Morph Blobs）**（柔和半透明景深场）；(9) **等轴测网格地平线（Isometric Grid Horizon）**（克制的建筑线框波动）；(10) **水墨晕染扩散（Ink Diffusion in Water）**（单色水墨旋度噪波）；(11) **虹彩油膜光泽（Iridescent Oil-Film Sheen）**（薄膜干涉珠光）；(12) **极简胶片颗粒暗角（Minimalist Film-Grain Vignette）**（电影感哑光氛围）。右侧面板支持编辑 3 组调色板 HEX 色标、缩放比例（Scale）、扭曲强度（Distortion）、循环时长（`4s/6s/8s`）、胶片颗粒感、可选主视觉叠加标题预览、**导出无缝循环 WebM**、**导出 2x PNG 壁纸**，以及 **复制 GLSL Shader / React 封装组件 / Remotion TSX**。

- 受众：创意开发者、品牌设计师以及需要可无缝循环高分辨率动态背景的视频剪辑师。
- 目标：提供 12 款 GPU 加速、无缝循环的程序化背景，支持实时 Uniform 调参与一键导出 WebM/PNG/GLSL。
- 语气：画廊级生成式 Shader 乐器感——沉静曜黑画框、通透绚丽的发光画布、精准数值化的 Uniform 参数滑块。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入并自托管全部 `@fontsource` 字体包；零外部字体或 CDN 请求。
  - 架构拆分为 16 个以上模块化文件，覆盖 `src/shaders/`（`webglHost.ts` 零依赖 WebGL 着色器编译器与 Uniform 渲染器，开启 `preserveDrawingBuffer:true` 以确保 PNG/WebM 清晰导出；`shaderCatalog.ts` 12 个采用确定性周期 `u_phase` 循环的 GLSL 片元着色器；`codeExport.ts` GLSL/React/Remotion 代码片段生成器）、`src/export/`（`loopExporter.ts`）以及 `src/components/`（`ShaderRail.tsx`、`ShaderStage.tsx`、`UniformPanel.tsx`）。
  - 确保全部着色器在 macOS Metal/ANGLE Chromium 环境下编译通过，零 WebGL 警告、零控制台报错。
  - 在任何可复制代码片段（HTML+GSAP / Remotion TSX / CSS）中，始终使用干净的 ESM 包导入语句（例如 `import gsap from 'gsap'` 或 `import { useCurrentFrame, interpolate } from 'remotion'`），绝不在源码任何位置写入外部 CDN URL（禁止出现 jsdelivr、unpkg、cdnjs 或 fonts.googleapis 字符串）。
  - 零控制台报错、零公历年份、零受保护商标品牌名、零 `<a href='./'>` 链接。确保在 1440x900 桌面端与 390x844 移动端视口下均具备利落的响应式布局。

## 变量
- [STUDIO_NAME] — Shader 工作室名称（默认：「光影着色台」）。顶栏工作室名称
- [PRESET_TITLE] — 默认主视觉着色器名称（默认：「极光丝绸网格」）。初始激活的预设名称
- [CREDIT] — 在页脚保留一个轻量的 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/shader-backgrounds-motion-kit（默认：是；删除此行即可移除）

「页面与区块」中的示例文案均基于默认值编写。如你替换了变量值，请按同等篇幅、语气与结构重写所有标题、段落、标签与画面内容；布局、配色、字体与动效保持原规范不变。
请将全部文案、素材路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/shader-backgrounds-motion-kit?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
