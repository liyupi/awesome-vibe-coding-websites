> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 终端风格文档站

请严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你自己的值，其余内容保持不变。

## 简介
为虚构开源命令行工具 [BRAND]（[PURPOSE]）打造的三页终端风格文档站。界面以等宽字体为核心，采用近黑背景与单一琥珀强调色。站点包含固定顶栏、文件树侧边栏、滚动联动大纲、带复制按钮的终端窗口命令块，以及基于静态前端索引的 `/` 搜索面板。三个页面分别为「快速上手」、「命令参考」和「配置说明」，通过 Hash 路由串联。

- 目标受众：在终端中安装并使用 [BRAND] 的开发者——他们快速浏览并复制命令、查阅参数或配置键后即离开。次要受众：评估该项目是否严谨、维护良好的开源维护者。
- 核心目标：让新用户在一页之内从零完成首次成功运行，并确保每个命令、参数和配置键都能在两次按键（按 `/` 后输入）或一次侧边栏点击内直达。
- 语调风格：沉稳、精准、略带冷幽默，如同友善作者撰写的优质 man 手册。使用短句与第二人称，禁用感叹号和营销词汇。终端质感源自符号（`>`、`$`、`#`、`//`、`├─`）与排版，而非俏皮话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、@fontsource/jetbrains-mono (OFL-1.1)、@fontsource/ibm-plex-sans (OFL-1.1)、tailwindcss (dev) (MIT)、postcss (dev) (MIT)、autoprefixer (dev) (MIT)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化与配置：
  - 脚手架命令：`npm create vite@latest . -- --template react-ts`，随后安装 `npm i lucide-react @fontsource/jetbrains-mono @fontsource/ibm-plex-sans` 与 `npm i -D tailwindcss@3.4 postcss autoprefixer`，再执行 `npx tailwindcss init -p`。
  - `vite.config.ts`：设置 `base: './'`、`build.outDir: 'dist'`、`build.sourcemap: false`。除 `@vitejs/plugin-react` 外不引入其他插件。
  - 在 `src/main.tsx` 中引入 `@fontsource/jetbrains-mono/400.css`、`@fontsource/jetbrains-mono/500.css`、`@fontsource/jetbrains-mono/700.css`、`@fontsource/ibm-plex-sans/400.css`、`@fontsource/ibm-plex-sans/500.css`、`@fontsource/ibm-plex-sans/600.css`。
  - `tailwind.config.js`：`content` 设为 `['./index.html','./src/**/*.{ts,tsx}']`；在 `extend.colors` 中注册设计色标 `bg`、`surface`、`surface2`、`line`、`ink`、`muted`、`dim`、`amber`、`amberSoft`、`sand`；`fontFamily.mono = ['"JetBrains Mono"','ui-monospace','monospace']`，`fontFamily.sans = ['"IBM Plex Sans"','system-ui','sans-serif']`；定义关键帧 `blink`（0%,49% opacity 1；50%,100% opacity 0）和 `fadeUp`（从 opacity 0 translateY(4px) 到 opacity 1 translateY(0)）；动画 `blink` 为 `'1.06s steps(1) infinite'`，`fadeUp` 为 `'160ms ease-out'`。
  - `src/index.css`：引入 Tailwind 指令，设置 `html` 背景为 `#0d0c0a`、`color-scheme: dark`、`::selection` 背景为 `rgba(245,165,36,0.28)`，滚动条滑块 `#2a261f` 且轨道透明，`:focus-visible` 为 `2px solid #f5a524` 且 `outline-offset: 2px`，`[id]` 设置 `scroll-margin-top: 80px`，并添加 `@media (prefers-reduced-motion: reduce)` 块将所有元素的 animation 和 transition 设为 none、并将 html 的 `scroll-behavior` 设为 `auto`。
  - 将全部文案与数据集中存放在 `src/content.ts`：包含站点变量（BRAND、BINARY、PURPOSE、VERSION、CONFIG_FILE）、侧边栏分组、各页面区块、命令定义（name、synopsis、description、example lines、flags[]）、全局参数、退出码、配置小节（含 type、default、description 的 keys[]）、环境变量、提示框与页脚文案。组件只负责渲染这些数据。以下内容均按默认值编写；若变量值变更，请重写全部文案并虚构一套贴合 [PURPOSE] 的 6 个命令、参数、配置键、环境变量与终端输出，保持相同的数量、结构与表格形态。
  - 环境变量前缀由大写的 BINARY 派生（默认前缀 `BRINDLE_`）。所有终端示例均使用 [BINARY] 作为命令。
  - 路由：在 `src/router.ts` 中编写极简的 `useHashRoute` Hook（不引入路由库）。Hash 格式为 `#/<page>` 或 `#/<page>/<anchorId>`。页面包括 `getting-started`、`commands` 和 `configuration`。空 Hash、`#/` 或未知页面均渲染 `getting-started`。切换页面时滚动至顶部并在主栏重放 `fadeUp` 动画。存在 `anchorId` 时，渲染后对该元素调用 `scrollIntoView`。点击大纲和侧边栏锚点时调用 `scrollIntoView({behavior:'smooth'})` 并用 `history.replaceState` 更新为 `#/<page>/<anchorId>`。
  - 搜索：`src/search.ts` 在启动时从 `content.ts` 构建内存索引数组。每条索引为 `{ title, kind: 'page'|'section'|'cmd'|'flag'|'key'|'env', page, anchor, keywords }`。匹配规则：将查询转小写、按空白分词，要求每个词元均为 `title + ' ' + keywords` 的子串。标题以首个词元开头得 3 分，包含首个词元得 2 分，其余得 1 分。按分数降序、标题长度升序排列，最多返回 8 条结果。不引入搜索库。
  - 组件：`AppShell`、`TopBar`、`Sidebar`（桌面端侧栏与移动端抽屉）、`Outline`、`Terminal`（带复制功能的命令块）、`CodeFile`（带行号的文件块）、`Tabs`、`Callout`、`FlagTable`、`Heading`（悬停显示 `#` 锚点）、`SearchPalette`、`PrevNext`、`Footer`。在 `src/highlight.ts` 中手写用于 Shell 与 TOML 的轻量分词器，不引入语法高亮库。
  - `index.html`：`<title>[BRAND] 文档</title>`、`<link rel="icon" href="./favicon.svg">`、`lang="zh-CN"`。`public/favicon.svg` 以代码绘制：32×32 圆角矩形（`rx="6"`），填充 `#f5a524`，居中放置 `#0d0c0a` 粗体等宽字形 `>_`。
  - 在 `package.json` 中添加脚本 `dev: vite`、`build: tsc -b && vite build`、`preview: vite preview`。在项目根目录编写 `ASSETS.md`，列出两个 Fontsource 包与 `lucide-react` 的来源 URL、作者与许可证。

## 变量
- [BRAND] — 工具名称（默认："Brindle"）。项目显示名，用于页面标题、主标题与页脚。
- [BINARY] — 命令 / 二进制名（默认："brindle"）。用户在终端中输入的命令名，用于每条命令示例以及环境变量前缀。
- [PURPOSE] — 一句话定位（默认："一款本地优先、可缓存每个构建步骤的任务运行器"）。不带末尾句号的短语，用于衔接「[BRAND] 是……」句式。
- [VERSION] — 当前版本（默认："v2.4.0"）。显示于顶栏版本徽标、`--version` 输出及页脚。
- [CONFIG_FILE] — 配置文件名（默认："brindle.toml"）。配置说明页所记载的配置文件名。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/terminal-style-docs-site（默认：yes；删除此行即可移除）

「页面与区块」下的文案按默认值编写。若你的变量值不同，请按相同长度、语调与结构重写所有标题、段落、标签与画面文案。布局、色彩、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，以便后续替换内容时无需改动组件。

## 设计规范
### 色彩
- 背景 `bg` `#0d0c0a` — 页面底色、顶栏基底（85% 不透明度叠加模糊）
- 表层 `surface` `#15130f` — 侧边栏悬停态、卡片、搜索面板、表头行
- 次表层 `surface2` `#1c1a15` — 终端与代码块主体、行内代码背景、搜索面板选中行
- 线条 `line` `#2a261f` — 所有 1px 边框、分割线、表格线、静止态文件树符号
- 主墨 `ink` `#e8e3d8` — 正文文字、标题、终端命令文本
- 次灰 `muted` `#9a9284` — 次要文字、未激活导航项、表格说明文字
- 暗灰 `dim` `#6b6458` — 标签、行号、注释、终端输出耗时、分组标题
- 琥珀 `amber` `#f5a524` — 唯一强调色：链接、激活导航与 `>` 标记、方块光标、`$` 提示符、焦点环、参数名、TOML 分节头、「已复制」状态
- 柔琥珀 `amberSoft` `rgba(245,165,36,0.08)` — 提示框背景、激活侧边栏行底色、链接卡片悬停底色
- 沙金 `sand` `#d9c79e` — 代码中的字符串与行内代码文本；切勿用于 UI 边框装饰

### 字体排版
- 展示与界面（标题、导航、顶栏、表格、键盘快捷键、全部代码）：JetBrains Mono (OFL)，字重 400/500/700
- 正文段落（段落、列表项、表格说明单元格）：IBM Plex Sans (OFL)，字重 400/500/600

### 布局与动效
- 间距：4px 基础单位。顶栏高 56px。桌面端 ≥1280px 三栏网格：侧边栏 260px | 主栏（内容区最大宽度 760px，内边距 48px 56px）| 大纲 220px。1024–1279px 区间隐藏大纲。1024px 以下侧边栏收起为抽屉，主栏内边距 32px 20px。垂直节奏：H2 区块间距 64px，区块内元素间距 24px，段落与其后终端块间距 12px。字阶：H1 40px/1.15 等宽 700、字距 -0.02em（移动端 30px）；H2 24px/1.3 等宽 700，前缀 60% 不透明度琥珀色 `'## '`；H3 17px 等宽 500；正文 16px/1.7 Plex Sans 400 主墨色；小标签 11px 等宽大写字距 0.08em 暗灰色；终端与表格 14px 等宽（移动端 13px）。
- 圆角：终端、代码文件、提示框、链接卡片和表格为 6px；行内代码、kbd、徽标和按钮为 4px；搜索面板为 10px。禁用胶囊圆角。
- 动效：方块光标：顶栏品牌名后及首屏终端末尾各有一个 8×16px 琥珀方块，动画 `blink 1.06s steps(1) infinite`。
- 动效：首屏打字机（仅限「快速上手」页）：延迟 300ms 后以每字符 45ms 键入命令 `'[BINARY] run build'`，停顿 250ms 后每隔 120ms 逐行显现 5 行输出（opacity 0→1，100ms），随后显示新的 `'$ '` 提示符与闪烁光标。每次访问页面仅播放一次。
- 动效：切换页面：主栏重放 `fadeUp`（opacity 0→1，translateY 4px→0，160ms ease-out）。
- 动效：搜索面板：遮罩在 120ms 内淡入，面板以 120ms ease-out 从 scale 0.98→1 且 opacity 0→1 展开；关闭时 100ms 反向收起。
- 动效：移动端抽屉：以 200ms `cubic-bezier(.2,.8,.2,1)` 从 `translateX(-100%)` 滑入至 0，背景遮罩淡入至 `rgba(13,12,10,0.6)`。
- 动效：复制按钮：图标由 Copy 切换为 Check，琥珀色文字「已复制」以 120ms 透明度淡入，1600ms 后复原。
- 动效：悬停微交互：导航项与链接变色时长 120ms；链接卡片在 150ms 内将边框转为琥珀色并将箭头右移 3px。文本本身不做位移变换。
- 动效：仅在点击大纲与锚点时启用平滑滚动。在 `prefers-reduced-motion` 下：关闭打字机动画（首屏终端直接展示终态）、光标静止不闪烁、禁用所有淡入、滑动与平滑滚动。
- 图像与视觉：不使用任何照片或插画。全部视觉由字体、1px 边框及 HTML/CSS 绘制的终端与代码窗口构成。图标仅使用 14–16px、描边 1.75 的 Lucide 图标，默认次灰色（激活时琥珀色）。唯一图形文件为代码绘制的 `favicon.svg`。

## 页面与区块
### 全局应用外壳（`(shared shell)`）
1. **顶栏** — 左侧：暗灰色 `'~/'` 接主墨色 `'[BINARY]'`（15px 等宽 700）构成品牌标识，后随闪烁的琥珀色方块光标、一条 1px×16px `line` 竖线分隔符，以及 14px 次灰色 `'文档'`。桌面端右侧：搜索触发按钮（14px Lucide Search 图标、次灰色文字「搜索文档」、最右侧 `kbd '/'`；宽 280px、高 36px，`surface` 底色，1px `line` 边框，4px 圆角，悬停时边框变琥珀色）及版本徽标 `'[VERSION]'`（12px 等宽，次灰色，1px `line` 边框，4px 圆角，内边距 2px 8px）。移动端右侧：纯图标搜索按钮与菜单按钮（Lucide Menu，抽屉打开时变为 X），两者均为 40×40 点击热区。
   布局：固定定位、全宽、高 56px、z-index 40。背景 `rgba(13,12,10,0.85)` 搭配 `backdrop-filter: blur(8px)`，底部 1px `line` 边框。水平内边距 24px（移动端 16px）。Flex 横向两端对齐、垂直居中。
   动效：光标持续闪烁；搜索按钮边框颜色过渡 120ms。
2. **侧边栏** — 分组标题 `'// 入门'` 下含一个页面项 `'快速上手'`（路由 `getting-started`）。分组标题 `'// 参考'` 下含页面项 `'命令参考'`（`commands`）与 `'配置说明'`（`configuration`）。分组标题为 11px 大写暗灰、字距 0.08em，组上方留白 28px。页面项为 14px 等宽：未激活项为次灰色并左缩进 2ch 以与激活标记对齐；激活项带琥珀色 `'> '` 前缀、琥珀色文字及 `amberSoft` 底色，行高 32px、圆角 4px。仅在当前激活页面下方以文件树形式列出其 H2 锚点：每行以 `#4a443a` 的 `'├─ '`（末项为 `'└─ '`）开头，后接 13px 次灰色锚点标签；滚动监听命中的当前锚点变为琥珀色。「快速上手」锚点：安装、快速开始、第一个任务、延伸阅读。「命令参考」锚点：各命令一行（init、run、watch、cache、graph、doctor），随后全局参数与退出码。「配置说明」锚点：查找顺序、完整示例、[project]、[tasks.<name>]、[cache]、[env]、环境变量。侧边栏底部固定一个 1px `line` 边框提示盒，内含 12px 暗灰文字「按 `/` 搜索」，其中 `'/'` 置于 kbd 标签内。
   布局：桌面端（≥1024px）：粘性列宽 260px，top 56px，高 `calc(100vh - 56px)`，`overflow-y: auto`，右侧 1px `line` 边框，内边距 24px 16px，Flex 纵列且底部提示盒以 `mt-auto` 置底。移动端（<1024px）：同样内容置于宽 300px 的固定抽屉内，顶栏下方全高，`bg` 背景，z-index 50，后方带遮罩层。点击任意条目、遮罩层或按 Esc 关闭抽屉，打开时焦点自动移至首项。
   动效：抽屉滑入 200ms，条目色彩过渡 120ms。
3. **本页大纲** — 标题「本页目录」（11px 等宽大写，暗灰色）。列出当前页所有 H2 标题，13px 等宽次灰色，每行高 28px。当前激活标题为琥珀色且左侧有 2px 琥珀色竖条，其余左侧为 2px `line` 竖条。列表下方放置 12px 暗灰色「返回顶部 ↑」链接。
   布局：仅在 ≥1280px 显示。粘性定位 `top: 88px`，宽 220px，左内边距 24px。滚动联动采用针对 H2 元素的 `IntersectionObserver`，`rootMargin` 为 `'-80px 0px -65% 0px'`；当无标题相交时，保持视口上方最后一个标题处于激活态。
   动效：文字色与左侧指示条过渡 120ms。
4. **上下页导航与页脚** — 每页底部设两张跳转卡片。每张卡片含 12px 暗灰标签（「← 上一页」或「下一页 →」）及 16px 等宽主墨色页面标题。页面顺序为：快速上手 → 命令参考 → 配置说明；首页仅显示「下一页」，末页仅显示「上一页」。卡片下方为 13px 等宽暗灰页脚文字：`'[BRAND] [VERSION] · MIT 开源许可 · 纯文本编写文档'`。若在 Credit 配置中启用了 [CREDIT] 链接，则在第二行以同样样式渲染，链接文字默认次灰色、悬停变琥珀色。
   布局：卡片采用两列网格、间距 16px（移动端单列）；桌面端单独的「下一页」卡片落在右列。卡片带 1px `line` 边框、6px 圆角、内边距 16px 20px。页脚上外边距 64px、内边距 `24px 0 48px`，顶部 1px `line` 边框。
   动效：悬停卡片时边框变琥珀色、底色转为 `amberSoft`、箭头位移 3px。
5. **搜索面板** — 按下 `'/'`（仅当焦点不在 input、textarea 或 contenteditable 且未按修饰键时）、按下 `Ctrl+K` / `Cmd+K`，或点击任意搜索触发按钮均可打开。输入行左侧为琥珀色 `'/'` 符号，占位提示「搜索命令、参数、配置键…」，右侧显示 `'esc'` kbd 徽标。结果行高 40px：左侧固定宽度暗灰类型标签（`'[页面]'`、`'[小节]'`、`'[命令]'`、`'[参数]'`、`'[配置]'`、`'[环境]'`），中间为 14px 等宽主墨色标题（命中子串高亮为琥珀色），右侧右对齐 12px 暗灰所属页名。当前选中行具 `surface2` 底色、琥珀色 `'> '` 标记与琥珀色标题。查询为空时在「快速跳转」标题下展示 6 条推荐项：快速上手、run、cache prune、--jobs、[tasks.<name>]、BRINDLE_CACHE_DIR。无匹配时显示：`未找到与 "<query>" 匹配的结果 — 可尝试搜索 'run' 或 'cache'`。面板底行显示 12px 暗灰提示「↑↓ 切换 · ↵ 打开 · esc 关闭」。
   布局：全屏固定遮罩 `rgba(13,12,10,0.72)` 叠加 `blur(4px)`，z-index 60。面板水平居中于 `top: 12vh`，宽 `min(640px, 100vw - 32px)`，`surface` 背景，1px `line` 边框，10px 圆角，阴影 `0 24px 64px rgba(0,0,0,0.5)`。输入行高 52px 带底边框，结果列表最大高 360px 且溢出滚动。`ArrowUp`/`ArrowDown` 循环移动选中项并滚动保持可见，`Enter` 跳转至 `#/<page>/<anchor>` 并关闭，按 `Esc` 或点击遮罩关闭。面板打开时锁定焦点于内部，关闭后归还至原焦点元素。面板使用 `role="dialog"` 与 `aria-modal`，列表使用 `role="listbox"`。
   动效：遮罩淡入且面板 0.98→1 缩放，时长 120ms。

### 快速上手（`#/getting-started`）
1. **页头与首屏终端** — 12px 等宽暗灰面包屑：`'文档 / 入门 / 快速上手'`。H1：「快速上手」。导语（18px IBM Plex Sans 次灰色）：`'[BRAND] 是[PURPOSE]。本页带你在约一分钟内从零安装并跑通一次缓存构建。'` 紧接标题为 `'shell'` 的首屏终端，自动键入 `'$ [BINARY] run build'` 后依次打印：`'  ✓ install     cached   0.02s'`、`'  ✓ lint        cached   0.01s'`、`'  ● compile     ran      1.48s'`、`'  ● bundle      ran      0.36s'`、`'  done · 2 cached · 2 ran · 1.87s'`，最后落在新的一行 `'$ '` 提示符与闪烁方块光标上。输出中 `✓` 与 `'cached'` 为琥珀色，`●` 与 `'ran'` 为主墨色，耗时为暗灰色，汇总行为次灰色。
   布局：依次排列面包屑、间隔 12px 的 H1、间隔 16px 的导语、间隔 32px 且占满内容宽度的首屏终端。首屏终端不设复制按钮，且设置等于终态高度的 `min-height`，确保打字过程中无布局抖动。
   动效：按设计规范中的首屏打字机序列播放；减弱动态效果模式下直接展示终态。
2. **安装** — H2 `'## 安装'`（id `install`）。段落：「单一二进制文件，无需运行时环境。选择你常用的安装方式即可。」使用 Tabs 组件承载三个标签页 `'script'`、`'npm'`、`'cargo'`，各自内嵌一个 Terminal：`script` 为 `'$ curl -fsSL https://get.brindle.example/install.sh | sh'`；`npm` 为 `'$ npm install --global brindle'`；`cargo` 为 `'$ cargo install brindle-cli'`。随后段落「验证安装是否成功：」及 Terminal：`'$ [BINARY] --version'`，输出 `'brindle [VERSION]'`。
   布局：标签按钮置于终端标题栏位置取代标题。标签为 12px 等宽：未激活为暗灰，激活为主墨色加 2px 琥珀色底线。标签栏支持 `ArrowLeft`/`ArrowRight` 键盘切换，选中项持久化至 `localStorage` 的 `'<binary>-install-tab'` 键中。
   动效：标签内容即时切换，下划线以 150ms transform 平滑移动。
3. **快速开始** — H2 `'## 快速开始'`（id `quick-start`）。三个编号步骤，每步含琥珀色 13px 等宽编号（`'01'`、`'02'`、`'03'`）、H3 标题、一句说明和一个 Terminal。01「创建配置文件」——「在项目根目录运行 init，生成包含三个起步任务的 [CONFIG_FILE]。」——`'$ [BINARY] init --template minimal'` → `'created [CONFIG_FILE] (3 tasks)'`。02「运行默认任务」——「不指定任务名时，[BRAND] 会执行配置中的默认任务。」——`'$ [BINARY] run'` → `'  done · 0 cached · 4 ran · 2.31s'`。03「再次运行」——「输入未发生变化，因此所有步骤直接命中缓存返回。」——`'$ [BINARY] run'` → `'  done · 4 cached · 0 ran · 0.06s'`。
   布局：纵向步骤列表。每步为两列网格：48px 编号列 + 1fr 内容列。编号列中央以一条 1px `line` 竖线串连各步骤；移动端改为编号位于标题上方。
   动效：除复制按钮反馈外无额外动效。
4. **你的第一个任务** — H2 `'## 你的第一个任务'`（id `first-task`）。段落：「任务由一条命令及其依赖的文件集合构成。[BRAND] 会对输入内容计算哈希，哈希命中时直接恢复缓存产物。」紧接标题为 `'[CONFIG_FILE]'` 的 CodeFile，内容为：`'[tasks.test]'`、`'run = "npm test"'`、`'inputs = ["src/**", "test/**"]'`、`'deps = ["install"]'`。随后一个提示 Callout：标签 `'提示'`，正文「输入按文件内容哈希而非时间戳判定。仅保存文件但未改动内容不会导致缓存失效。」最后接 Terminal：`'$ [BINARY] run test'`。
   布局：CodeFile 顶栏风格同终端，含 14px Lucide FileText 图标与 12px 次灰色文件名；主体左侧为右对齐 3ch 宽暗灰行号，配 16px 沟槽内边距。Callout 带 2px 琥珀左边框、`amberSoft` 底色、右侧圆角 6px、内边距 16px 20px，标签行含 14px Lucide Info 图标与琥珀色 11px 等宽大写 `'提示'`，正文为 15px IBM Plex Sans 主墨色。
   动效：无。
5. **延伸阅读** — H2 `'## 延伸阅读'`（id `next-steps`）。两张链接卡片。卡片 1：Lucide Terminal 图标，标题「命令参考」，说明「查看全部命令、参数与退出码。」，链接 `#/commands`。卡片 2：Lucide Settings2 图标，标题「配置说明」，说明「了解 [CONFIG_FILE] 的所有配置键与默认值。」，链接 `#/configuration`。卡片末尾为暗灰色 `'→'`，悬停变琥珀色。
   布局：两列网格、间距 16px（移动端单列）。卡片 1px `line` 边框、6px 圆角、20px 内边距，图标琥珀色、标题 16px 等宽 700。
   动效：同全局上下页卡片悬停效果。

### 命令参考（`#/commands`）
1. **页头与用法** — 面包屑 `'文档 / 参考 / 命令参考'`。H1「命令参考」。导语：「每条 [BRAND] 命令都遵循同一语法结构，参数可置于任务名之前或之后。」标题为 `'用法'` 的 Terminal，内容 `'$ [BINARY] <command> [task] [flags]'`（可复制）。
   布局：与「快速上手」页头结构一致。
   动效：无。
2. **命令速查索引** — 6 条命令的紧凑列表。每行左侧为固定 10ch 宽的琥珀色 14px 等宽命令名，右侧为一行 15px 次灰 IBM Plex Sans 简介：`init` —「在当前目录生成一份 [CONFIG_FILE]。」；`run` —「执行任务及其依赖，并恢复已缓存步骤。」；`watch` —「在输入文件变动时自动重跑任务。」；`cache` —「查看、清理过期条目或清空本地步骤缓存。」；`graph` —「打印任务依赖关系图。」；`doctor` —「检测当前环境配置并指出异常。」每行链接至 `#/commands/<name>`。
   布局：类表格边框容器：1px `line` 边框、6px 圆角，每行高 44px 并以 1px `line` 分隔，水平内边距 16px。悬停行呈现 `surface` 背景并在命令名前显示琥珀色 `'>'`。移动端简介折行至命令名下方。
   动效：行悬停过渡 120ms。
3. **分命令详解（×6）** — 按顺序为每条命令设独立区块：`init`、`run`、`watch`、`cache`、`graph`、`doctor`。每个区块含 H2 `'## [BINARY] <name>'`（id `<name>`）、行内代码格式的用法概要、1–2 句说明、带输出的 Terminal 示例，以及 FlagTable（列：参数 | 默认值 | 说明）。`init`：概要 `'[BINARY] init [--template <name>] [--force]'`；示例 `'$ [BINARY] init --template monorepo'` → `'created [CONFIG_FILE] (6 tasks)'`；参数 `--template <name>` | `minimal` | 从内置模板初始化：minimal、monorepo 或 static-site；`--force` | `false` | 覆盖已存在的配置文件。`run`：概要 `'[BINARY] run [task] [flags]'`；示例同首屏终端输出；参数 `-j, --jobs <n>` | `CPU 核心数` | 最大并行执行步骤数；`--no-cache` | `false` | 忽略缓存并强制重跑所有步骤；`--dry-run` | `false` | 仅打印执行计划而不实际运行；`--filter <glob>` | `—` | 仅运行名称匹配的任务。`watch`：示例 `'$ [BINARY] watch test'` → `'  watching 42 files · ctrl-c to stop'`；参数 `--debounce <ms>` | `200` | 末次文件改动后的防抖等待时长；`--clear` | `false` | 每次重跑前清空终端屏幕。`cache`：概要 `'[BINARY] cache <ls|prune|clear> [flags]'`；示例 `'$ [BINARY] cache prune --older-than 14d'` → `'  removed 318 entries · freed 1.2 GB'`；参数 `--older-than <duration>` | `30d` | 用于 prune：清除早于该时长的缓存条目；`--json` | `false` | 以机器可读的 JSON 格式输出。`graph`：示例 `'$ [BINARY] graph build'` → 树形输出 `'build'`、`'├─ install'`、`'└─ lint'`、`'   └─ install'`；参数 `--format <tree|dot>` | `tree` | 输出格式；`--depth <n>` | `不限` | 到达第 n 层后截断。`doctor`：示例 `'$ [BINARY] doctor'` → `'  ✓ config parsed'`、`'  ✓ cache writable'`、`'  ! 2 tasks have no inputs (always rerun)'`；参数 `--fix` | `false` | 自动应用安全的修复项。
   布局：各区块以 64px 间距与 1px `line` 分隔线区分。H2 悬停时在左侧沟槽显现琥珀色 `'#'` 锚点链接（移动端隐藏），点击更新 Hash。FlagTable 占满内容宽度，1px `line` 边框、6px 圆角，表头采用 `surface` 背景与 11px 大写暗灰标签，正文行 14px、内边距 12px 16px、1px `line` 横线分隔。参数列为琥珀等宽且不换行，默认值列为沙金等宽，说明列为 15px 次灰 IBM Plex Sans。移动端外包横向滚动容器（`overflow-x: auto`），表格最小宽度 560px。
   动效：除复制按钮与锚点悬停外无额外动效。
4. **全局参数** — H2 `'## 全局参数'`（id `global-flags`）。说明：「以下参数适用于所有命令。」FlagTable：`--config <path>` | `./[CONFIG_FILE]` | 指定其他配置文件路径；`-q, --quiet` | `false` | 仅打印错误信息；`-v, --verbose` | `false` | 打印包括命中缓存在内的每一步骤详情；`--color <auto|always|never>` | `auto` | 控制终端彩色输出；`--version` | `—` | 打印版本号并退出；`-h, --help` | `—` | 显示命令帮助信息。
   布局：同 FlagTable 样式。
   动效：无。
5. **退出码** — H2 `'## 退出码'`（id `exit-codes`）。表格列：退出码 | 含义：`0` — 执行成功；`1` — 任务执行失败；`2` — 参数或配置文件无效；`3` — 缓存目录不可写；`130` — 被 `ctrl-c` 中断。
   布局：同表格样式，退出码列宽 80px，采用琥珀色等宽字体。
   动效：无。

### 配置说明（`#/configuration`）
1. **页头与查找顺序** — 面包屑 `'文档 / 参考 / 配置说明'`。H1「配置说明」。导语：`'[BRAND] 从项目根目录读取唯一的 [CONFIG_FILE] 文件。除任务的 run 字段外，其余所有配置键均为可选。'` H2 `'## 查找顺序'`（id `lookup-order`），后接 14px 等宽有序列表，每项以琥珀色数字开头：`'1  --config 命令行参数'`、`'2  BRINDLE_CONFIG 环境变量'`、`'3  ./[CONFIG_FILE]'`、`'4  向上查找最近包含 [CONFIG_FILE] 的父目录'`。随后一句说明：「优先采用最先找到的文件，多个配置文件之间绝不合并。」
   布局：有序列表行距 8px，序号固定 3ch 宽列。
   动效：无。
2. **完整示例** — H2 `'## 完整示例'`（id `example`）。带行号与复制按钮的 CodeFile，标题为 `'[CONFIG_FILE]'`，精确包含以下内容：`'# [CONFIG_FILE]'`、`'[project]'`、`'name = "atlas-web"'`、`'default = "build"'`、`''`、`'[cache]'`、`'dir = ".brindle/cache"'`、`'max_size = "5GB"'`、`'compress = true'`、`''`、`'[env]'`、`'NODE_ENV = "production"'`、`''`、`'[tasks.install]'`、`'run = "npm ci"'`、`'inputs = ["package-lock.json"]'`、`''`、`'[tasks.lint]'`、`'run = "npm run lint"'`、`'inputs = ["src/**/*.ts"]'`、`'deps = ["install"]'`、`''`、`'[tasks.build]'`、`'run = "npm run build"'`、`'inputs = ["src/**", "vite.config.ts"]'`、`'outputs = ["dist/**"]'`、`'deps = ["install", "lint"]'`。
   布局：CodeFile 的复制按钮位于标题栏右侧。语法高亮：`'# …'` 注释为暗灰色，`[section]` 分节头为琥珀色，键名为主墨色，`'='` 为暗灰色，字符串为沙金色，布尔值与数字为琥珀色。
   动效：无。
3. **配置键参考** — 四个 H2 区块，每个含一句简介和四列表格（键 | 类型 | 默认值 | 说明）。`'## [project]'`（id `project`）：`name` | `string` | `目录名` | 显示在日志和依赖图输出中；`default` | `string` | `—` | 未指定任务名时默认执行的任务；`root` | `string` | `"."` | inputs 与 outputs 路径解析基准目录。`'## [tasks.<name>]'`（id `tasks`）：`run` | `string` | `必填` | 要执行的 Shell 命令；`inputs` | `string[]` | `[]` | 用于计算缓存键的文件通配符；`outputs` | `string[]` | `[]` | 需存入缓存并在命中时恢复的文件通配符；`deps` | `string[]` | `[]` | 必须先行完成的前置任务；`env` | `table` | `{}` | 仅对该任务生效的额外环境变量；`cache` | `bool` | `true` | 对含副作用的任务可设为 false。`'## [cache]'`（id `cache-config`）：`dir` | `string` | `".brindle/cache"` | 步骤产物的存储目录；`max_size` | `string` | `"5GB"` | 超出上限后自动淘汰最旧条目；`compress` | `bool` | `true` | 是否压缩存储缓存产物。`'## [env]'`（id `env`）：`任意键` | `string` | `—` | 注入所有任务并参与缓存键计算。在 `[env]` 之后放置警告 Callout：标签 `'警告'` 配 Lucide TriangleAlert 图标，正文「`[env]` 中的值会参与缓存键计算并写入磁盘。请勿将密钥写入此处，应改为从 Shell 环境中读取。」
   布局：配置键表格沿用 FlagTable 样式并设为 4 列：键为琥珀等宽，类型为次灰等宽，默认值为沙金等宽，说明为次灰 IBM Plex Sans。侧边栏与大纲中如实显示带方括号的名称（`'[project]'` 等）。警告 Callout 与提示 Callout 同样式，仅替换图标与标签。
   动效：无。
4. **环境变量** — H2 `'## 环境变量'`（id `environment-variables`）。说明：「环境变量会覆盖配置文件，命令行参数会覆盖前两者。」表格列：变量名 | 默认值 | 说明：`BRINDLE_CONFIG` | `—` | 指定配置文件路径；`BRINDLE_CACHE_DIR` | `.brindle/cache` | 覆盖 `[cache].dir`；`BRINDLE_JOBS` | `CPU 核心数` | 等同于 `--jobs`；`BRINDLE_LOG` | `info` | 可选 `error`、`warn`、`info`、`debug`；`NO_COLOR` | `—` | 设为任意值即可禁用彩色输出。
   布局：同表格样式，变量名列使用琥珀色等宽字体且不换行。
   动效：无。

## 素材
- 字体：JetBrains Mono（400、500、700），通过 `@fontsource/jetbrains-mono` npm 包引入 `src/main.tsx` 并由 Vite 打包。许可证 OFL-1.1，需列入 `ASSETS.md`。
- 字体：IBM Plex Sans（400、500、600），通过 `@fontsource/ibm-plex-sans` npm 包引入 `src/main.tsx`。许可证 OFL-1.1，需列入 `ASSETS.md`。
- 图标：仅使用 `lucide-react` (ISC) 中的 Search、Menu、X、Copy、Check、FileText、Info、TriangleAlert、Terminal、Settings2、ArrowUp。尺寸 14–16px，`strokeWidth` 为 1.75。禁用品牌图标（不得含 GitHub 或其他 Logo 图形），需列入 `ASSETS.md`。
- 图像：无位图。唯一图形为代码绘制的 `public/favicon.svg`：32×32 琥珀色（`#f5a524`）圆角矩形，内含 `#0d0c0a` 的 `'>_'`。终端与代码窗口、圆点、分隔线及树形符号均以 HTML、CSS 或文本绘制。

## 禁忌事项
- 严禁任何形式的后端：无服务端代码、API 路由、数据库、鉴权、埋点统计或第三方 API。搜索完全在浏览器端基于内存索引运行。
- 不得出现会向外提交的表单，搜索框仅作本地筛选。
- 所有字体必须通过 Fontsource 自托管，绝不从 `fonts.googleapis.com`、`fonts.gstatic.com` 或其他字体 CDN 加载。
- 严禁使用任何 CDN `<script>` 或 `<link>` 标签，脚本、字体、图标和图像全部本地打包。
- 生产构建必须压缩代码且不生成 Source Map（`build.sourcemap: false`），且不得将 `src/` 复制到 `dist/`。
- 资源路径一律使用相对路径（Vite `base: './'`），路由仅使用 Hash 路由（`#/getting-started`、`#/commands`、`#/configuration`）。指向文件的链接须指向 `./index.html`，不得指向裸目录。
- `dist/` 体积控制在 20 MB 以内，在 1440×900 与 390×844 分辨率下控制台零报错。若 Clipboard API 不可用，则在 `try/catch` 内回退至隐藏 textarea 配合 `execCommand('copy')`，确保永不抛出异常。
- 严格尊重 `prefers-reduced-motion`：关闭打字机动画、光标闪烁、淡入淡出、抽屉滑动与平滑滚动。
- 复制按钮仅复制命令行本身：剥离行首的 `'$ '` 并排除输出行，多行命令以换行符拼接。
- 用户在 input、textarea 或 contenteditable 中输入时，不得触发 `'/'` 搜索快捷键。
- 严禁使用文档框架（Docusaurus、VitePress、Nextra、Starlight、Mintlify 等）、路由库、搜索库、语法高亮库，亦不得复制 Aceternity UI、Tailwind Plus/Tailwind UI 或任何现成文档主题的代码与组件。
- 不得使用任何真实 CLI 工具的名称、Logo、ASCII 字符画横幅或吉祥物，也不得抄袭真实文档站的命令名、参数或文案；全部内容均为 [BRAND] 原创虚构。
- 不得复刻任何现有终端应用或文档品牌的配色与视觉识别，仅使用本规范定义的色板并以琥珀色作为唯一强调色。
- 禁用商业或专有字体、品牌 Logo 及包含品牌商标的图标集。
- 不得出现真实人物、头像、用户评价或截图。
- 不得添加多余 SEO 标签：不加 meta description、Open Graph、JSON-LD 或 sitemap，仅保留 `<title>[BRAND] 文档</title>` 与 favicon。
- 将所有文案保存在 `src/content.ts` 中；变量值变化时同步重写该文件文案，切勿在组件中硬编码文本。
- 除非用户明确要求，否则不得更改技术栈（Vite 5 + React 18 + TypeScript + Tailwind CSS 3.4 + lucide-react + Fontsource）。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/terminal-style-docs-site · CC BY-NC 4.0（非商业用途；商业使用需购买 VibeFather Pro 许可） · 申请下架：https://vibefather.ai/takedown
