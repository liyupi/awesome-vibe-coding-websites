> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端弹性液滴下拉刷新顶栏

请严格按照下方规范构建该页面。用你自己的业务内容替换所有 [VARIABLES] 变量，其余视觉、布局与动效细节保持不变。

## 简介
这是一个零外围装饰的独立 UI 组件展示舞台，在纯净的磨砂日光画布（#F5F6F8）正中呈现嵌入紧凑移动端动态卡片内的 [BRAND] 移动端弹性液滴下拉刷新顶栏。用户可以直接在动态列表上通过鼠标或触控向下拖拽，或点击 [SIMULATE_LABEL] 触发按钮，以对数阻尼橡皮筋物理拉扯电光钴蓝参数化 SVG 弹性液滴，达到阈值后干净扯断并切换为丝滑旋转加载器，随后以清脆翡翠绿对勾微粒爆散完成刷新并实时插入全新动态条目，最终弹性回弹至静止态。全部调参控件、可复制 TSX 代码与可选署名链接均严格收纳于右下角带有 `data-vf-stage-chrome` 属性的紧凑悬浮 Controls & Code 胶囊内。

- 目标受众：打造触感下拉刷新手势与流体 SVG 微交互的设计工程师、移动 Web 开发者与 UI 工艺团队。
- 目标：交付一款博物馆级、即开即拖的独立移动端液滴下拉刷新组件原语，具备真实 60fps 弹簧波纹 SVG 动力学与可复制 React + Tailwind TSX 源码。
- 语气与气质：富于表现力的色调工艺、通透明澈的日光精度、灵动且克制的物理弹性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 项目配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态构建产物在任意相对路径下稳定运行且不生成 Source Map。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/plus-jakarta-sans` 与 `@fontsource/jetbrains-mono`，并映射至 Tailwind 的 `sans` 与 `mono` 字体栈。
  - 将 [BRAND]、[FEED_TITLE]、[SIMULATE_LABEL]、[LIQUID_HEX]、弹性物理预设（紧绷 Taut、流动 Fluid、粘弹 Gooey）、初始 4 条动态与 8 条循环刷新动态池统一存放在 `src/content.ts` 中，严格使用相对时间表达（如「刚刚」「2 分钟前」「6 分钟前」「14 分钟前」），绝不出现公历日期或年份。
  - 在 `src/lib/elastic.ts` 中实现 60fps `requestAnimationFrame` 弹簧与液面波动物理求解器，驱动对数拖拽阻尼、参数化三次贝塞尔 SVG 液面弯月与拉丝颈部路径、顶部回弹阻尼波动，以及 `prefers-reduced-motion` 即时退化模式。
  - 在 `src/lib/audio.ts` 中实现程序化 Web Audio 合成器（仅在首次指针或键盘交互后延迟解锁 `AudioContext`），合成下拉张力柔和微嗒音、松手扯断瞬间清脆液滴弹响及完成对勾爆散时的明亮和声提示音。
  - 将页面 `<title>` 设为 `[BRAND] — 移动端弹性液滴下拉刷新顶栏`，并在 `index.html` 中内置极简几何液滴内联 SVG 图标。

## 变量
- [BRAND] — 应用或工作区品牌名称（默认：「汐岸」）。用于页面标题、无障碍标签及代码抽屉生成的 TSX 代码片段中的虚构工作区名。
- [FEED_TITLE] — 紧凑动态卡片顶栏标题（默认：「工作室动态」）。展示于紧凑移动端动态卡片顶部左侧的精炼标题。
- [SIMULATE_LABEL] — 一键模拟下拉刷新按钮文案（默认：「模拟下拉」）。让桌面与移动端访客一键触发完整弹性下拉刷新流程的精简操作标签。
- [LIQUID_HEX] — 主弹性液滴 HEX 色值（默认：`#2563EB`）。驱动 SVG 弹性液滴顶栏、下拉进度光晕与新增动态提示圆点的鲜明主色。
- [CREDIT] — 在控件抽屉底部保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-pull-to-refresh-elastic-header（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。当你替换变量值时，请按相同长度、语气与结构同步重写对应标题、标签与动态内容，同时保持布局、配色、字体与动效不变。
请将全部文案、配置项与链接集中存放在单一内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可一键替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-pull-to-refresh-elastic-header?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
