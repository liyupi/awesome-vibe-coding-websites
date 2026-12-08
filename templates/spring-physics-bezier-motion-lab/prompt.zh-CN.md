> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 弹簧物理与贝塞尔运动实验室（Spring Physics & Bezier Motion Lab）

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个交互式 UI 动效物理与 cubic-bezier 实验室（[BRAND]，默认 '[DEFAULT_PRESET]'、'[ENGINE_BADGE]'、'[EXPORT_TARGET]'）。将清晰的瑞士制图台美学与可拖拽的 SVG 贝塞尔手柄、真实的 RK4 阻尼弹簧积分、实时 60fps Canvas 速度/加速度示波器、4 个交互式 UI 组件测试台，以及真正的 1 键导出 CSS `linear()`、Motion 和 SwiftUI 代码相结合。

- 受众：设计工程师、前端开发者、动效设计师，以及打造原生质感 UI 过渡的产品团队。
- 目标：让构建者在真实交互式 UI 组件上感受贝塞尔缓动与物理弹簧动量之间精确的触感差异，并一键复制可直接用于生产的缓动代码。
- 基调：瑞士工程制图台——清晰的方格纸网格、可触控拖拽的控制节点、表格化的毫秒级遥测数据，以及零装饰性冗余。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 配置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（400、500、600）。
  - 在一个干净的数学模块（`src/lib/motionMath.ts`）中实现真正的 RK4 弹簧物理积分（`a = (-k*(x-1) - c*v) / m`）和精确的 cubic-bezier 求值（`t -> (x, y)`），该模块还生成简化的多停靠点 CSS `linear(...)` 缓动字符串。
  - 使用 `requestAnimationFrame` 直接由实时数学求解器驱动全部 4 个 UI 预览组件和 60fps Canvas 速度/位置 scrubber，支持 0.25x / 0.5x / 1x 慢动作检查以及键盘 Space 重放。

## 变量
- [BRAND] — 运动物理工作台名称（默认："KinetixLab"）。虚构的瑞士运动工程工具
- [BRAND_SLUG] — 小写域名标识（默认："kinetixlab"）。用于导出的 CSS token 注释中
- [DEFAULT_PRESET] — 初始弹簧预设标签（默认："Tactile Pop · k=320 / c=24 / m=1.0"）。启动时加载
- [ENGINE_BADGE] — 物理引擎规格胶囊标签（默认："60fps RK4 Spring + Cubic-Bezier Solver"）。顶栏描述文字
- [EXPORT_TARGET] — 导出能力徽章（默认："CSS linear() · Motion · SwiftUI"）。页头工具标签
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/spring-physics-bezier-motion-lab（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/spring-physics-bezier-motion-lab?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
