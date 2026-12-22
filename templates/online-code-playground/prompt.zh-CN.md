> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 在线代码演练场

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
构建 [BRAND]，一款功能完备的浏览器端 HTML、CSS 与 JavaScript 代码演练场，具备带语法高亮的可拖拽分栏编辑器、HTML 标签自动补全、沙箱隔离实时 iframe 预览、支持报错与日志行号定位的实时控制台面板、5 套起始模板（包含一个通过本地打包 Three.js 运行的实时 3D 场景）、布局切换、localStorage 自动保存、URL 编码分享、真实 .zip 压缩包导出，以及内置 12 个可交互作品的示例画廊。

- 目标受众：前端工程师、创意编程开发者、网页设计讲师，以及希望直接在浏览器中原型化 UI 微交互、Canvas 动画、CSS 艺术与 Three.js 场景的学生。
- 核心目标：打开即进入活跃且富有视觉冲击力的实时代码与预览分屏工作台，加载瞬间自动运行动态起始示例，并支持一键切换至起始模板或 12 个作品的示例画廊。
- 视觉调性：精密暗色工作室 IDE 风格——利落的语法高亮配色、纤细精准的分隔线、醒目的柑橘橙运行操作按钮，以及薄荷绿实时执行状态遥测指示。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false。
  - 从已安装的 three npm 包中构建本地 UMD/IIFE 版本并输出至 public/vendor/three-sandbox.js，使沙箱 iframe 预览能够零 CDN 调用离线运行 Three.js。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk（字重 600、700）、@fontsource/inter（字重 400、500、600）与 @fontsource/jetbrains-mono（字重 400、500、600）。
  - 将所有品牌标签、5 套起始模板及 12 个预置画廊作品统一维护在 src/data/pens.ts 中。
  - 在 src/utils/zipAndShare.ts 中实现纯 TypeScript 的 CRC32 无压缩存储 ZIP 归档生成器，支持将 index.html、style.css 与 script.js 导出为真实可用的 .zip 文件。

## 变量
- [BRAND] — 演练场名称（默认值：「星火工坊」）。显示于顶部 IDE 工具栏、页面标题及导出的 README 中。
- [TAGLINE] — 简短副标题（默认值：「浏览器内实时运行 HTML、CSS、JS 与本地打包 Three.js 的代码演练场。」）。展示于画廊横幅与起始模板元信息中。
- [DEFAULT_AUTHOR] — 默认创作者署名（默认值：「林致远」）。显示于新建代码片段及画廊作品署名处。
- [EXPORT_PREFIX] — ZIP 导出文件名前缀（默认值：「xinghuo-pen」）。导出项目压缩包时使用的基础文件名前缀。
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接并指向 https://vibefather.ai/t/online-code-playground（默认值：yes；删除此行即可移除）

下方「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请按相同篇幅、语气与结构重写每一处标题、段落、标签与视觉内容；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`）并按区块键名组织，方便后续无需改动组件代码即可替换内容。

## 设计规范
### 配色
- 暗夜编辑底色 `#111318` — 应用主框架与代码编辑区画布底色
- 面板深岩灰 `#181C24` — 工具栏、标签栏、控制台顶栏与画廊卡片背景
- 幽深槽底 `#0C0E12` — 代码编辑器行号槽与实时控制台视口背景
- 柑橘运行橙 `#FF7A1A` — 主运行按钮、拖拽分栏激活态与强调徽章
- 薄荷成功绿 `#3DDC97` — 自动保存指示灯、执行成功徽章与日志高亮
- 信号玫红 `#FF5C72` — 运行时控制台错误与警告提示
- 粉笔亮白 `#E9EDF5` — 高对比度主界面文字与代码正文
- 钢灰静谧 `#8B95A7` — 行号、次级标签与元数据信息

### 字体排版
- 工作台品牌标识与画廊标题：Space Grotesk (OFL)，字重 600/700
- 控件与界面标签：Inter (OFL)，字重 400/500/600
- 代码编辑器、行号与控制台：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：全视口 IDE 工作台布局：52px 顶部命令栏、36px 面板标题栏、6px 可拖拽分栏手柄，以及可折叠的 180px 控制台抽屉。
- 圆角：利落的 8px 编辑器卡片圆角、6px 工具栏按钮圆角、999px 状态与标签胶囊圆角。
- 动效：工具栏按钮与布局切换胶囊具备流畅的 150ms 悬停高亮反馈
- 动效：代码变更自动持久化至 localStorage 时，自动保存圆点呈现细腻的薄荷绿脉冲闪烁
- 动效：实时 iframe 即时重渲染，并以毫秒为单位显示执行耗时读数
- 动效：所有过渡动效与画廊卡片悬停状态均尊重 prefers-reduced-motion 偏好设置
- 视觉与图像：纯代码绘制的 IDE 界面：沙箱 iframe 内部承载实时动态 HTML/Canvas/Three.js 预览，并为全部 12 个预置画廊作品提供清晰的几何 SVG/CSS 实时风格微缩预览图。

## 页面与区块
### 工作台 — [BRAND] (`#/editor`)
1. **顶部 IDE 命令栏** — 包含 [BRAND] 徽标与可编辑的当前作品标题输入框、柑橘橙主「运行」按钮（Cmd/Ctrl+Enter）、自动运行开关、起始模板下拉菜单（Canvas 粒子波浪、3D Three.js 场景、CSS 动态艺术、交互表单、空白画布）、布局切换器（左右分屏、上下堆叠、专注预览）、薄荷绿「已保存」自动保存指示器、「分享链接」按钮（将 HTML/CSS/JS 编码写入 URL hash 并复制链接）、「导出 .zip」按钮（下载包含 index.html、style.css、script.js 的真实压缩包），以及「画廊 (12)」路由切换入口。
   布局：桌面端采用紧凑的单行吸顶顶栏；390px 移动端优雅折行为两行控制栏且零横向溢出。
   动效：运行按钮具备明确按压反馈，分享链接弹出已复制轻提示，自动保存时触发薄荷绿闪光。
2. **可拖拽语法高亮代码编辑器面板** — 支持标签页切换或分栏模式的 HTML、CSS 与 JavaScript 编辑器，配备同步滚动行号槽、实时语法着色叠加层（标签、属性、选择器、关键字、字符串、注释）、Tab 键 2 空格缩进，以及输入 `<` 时触发的交互式 HTML 标签自动补全下拉列表（如 div、section、canvas、button、form、svg），选中后自动插入成对开闭标签。
   布局：左侧可拖拽调整宽度的编辑面板（桌面端拖拽手柄支持 28% 至 72% 宽度调节），带语言标签页、实时字节数/行数统计及可选的三栏垂直堆叠切换。
   动效：拖拽调整尺寸时分栏手柄平滑高亮为柑橘橙 #FF7A1A。
3. **实时沙箱预览与带行号控制台面板** — 沙箱 iframe（srcdoc）渲染用户编写的 HTML、CSS 与 JS，当代码检测到使用 THREE 时自动注入本地打包的 Three.js 运行时。通过 postMessage 捕获 console.log、console.warn、console.error 以及未捕获的 window.onerror / unhandledrejection 异常，并精确报告脚本行号；展示带时间戳的日志条目，提供清空控制台、筛选胶囊以及薄荷绿 #3DDC97 执行状态徽章。
   布局：右侧面板纵向划分为实时预览视口与可折叠的底部控制台抽屉。
   动效：每次运行完成后，实时执行徽章闪烁薄荷绿并刷新毫秒耗时。

### 12 个预置作品画廊 — [BRAND] (`#/gallery`)
1. **画廊顶栏与分类筛选器** — 凝练的暗色编辑风横幅，展示 [BRAND] 标题、[TAGLINE]、搜索输入框、分类筛选胶囊（全部、Canvas、Three.js 3D、CSS 艺术、交互界面、游戏与音频），以及快捷「返回编辑器」按钮。
   布局：通栏深岩灰横幅下方紧接单行分类筛选条。
   动效：对全部 12 个预置作品执行零延迟前端即时筛选。
2. **12 个预置作品交互网格** — 12 个原创且真正可运行的预置作品，涵盖 Canvas 动画、Three.js 3D 场景、CSS 动态艺术、交互式计算器/表单、音频合成器与迷你小游戏。每张卡片呈现独具特色的代码绘制预览视觉、标题、分类标签、创作者署名、代码行数，以及「在编辑器中打开」按钮，点击后立即将其 HTML/CSS/JS 载入 #/editor 并实时运行。
   布局：响应式 1/2/3 列卡片网格，采用 #181C24 深岩灰卡片配 1px 半透明白线边框（white/10）。
   动效：悬停时呈现细腻的柑橘橙描边高亮与轻微抬升位移。

## 素材
- icon：通过 npm 包 lucide-react (ISC 许可) 提供 IDE 控件、布局切换图标、控制台徽章与导出操作图标。
- font：通过 @fontsource/space-grotesk、@fontsource/inter 与 @fontsource/jetbrains-mono (OFL) 安装，并由 Vite 本地打包。
- image：由 npm 包 three (MIT) 构建并本地打包至 public/vendor/three-sandbox.js 的 Three.js 运行时，以及纯代码绘制的画廊作品 SVG 缩略图。

## 禁忌事项
- 严禁从任何外部 CDN 加载 Three.js、字体或脚本——必须将 Three.js 从 npm 本地打包。
- 严禁提及 CodePen、JSFiddle、CodeSandbox、StackBlitz 或任何第三方代码演练场品牌。
- 严禁伪造 ZIP 下载或 URL 分享功能——必须生成包含 index.html、style.css 与 script.js 的有效 .zip 二进制压缩包，并在页面加载时直接从 URL hash 解码还原分享项目。
- 严禁在界面中硬编码日历日期或版权年份。
- 严禁在 1440x900 桌面端或 390x844 移动端出现横向溢出。
- 严禁输出 source map 或将 src/ 复制进 dist/；务必保持 vite 的 base 设置为 './'。

---
— Prompt by VibeFather · https://vibefather.ai/t/online-code-playground · CC BY-NC 4.0（非商业用途；商业使用需获取 VibeFather Pro 授权）· 撤下申请：https://vibefather.ai/takedown
