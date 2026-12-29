> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 紧凑型家庭健身房空间规划器

请严格按照下方规范构建该网站。将所有 [VARIABLES] 替换为你自己的内容，其余结构、视觉与交互规范保持不变。

## 简介
面向 [BRAND] 打造的战术电竞暗黑 HUD 风格 Three.js 3D 家庭力量房与深蹲架空间规划器。访客可精确设定房间尺寸，在硫化橡胶地垫上吸附放置并旋转力量器械，测试壁挂折叠深蹲架的收纳展开，实时校验杠铃片装卸与层高净空预警，并一键导出分项器械物料清单。

- 目标受众：将车库或次卧改造为力量房的居家训练者、精品健身器材工作室、私教空间以及定制力量器械厂商。
- 核心目标：提供零门槛、高辨识度的 3D 空间工程规划工具，消除用户“买回器械放不下”的顾虑，并通过即时分项配置清单直接促进转化。
- 整体语气：战术硬核、锐利精准、工程感强、充满运动张力，数据密集却毫不杂乱。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、@types/three (MIT)、lucide-react (ISC)、@fontsource/chakra-petch (OFL-1.1)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false, outDir: 'dist' }`，支持任意静态子路径部署。
  - 在 `src/main.tsx` 中引入 `@fontsource/chakra-petch`（500、600、700）、`@fontsource/space-grotesk`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 将全部品牌元数据、器械目录（占地尺寸、净空包络、自重 lbs、单价）、房间预设、地面材质与灯光方案集中定义于 `src/content.ts`。
  - 使用 `antialias: true`、`alpha: false`、`powerPreference: 'default'`（严禁设置 `failIfMajorPerformanceCaveat: true`）、`ACESFilmicToneMapping` 和 `PCFSoftShadowMap` 创建 `THREE.WebGLRenderer`，确保硬件与软件 WebGL 环境下第 1 帧即锐利呈现。
  - 通过离屏 `HTMLCanvasElement` `CanvasTexture` 工具纯代码生成斑点硫化橡胶地垫、哑光现浇混凝土墙面、橡木硬拉台嵌板、滚花精钢粗糙度贴图与声学木栅墙面，零外部资源依赖。
  - 实现 `Raycaster` 射线拾取，在视口中直接点击任意 3D 器械网格即可选中该模块，并在地面以高亮电光青柠 `#C6FF00` 战术线框标示占地范围。
  - 在 `src/audio.ts` 中基于 Web Audio 合成轻脆机械卡扣声与预警蜂鸣提示，仅在首次用户手势后启用，并由顶栏显眼的 SFX 静音/开启开关控制。
  - 仅在 WebGL 上下文创建失败时提供优雅的 `Canvas2D` 蓝图降级视图，并全局遵循 `prefers-reduced-motion`。

## 变量
- [BRAND] — 器械工作室品牌名称（默认：「铁格铸造」）。虚构的力量器械与健身空间规划品牌名称。
- [TAGLINE] — 品牌简短定位语（默认：「精准校准至每一英寸的精钢力量训练空间。」）。展示于顶栏提示、工程说明区与页脚。
- [UNIT_SYSTEM] — 默认计量单位标注（默认：「英制 (ft / lbs)」）。展示于遥测信息条中的计量口径说明。
- [PRIMARY_CTA] — 主物料清单导出按钮文案（默认：「导出配置物料单」）。用于打开分项器械 BOM 与楼板承重汇总弹窗。
- [CREDIT] — 在页脚保留一行低调的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/3d-compact-home-gym-space-planner（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你的变量值不同，请按同等篇幅、语气与结构重写每一处标题、段落、标签与画面文案，而布局、配色、字体与动效规范保持不变。
请将全部文案、素材路径与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-compact-home-gym-space-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
