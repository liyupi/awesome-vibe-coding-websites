> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 终端 CLI 命令构建器组件

请严格按照下方规范构建此独立 UI 组件页面。将其中的 [VARIABLES] 替换为你自己的内容；其余架构、视觉与动效细节保持完全一致。

## 简介
面向 [BRAND] 的纯净摄影棚舞台（Pure Studio Stage）独立 UI 组件，居中呈现于均一纯色深邃终端炭黑画布（#080B11）之上，不带任何常驻顶栏、导航栏、营销宣传文案、侧边栏或页脚。组件呈现一条极致利落的开发者 CLI 安装命令与参数组合条，包含：（1）紧凑顶栏内置 4 项分段式包管理器切换器（「pnpm」「npm」「bun」「yarn」），配丝滑滑动激活胶囊底板，即时改写执行前缀（pnpm dlx / npx / bunx / yarn dlx），右侧带实时等宽参数计数徽章；（2）凹陷暗色终端实时语法高亮命令视口，动态渲染完整组合命令（例如 `pnpm dlx [CLI_PKG]@latest [CLI_VERB] [APP_DIR] --ts --tailwind`），按语法词元分色高亮并在每次切换时闪烁柔和字符高亮波，右侧锚定高对比度一键 Copy 按钮，点击后触发翠绿勾选动画爆发与 8 射线 SVG 微火花，并显示「Copied」即时确认；（3）四枚可切换交互式 CLI 参数芯片（「--ts」「--tailwind」「--strict」「--edge」），首屏默认激活「--ts」与「--tailwind」使静止画面饱满真实，点击即刻更新命令与脚手架清单；（4）卡片底部内置凹陷实时 Dry-Run 演练预览条，实时计算当前包管理器与激活参数对应的脚手架配置、预估安装耗时与目标运行时，并配有「Dry Run」微按钮可一键流式重放 3 行无日期终端输出；（5）严格由用户手势触发的克制 Web Audio 终端轻脆按键与复制双音提示声，并将声音静音、Controls 控制浮层与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一折叠收纳于右下角带有 data-vf-stage-chrome 属性的悬浮胶囊条中。

- 目标受众：打造高转化率 CLI 快速上手安装组件的开发者工具创始人、开源项目维护者、技术文档工程师与前端设计师。
- 核心目标：在均一深邃终端炭黑摄影棚舞台上，以真实可复用的文档组件尺寸呈现一条极速响应、触感利落的 CLI 命令构建条，让访客切换包管理器、自由组合参数、运行实时 Dry-Run 预览、体验火花反馈一键复制并获取干净 TSX 代码。
- 视觉调性：锋利克制的暗色终端工程美学——严谨等宽几何、高对比度语法词元、干脆触感回弹与零冗余杂音。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT), react-dom (MIT), lucide-react (ISC), tailwindcss (MIT), @tailwindcss/vite (MIT), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。零后端、零服务端代码、零外部 API 请求。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './'、plugins: [react(), tailwindcss()] 以及 build: { sourcemap: false, minify: 'esbuild' }。
  - 在 src/main.tsx 中本地自托管引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)，严禁任何外部 CDN 链接。
  - 按清晰模块化结构组织源码：src/content.ts、src/types/cli.ts、src/lib/cliBuilder.ts、src/lib/terminalAudio.ts、src/lib/codeExport.ts、src/hooks/useReducedMotion.ts、src/components/CliCommandBuilder.tsx、src/components/CopyBurstButton.tsx、src/components/DryRunStrip.tsx、src/components/StageCornerChrome.tsx、src/components/ControlsPopover.tsx、src/components/CodeDrawer.tsx、src/App.tsx、src/main.tsx 与 src/index.css。
  - 将右下角外层悬浮舞台控件容器（包含声音静音切换、Controls 按钮与浮层、Code 代码抽屉触发器与滑出抽屉）严格固定于 fixed bottom-4 right-4（距边 16px），并务必在该外层固定包装元素上添加精确的 HTML 属性 data-vf-stage-chrome，确保卡片缩略图与悬停预览视频自动隐藏角落控件，同时实时演示页保持 100% 可交互。
  - 在 src/lib/cliBuilder.ts 中实现精准的包管理器执行前缀映射：pnpm -> 'pnpm dlx'、npm -> 'npx'、bun -> 'bunx'、yarn -> 'yarn dlx'，分别绑定真实且确定性的预估安装耗时（pnpm ~1.4s、npm ~2.6s、bun ~0.5s、yarn ~1.8s）与精确锁文件名（pnpm-lock.yaml、package-lock.json、bun.lock、yarn.lock）。严禁在任何位置包含公历日期或年份。
  - 以结构化交互词元渲染实时语法高亮命令行：静默提示符 '$'（#64748B）、亮天青执行前缀（#38BDF8）、暖霜白包名 `[CLI_PKG]@latest`（#F8FAFC）、琥珀金子命令 `[CLI_VERB]`（#FBBF24）、利落石板灰目录参数 `[APP_DIR]`（#CBD5E1），以及各激活 CLI 参数（'--ts' #38BDF8、'--tailwind' #2DD4BF、'--strict' #A78BFA、'--edge' #34D399），每次切换或启停均伴随 280ms 字符高亮流光/轻弹动画。
  - 在 CopyBurstButton.tsx 中实现剪贴板复制（并在 Clipboard API 不可用时提供优雅降级），将 Copy 图标变形为翠绿 Check 对勾并伴随 420ms 8 射线 SVG 微火花爆发动画，同时展示「Copied」状态 1800ms 后平滑复位。
  - 在 CLI 卡片底部槽位实现 DryRunStrip.tsx：首屏静止态即展示实时 3 行演练预览，精准映射当前包管理器与激活参数（如解析出的配置文件 tsconfig.json + tailwind.config.ts、运行时目标 Node/Edge、锁文件与冷启动耗时），并配有交互式「Dry Run」微按钮，点击后在约 950ms 内按序逐行流式重放 3 行精炼终端输出并带动态脉冲点。
  - 在 src/lib/terminalAudio.ts 中以纯 Web Audio API 合成细腻终端声效（零外部音频文件，严格在用户直接指针/键盘手势内初始化）：切换包管理器或点选参数芯片时触发轻脆机械微动滴答、一键复制成功时响起愉悦上升双音终端清鸣、Dry Run 演练结束时奏响柔和完成提示音，全面服从 data-vf-stage-chrome 内的静音开关。
  - 保持 src/components/CliCommandBuilder.tsx、CopyBurstButton.tsx、DryRunStrip.tsx、cliBuilder.ts 与 terminalAudio.ts 与 StageCornerChrome 完全解耦，使 Code 抽屉可导出干净、独立、零 CDN 的 shadcn/Tailwind + React TypeScript 组件代码（CliCommandBuilder.tsx）并支持一键复制 TSX。

## 变量
- [BRAND] — 页面标题与导出 TSX 注释中的虚构开发者 CLI 品牌名（默认值：「锻核 CLI」）。简短虚构开发工具品牌名，严禁使用真实框架商标。
- [CLI_PKG] — 实时 CLI 命令中渲染的虚构 npm 包名标识（默认值：「forgekit」）。小写连字符格式包名，不含真实商标。
- [CLI_VERB] — 默认 CLI 子命令动作动词（默认值：「init」）。如 init、create 或 scaffold 等简短命令动词。
- [APP_DIR] — 命令行中跟随子命令的目标项目目录参数（默认值：「my-app」）。简短项目目录名。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/terminal-cli-command-builder-bar 的小号「Template by VibeFather」署名链接（默认：yes；删除此行可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你替换了变量值，请同步改写所有标题、段落与标签文案，保持同等篇幅、语气与结构；布局、配色、字体与动效严格遵循设计规范。
将全部文案、参数配置与链接集中在单一内容文件（例如 `src/content.ts`）中按区块组织，方便后续无需改动组件即可替换内容。

## 设计规范
### 配色方案
- 深邃终端炭黑 `#080B11` — 满屏 100dvh 均一纯色摄影棚画布底色，零渐变或网格纹样
- 控制台石板表层 `#0E131D` — 居中 CLI 命令构建器主卡片表层，配顶部细腻镜面内高光
- 凹陷命令行槽底 `#090D14` — 实时命令输入视口、分段切换轨道与 Dry-Run 演练输出槽底
- 工程细线边框 `#1E2738` — 1px 卡片外框、区块分隔线、未激活芯片边框与舞台胶囊边框
- 终端霜白高对比字 `#F8FAFC` — 包名标识词元、激活包管理器文字与复制按钮文本色
- 终端静默石板灰 `#8B98AE` — 未选中包管理器标签、提示符、辅助计数与次级演练文案
- 执行前缀天青蓝 `#38BDF8` — 包管理器前缀（pnpm dlx / npx / bunx / yarn dlx）、--ts 激活芯片与聚焦环
- Tailwind 翠青微光 `#2DD4BF` — --tailwind 激活芯片高光与实时命令行切换流光
- 严格模式鸢尾紫 `#A78BFA` — --strict 激活芯片高光与演练类型检查标签色
- 复制成功翠绿 `#10B981` — 一键复制对勾火花爆发、--edge 激活芯片与演练就绪状态灯

### 字体排版
- 卡片状态标题、Dry Run 徽章与 Controls 浮层标题：Space Grotesk (OFL)，字重 500/600/700
- 分段包管理器切换标签、复制按钮与舞台控件文案：Inter (OFL)，字重 400/500/600
- 实时 CLI 命令行、参数芯片、Dry-Run 终端输出与 TSX 代码：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距与比例：全视口 100dvh 居中弹性布局摄影棚舞台，在均一纯色 #080B11 上将单一利落的开发者 CLI 命令构建卡片严格置于视觉正中，四边保留充裕深邃终端炭黑留白。在 1440x900 桌面端，居中卡片采用真实可复用的开发文档宽度：max-w-[660px] w-full，自上而下整齐划为四道紧凑横带——52px 包管理器顶栏、72px 实时语法高亮命令行与复制按钮视口、54px 交互式 CLI 参数芯片条、以及约 122px 凹陷实时 Dry-Run 预览条（静止总高约 320px），焦点凝练且完美适配智能镜头构图。在 390x844 移动端，卡片紧凑适配于 calc(100vw - 24px)，命令行视口支持内部平滑横向滚动不生硬折行，4 枚参数芯片清爽换行排布，外层严格保持 0px 横向溢出。右下角舞台控件严格距边 16px（bottom-4 right-4）。
- 圆角规范：CLI 构建主卡片 18px 圆角，凹陷命令行视口与 Dry-Run 输出槽 12px 圆角，分段包管理器轨道与复制按钮 10px 圆角，交互式 CLI 参数芯片、状态圆点与右下角舞台胶囊 9999px 全圆角，Controls 浮层 16px 圆角，Code 抽屉左侧 14px 圆角。
- 动效：丝滑分段包管理器切换：点击 pnpm / npm / bun / yarn 时，激活态底板在 200ms cubic-bezier(0.22, 1, 0.36, 1) 内平滑滑动，并同步闪烁高亮更新后的执行前缀词元。
- 动效：参数切换词元高亮脉冲：点选 --ts、--tailwind、--strict 或 --edge 时，对应参数词元伴随 280ms 微亮底边扫光流畅嵌入或淡出命令行。
- 动效：一键复制对勾火花爆发：点击 Copy 后图标顺滑变形为翠绿对勾并迸发 420ms 8 射线 SVG 微火花，切换为「Copied」确认胶囊。
- 动效：交互式 Dry-Run 终端流式输出：点击「Dry Run」后在约 950ms 内按序逐行展开 3 行逼真脚手架演练日志并伴随翠绿终端脉动指示灯。
- 动效：手势门控 Web Audio 终端声效：切换管理器与参数时伴随清脆机械微动轻响，复制成功奏响柔和双音终端提示鸣，服从静音与 prefers-reduced-motion。
- 视觉资产：100% 代码精密渲染的暗色终端界面几何、自定义词元级命令语法高亮、动态内联 SVG 复制火花爆发与 Lucide 矢量图标（零照片、零第三方商标、零外部网络资源）。

## 页面与区块
### [BRAND] — 终端 CLI 命令构建器组件（`index.html`）
1. **深邃终端炭黑纯色舞台** — 全视口均一纯色深邃终端炭黑画布（#080B11），零顶部导航栏、零页面标题或营销文案、零侧边栏、零页脚。将单一极致利落的开发者 CLI 安装与参数组合条严格居中于视口正中。
   布局：min-h-[100dvh] w-full bg-[#080B11] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative。
   动效：静止均一纯色 #080B11 背景画布，零背景渐变或噪点干扰。
2. **包管理器分段切换与顶栏** — 卡片顶部的精炼控制行（#0E131D 表层、1px #1E2738 底部分隔线），左侧配紧凑终端箭头徽标，中部内置 4 项分段式包管理器切换器（「pnpm」「npm」「bun」「yarn」）配丝滑滑动激活胶囊底板，右侧显示实时等宽激活参数计数胶囊（如「2 flags」，随参数勾选动态更新）。
   布局：卡片容器采用 w-full max-w-[660px] rounded-[18px] border border-[#1E2738] bg-[#0E131D] shadow-[0_28px_68px_-20px_rgba(0,0,0,0.88),inset_0_1px_0_rgba(255,255,255,0.05)] overflow-hidden。顶栏采用 flex flex-wrap items-center justify-between gap-2 px-4 py-3 border-b border-[#1E2738]。
   动效：200ms cubic-bezier(0.22, 1, 0.36, 1) 平滑滑块切换 pnpm / npm / bun / yarn。
3. **实时语法高亮命令行与火花复制按钮** — 视觉核心凹陷暗色命令盒（#090D14、1px #1E2738 边框、rounded-[12px]），以等宽语法分色词元实时渲染命令：静默「$」提示符、天青色执行前缀（pnpm dlx / npx / bunx / yarn dlx）、霜白包名（`[CLI_PKG]@latest`）、琥珀金动词（`[CLI_VERB]`）、目标目录（`[APP_DIR]`）及随切换闪烁高光的各激活参数词元（`--ts`、`--tailwind` 等）。右侧锚定高触感「Copy」按钮（Copy 图标 + Copy 文案），一键复制完整命令并激发翠绿勾选变形、8 射线 SVG 火花爆发与柔和 Web Audio 清鸣。
   布局：外间距 px-4 pt-4 pb-3；内槽采用 flex items-center justify-between gap-3 rounded-[12px] border border-[#1E2738] bg-[#090D14] pl-4 pr-2.5 py-2.5；命令行容器采用 flex-1 min-w-0 overflow-x-auto whitespace-nowrap font-mono text-[13px] sm:text-[14px]。
   动效：每次命令变更触发 280ms 词元高亮闪烁，点击复制触发 420ms 翠绿 SVG 火花爆发。
4. **可切换交互式 CLI 参数芯片条** — 位于命令框下方的清爽水平芯片栏，提供四枚触感可切换 CLI 选项芯片：「--ts」（TypeScript 配置，默认激活）、「--tailwind」（Tailwind CSS v4 预设，默认激活）、「--strict」（严格 Lint 与类型守卫）以及「--edge」（Edge 运行时构建）。每枚芯片含状态圆点/对勾、等宽参数名与清晰激活态描边微光，改动默认组合后右侧优雅呈现「Reset」微重置按钮。
   布局：采用 px-4 pb-4 flex flex-wrap items-center justify-between gap-2；芯片组采用 flex flex-wrap items-center gap-2。
   动效：140ms 触感描边微亮、状态点亮与 0.97 按压回弹。
5. **实时 Dry-Run 演练预览条** — 嵌于卡片底部的凹陷终端演练区（#090D14 槽底，1px #1E2738 顶部分隔线），实时依据当前包管理器与激活参数重算脚手架清单：顶部紧凑状态行（「DRY-RUN PREVIEW」配翠绿活点、动态预估安装耗时如「~1.4s · pnpm-lock.yaml」以及可点击「Dry Run」按钮），下方展示 3 行锐利等宽终端预览（解析配置文件如 `package.json, tsconfig.json, tailwind.config.ts`、目标运行时「Node 22」或「Edge Worker」、以及零日期就绪摘要「Ready to scaffold · 4 modules」）。点击「Dry Run」即刻按序流式重放 3 行终端演练序列。
   布局：border-t border-[#1E2738] bg-[#090D14] px-4 py-3.5 font-mono text-[12px] leading-[1.6]。
   动效：点击「Dry Run」后 3 行终端预览按序流式浮现并配翠绿脉冲指示灯。
6. **右下角舞台悬浮胶囊条（data-vf-stage-chrome）** — 严格固定于视口右下角，外层固定包装容器必须携带精确的 HTML 属性 data-vf-stage-chrome。仅渲染一条极简烟熏炭黑胶囊条（高 38px，1px #1E2738 边框，bg-[#0E131D]/95 backdrop-blur-md），内含三个由 1px 细线分隔的触发器：（1）声音静音/开启图标按钮（Volume2/VolumeX 同步控制 Web Audio）；（2）「Controls」控制浮层按钮（SlidersHorizontal 图标）；（3）「Code」代码抽屉按钮（Code2 图标）。首屏默认折叠，并在卡片缩略图与悬停预览视频中通过 data-vf-stage-chrome 自动隐藏。
   布局：外层包装容器携带 data-vf-stage-chrome 并固定定位在 fixed bottom-4 right-4 z-30。
   动效：140ms 柔和悬停微亮与清晰按压缩放反馈。
7. **悬浮控制面板与可复制 TSX 代码抽屉** — 两个面板均归属 data-vf-stage-chrome 包装容器内且初始折叠隐藏。点击「Controls」在角落胶囊条正上方弹出紧凑暗色浮层，提供：（1）子命令预设（「init」「add」「upgrade」）；（2）参数组合快捷预设（「Default」「All Flags」「Minimal」）；（3）语法高光主题（「Cyan Technical」「Emerald Matrix」「Amber Phosphor」）；（4）舞台画布色板（「Terminal #080B11」「Pitch #04060A」「Slate #0E131D」）。点击「Code」从右侧滑出暗色代码抽屉，展示干净解耦、自包含、零 CDN 的 shadcn/Tailwind + React TypeScript 组件代码（CliCommandBuilder.tsx，同步当前 CLI 配置），配一键「复制 TSX」按钮与即时「已复制 TSX」反馈。
   布局：Controls 浮层采用 fixed bottom-[64px] right-4 z-40 w-[296px] max-w-[calc(100vw-24px)] rounded-[16px] border border-[#1E2738] bg-[#0E131D] p-4 shadow-[0_24px_60px_-14px_rgba(0,0,0,0.88)]。Code 抽屉采用 fixed right-0 top-0 bottom-0 z-50 w-full max-w-[560px] flex flex-col border-l border-[#1E2738] bg-[#070A10] text-[#F8FAFC]；两者均支持按 Escape 键或点击外部区域关闭。
   动效：Controls 浮层 180ms 淡入微缩放；Code 抽屉 240ms 从右侧平滑滑出。

## 素材
- icon：通过 npm 本地安装的 lucide-react（ISC 协议）提供终端、复制、演练与舞台控件图标（Terminal、Copy、Check、Play、RotateCcw、Sparkles、Volume2、VolumeX、SlidersHorizontal、Code2、X），配合自定义内联 SVG 复制火花射线。
- font：在 src/main.tsx 中通过 @fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1) 与 @fontsource/jetbrains-mono (OFL-1.1) 本地自托管加载，零外部 CDN 链接。

## 禁忌事项
- 严禁在右下角外层固定悬浮控件容器（固定于 bottom-4 right-4、距边 16px）上遗漏精确的 HTML 属性 data-vf-stage-chrome。
- 严禁在摄影棚舞台上渲染任何常驻顶部导航栏、页面大标题、营销段落、侧边栏、常驻工具栏或页脚。
- 严禁在默认 #080B11 深邃终端炭黑摄影棚画布底面铺设背景渐变、聚光灯、网格纹样或环境径向辉光，外层舞台必须保持严格均一的纯色 #080B11。
- 严禁在实时演示界面中渲染任何「VibeFather」或「Template by VibeFather」署名文本、徽章或外链——此纯净舞台独立组件直接省略 [CREDIT] 渲染。
- 严禁在 CLI 命令、Dry-Run 预览行或导出代码注释中包含任何公历年份或日期字符串。
- 严禁在虚构 CLI 包名或 Dry-Run 输出中使用真实框架、云服务商或 SaaS 商标（仅允许标准包管理器 pnpm、npm、bun、yarn）。
- 严禁在 HTML、CSS、JS 或 Code 抽屉导出的 TSX 代码字符串中包含任何外部 CDN 网址、Google Fonts 链接、第三方脚本链接或外部音频文件。
- 严禁在用户首次直接点击或键盘手势之前初始化或播放 Web Audio 音效。
- 严禁在 390x844 移动端或 1440x900 桌面端出现横向溢出，严禁通过滚动或 IntersectionObserver opacity-0 门控首屏可见性。

---
— 提示词由 VibeFather 原创 · https://vibefather.ai/t/terminal-cli-command-builder-bar · CC BY-NC 4.0（非商业用途；商业使用需 VibeFather Pro 授权） · 侵权下架申诉：https://vibefather.ai/takedown
