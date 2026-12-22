> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 弹簧物理与贝塞尔动效实验室

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余所有内容均保持不变。

## 简介
一款交互式 UI 动效物理与三次贝塞尔曲线实验室（[BRAND]，默认预设「[DEFAULT_PRESET]」、「[ENGINE_BADGE]」、「[EXPORT_TARGET]」）。将利落的瑞士工程绘图台美学与可拖拽 SVG 贝塞尔控制柄、真实 RK4 阻尼弹簧数值积分、实时 60fps Canvas 速度 / 加速度示波器、4 组交互式 UI 组件测试台，以及真实一键 CSS `linear()`、Motion 与 SwiftUI 代码导出融为一体。

- 目标受众：致力于雕琢原生级界面过渡质感的设计工程师、前端开发者、动效设计师与产品团队。
- 核心目标：让创作者在真实交互式 UI 组件上直观感受贝塞尔缓动与物理弹簧动量之间的微妙触感差异，并一键复制可用于生产环境的缓动代码。
- 视觉调性：瑞士工程绘图台——细腻的坐标方格纸、富有触感的可拖拽控制节点、等宽对齐的毫秒级遥测数据，绝无多余装饰。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，以确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在独立数学模块（`src/lib/motionMath.ts`）中实现真实的 RK4 弹簧物理数值积分（`a = (-k*(x-1) - c*v) / m`）与精确三次贝塞尔求值（`t -> (x, y)`），并同步生成精简多停靠点 CSS `linear(...)` 缓动字符串。
  - 使用 `requestAnimationFrame` 直接从实时数学求解器驱动全部 4 个 UI 预览组件与 60fps Canvas 速度 / 位移时间轴指针，支持 0.25x / 0.5x / 1x 慢动作细察以及键盘 Space 键一键重播。

## 变量
- [BRAND] — 动效物理工作台名称（默认值：「动律工坊」）。虚构的瑞士动效工程工具
- [BRAND_SLUG] — 小写域名标识（默认值：「kinetixlab」）。用于导出的 CSS Token 注释
- [DEFAULT_PRESET] — 初始弹簧预设标签（默认值：「清脆弹跳 · k=320 / c=24 / m=1.0」）。启动时默认加载
- [ENGINE_BADGE] — 物理引擎规格胶囊（默认值：「60fps RK4 弹簧 + 三次贝塞尔求解器」）。顶栏描述标签
- [EXPORT_TARGET] — 导出能力徽章（默认值：「CSS linear() · Motion · SwiftUI」）。顶栏工具能力标签
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/spring-physics-bezier-motion-lab（默认值：yes；删除此行即可移除）

「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按相同的长度、语气和结构重写每一处标题、段落、标签和图像描述。布局、色彩、字体与动效保持不变。
请将所有文案、图像路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/spring-physics-bezier-motion-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
