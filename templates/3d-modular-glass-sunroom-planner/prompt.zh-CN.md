> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 模块化玻璃阳光房规划器

请严格按照下方规范构建该网站。将所有 [VARIABLES] 替换为你自己的内容，其余结构、视觉与交互规范保持不变。

## 简介
面向 [BRAND] 打造的旗舰级 Three.js 3D 玻璃阳光房与植物温室交互规划器。访客可直接在实时 3D 场景中自定义结构开间布局、框架材质、玻璃保温性能、四季日光照射角度、推拉玻璃门开合以及室内家居预设，并同步查看实时热工遥测数据与分项交钥匙报价清单。

- 目标受众：计划加建玻璃阳光房的业主、住宅建筑师、景观设计工作室以及高端定制温室制造商。
- 核心目标：首屏即呈现高工艺实时 3D 建筑工作室体验，通过充满触感反馈的在线定制与透明分项报价，推动访客高效转化为建筑咨询。
- 整体语气：温暖人文、建筑感强、触感清晰、克制务实，深深植根于材质工艺与自然日光体验。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false, outDir: 'dist' }`，确保所有资源在任意静态子路径下均可正常解析。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/fraunces`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 将品牌元数据、材质色板、玻璃热工参数、定价公式、室内预设与工程亮点全部集中在 `src/content.ts` 中，修改变量即可同步更新全站文案。
  - 使用 `antialias: true`、`alpha: false`、`powerPreference: 'default'`（严禁设置 `failIfMajorPerformanceCaveat: true`）、`ACESFilmicToneMapping` 和 `PCFSoftShadowMap` 初始化 `THREE.WebGLRenderer`，确保硬件与软件 WebGL 环境下第 1 帧即呈现锐利建筑几何。
  - 通过离屏 `HTMLCanvasElement` `CanvasTexture` 生成器纯代码合成全部 PBR 木纹、青石露台、人字拼橡木、陶土砖与建筑灰泥纹理，零外部图片请求。
  - 在 `src/audio.ts` 中编写细腻的 Web Audio API 合成模块，仅在首次用户交互后触发柔和的机械滴答与提示音，并在顶部栏提供清晰可见的静音/开启开关。
  - 仅在 WebGL 上下文创建返回 null 时提供优雅的 `Canvas2D` 建筑立面降级绘制，确保视口永不空白。
  - 全局遵循 `prefers-reduced-motion`，妥善降级 CSS 弹性过渡、镜头预设动画与日光循环。

## 变量
- [BRAND] — 工作室品牌名称（默认：「栖光玻璃筑造」）。虚构的阳光房或建筑玻璃幕墙工作室名称。
- [TAGLINE] — 品牌简短定位语（默认：「专为四季自然光打造的模块化建筑级玻璃阳光房。」）。展示于建筑工艺说明区标题与页脚。
- [SHOWROOM_CITY] — 工作室展厅所在地（默认：「杭州·良渚」）。展示于配置报价单与展厅页脚。
- [PRIMARY_CTA] — 主报价按钮文案（默认：「导出配置报价单」）。用于打开分项 BOM 物料清单与报价汇总弹窗。
- [CREDIT] — 在页脚保留一行低调的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-modular-glass-sunroom-planner（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你的变量值不同，请按同等篇幅、语气与结构重写每一处标题、段落、标签与画面文案，而布局、配色、字体与动效规范保持不变。
请将全部文案、素材路径与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-modular-glass-sunroom-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
