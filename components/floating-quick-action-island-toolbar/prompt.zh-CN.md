> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 悬浮快捷操作灵动岛工具栏

严格按照以下规范构建此页面。将所有 [VARIABLES] 替换为你的业务内容，其余设计、布局、色彩与动效细节保持不变。

## 简介
为 [BRAND] 打造的博物馆级独立可形变悬浮快捷操作岛工具栏，居中呈现于纯净统一的日光磨砂工作室舞台（`#F5F5F7`）之上。默认直接以标志性展开活跃状态呈现——将半透明磨砂玻璃指令胶囊与一体化上下文参数托盘、键盘快捷键帽、弹簧悬停提示气泡及磁性按压段落感融为一体，并在点击或触发快捷键时平滑形变为紧凑的实时状态胶囊。右下角内置带 `data-vf-stage-chrome` 属性的极简悬浮工具胶囊，提供音效开关、紧凑/展开演示切换、明暗玻璃主题预览以及可一键复制的 React / Tailwind TSX 代码抽屉。

- 目标受众：为现代 Web 应用打造触感悬浮工具栏与形变状态岛的设计工程师、画布工具开发者及前端工程师。
- 核心目标：呈现物理弹簧形变工艺、高光日光磨砂玻璃质感、真实键盘快捷键响应、390px 移动端清爽适配以及可直接嵌入的 React TSX 代码。
- 视觉语气：清透、明亮、具触感且自然流畅——将日光光学玻璃质感与精密仪器段落手感融为一体。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、framer-motion (MIT)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保静态构建可在任意相对路径下便携部署。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 样式：`@fontsource/space-grotesk/500.css`、`@fontsource/space-grotesk/600.css`、`@fontsource/space-grotesk/700.css`、`@fontsource/inter/400.css`、`@fontsource/inter/500.css`、`@fontsource/inter/600.css`、`@fontsource/jetbrains-mono/400.css`、`@fontsource/jetbrains-mono/500.css`。
  - 在 `tailwind.config.js` 中配置 `fontFamily` 令牌：`display -> ['Space Grotesk', 'system-ui', 'sans-serif']`、`sans -> ['Inter', 'system-ui', 'sans-serif']`、`mono -> ['JetBrains Mono', 'monospace']`。
  - 将所有默认标签、工具指令、键盘快捷键、上下文托盘控件与状态遥测统一维护于 `src/content.ts`。
  - 编写纯 Web Audio API 合成的 `src/sound.ts`（细腻清脆的按键咔嗒声、柔和的玻璃形变微风声与轻快完成提示音；默认静音，仅在用户手势开启后发声）。
  - 在根节点使用 Framer Motion `MotionConfig reducedMotion='user'` 包裹，当系统开启 `prefers-reduced-motion` 时优雅降级弹簧位移。

## 变量
- [BRAND] — 工作区或工具名称（默认值：「光棱画布」）。显示于悬浮岛元信息与 TSX 代码抽屉中的虚构工作区名。
- [ACTIVE_MODE] — 默认选中状态胶囊（默认值：「已选中 3 个图层」）。展示于悬浮岛顶栏与紧凑状态胶囊中的当前选择读数。
- [PRIMARY_ACTION] — 主操作胶囊按钮文案（默认值：「分享快照」）。悬浮岛右侧高亮光学钴蓝胶囊按钮的文案。
- [STATUS_LABEL] — 实时同步状态文字（默认值：「已自动保存」）。展示于紧凑胶囊与托盘顶部的轻量同步指示文案。
- [CREDIT] — 保留底部轻量的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/floating-quick-action-island-toolbar（默认保留；删除此行即可移除）

以下「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按同等篇幅、语气与结构重写全部标题、说明与标签；布局、配色、字体与动效保持不变。
请将所有文案、资源路径与链接集中存放于单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续替换内容而无需改动组件代码。

## 设计规范
### 配色
- 日光工作室 `#F5F5F7` — 围绕居中悬浮岛的纯色零干扰工作室画布背景
- 磨砂珠白 `#FFFFFF` — 半透明磨砂玻璃悬浮岛胶囊与上下文托盘表面（84%-92% 不透明度配背景模糊与高光内描边）
- 浅雾微槽 `#E8ECF3` — 悬停工具胶囊底色、微凹快捷键帽表面及精致分段轨道
- 深岩墨色 `#141821` — 主工具标签、激活图标、键帽字符及高对比度标题
- 冷钢灰 `#5A6478` — 次级元信息、快捷键徽章、未激活图标描边与缩放读数
- 光学钴蓝 `#2563EB` — 当前激活工具指示块、主操作按钮填充及清晰键盘焦点环
- 冰川青 `#0891B2` — 实时呼吸脉冲圆点、网格吸附激活徽章及玻璃底部微弱棱镜光泽
- 翡翠就绪绿 `#059669` — 行内指令执行确认胶囊与同步遥测指示圆点
- 高光细边 `#D6DCE8` — 分隔磨砂玻璃表面与日光工作室画布的 1px 精致外描边
- 午夜玻璃舞台 `#0F1218` — 仅通过右下角预览工具胶囊切换的可选深色磨砂舞台背景

### 字体排版
- 悬浮岛状态与分区标题：Space Grotesk (OFL)，字重 500/600/700
- 工具标签、提示气泡与控件：Inter (OFL)，字重 400/500/600
- 快捷键帽、数值与代码：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距规范：工作室视口桌面端内边距 24px、移动端 16px；居中悬浮岛组合桌面端最大宽度 660px（平滑折叠为 264px 紧凑状态胶囊），390px 移动端最大宽度 358px，上下文托盘与主玻璃胶囊之间保持 10px 间距。
- 圆角规范：主悬浮工具栏与紧凑状态胶囊 9999px 全圆角，停靠上下文托盘 22px 柔和方圆角，内部动作按钮 12px，等宽快捷键帽 6px，角落代码抽屉 16px。
- 动效：紧凑态与展开态之间采用 Framer Motion 共享布局弹簧（stiffness: 420, damping: 32, mass: 0.85），使宽度、高度与圆角如同一块流体玻璃般连贯形变。
- 动效：悬停任意工具栏动作时，在胶囊上方 10px 处弹出弹簧悬浮提示气泡（`y: 6 -> 0`、`opacity: 0 -> 1`、`stiffness: 500`、`damping: 30`），展示完整指令名与快捷键帽。
- 动效：每个动作按钮按下时呈现磁性按压段落感（`scale: 0.94`，80ms），并通过共享 `layoutId` 平滑滑动光学钴蓝激活高亮胶囊。
- 动效：触发任意快捷操作或主操作按钮时，上下文条内平滑呈现持续 1800ms 的翡翠绿行内反馈徽章（如「已水平等距分布 · 16px 间距」「快照链接已复制」）。
- 动效：真实键盘快捷键（V、C、A、I、S 切换工具；Space 或 Escape 在展开态与紧凑态间切换）触发完全一致的按压段落感与状态更新。
- 图像与图标：纯代码绘制的日光磨砂玻璃工艺，包含多层柔和环境阴影、顶部 1px 白色高光边缘、严格位于胶囊背后的微弱钴蓝/冰川青径向微光（四周舞台严格保持统一 `#F5F5F7`）及 Lucide 矢量图标，零外部图片或视频资源。

## 页面与区块
### [BRAND] — 悬浮快捷操作灵动岛 (`index.html`)
1. **纯色日光工作室舞台** — 占满全视口的统一日光工作室（`#F5F5F7`）背景，零顶部导航栏、零营销文案、零伪手机或显示器边框、零页面页脚，仅承载居中的可形变悬浮快捷操作岛组件与右下角极简工具胶囊。
   布局：`min-h-screen w-full flex items-center justify-center bg-[#F5F5F7] px-4 py-8 transition-colors duration-300`（点击右下角工具胶囊开启暗色玻璃预览时平滑过渡至 `#0F1218`）。
   动效：加载时呈现利落的弹簧落位动画；全部控件首屏立即可见且可交互。
2. **展开态上下文快捷参数托盘** — 悬浮岛处于展开态（默认高辨识度状态）时，严丝合缝地停靠在主操作胶囊正上方 10px 处。根据当前激活工具动态呈现单行精密参数条：例如默认激活「对齐」或「选择」工具时，左侧显示带冰川青实时圆点的 [ACTIVE_MODE]，中间提供快捷对齐触感芯片（「左对齐」「居中」「等距分布」）与网格吸附开关胶囊，右侧配备可交互缩放步进器（`75% / 100% / 125%`）；切换至「批注」「检查」或「图层」时，托盘内容平滑交叉淡入对应工具控件（如快捷批注色点、实时令牌/间距读数胶囊或透明度段落滑杆）。每次触发操作均在托盘内弹出实时翡翠绿确认微胶囊（如「已等距分布」）。
   布局：居中磨砂玻璃托盘（`w-full max-w-[600px] rounded-[22px] bg-white/86 backdrop-blur-xl border border-[#D6DCE8] px-4 py-3 shadow-[0_14px_36px_-14px_rgba(20,24,33,0.14)]`）；在 390px 移动端规整折行为两行紧凑控件，零横向溢出。
   动效：通过 Framer Motion `AnimatePresence` 实现高度与纵向缩放弹簧（stiffness: 440, damping: 32），如从主悬浮岛中生长与折叠收回。
3. **可形变主悬浮快捷操作岛胶囊** — 标志性的居中磨砂玻璃主胶囊。默认展开态下：左侧为带冰川青脉动圆点的折叠切换手柄与工作区标签（[BRAND] · [STATUS_LABEL]）；中间为 5 项核心触感工具触发器——「选择」(V)、「对齐」(A，默认激活并呈现光学钴蓝高亮与展开提示徽章)、「批注」(C)、「检查」(I) 与「图层」(L)，每项均配备清晰图标、桌面端等宽快捷键帽、弹簧悬停提示气泡与磁性按压段落感；右侧为光学钴蓝 [PRIMARY_ACTION] 主胶囊按钮，点击后即刻形变为对勾确认反馈。点击折叠手柄（或按 Space 键）可将整个胶囊平滑形变为紧凑状态胶囊（宽度约 `264px`），仅保留脉动实时圆点、[ACTIVE_MODE]、[STATUS_LABEL] 与「展开」快捷键芯片（`Space`）；点击紧凑胶囊任意区域即可弹性回弹为完整工具栏。
   布局：桌面端为单行横向全圆角胶囊（`max-w-[660px] rounded-full p-2 flex items-center gap-1.5 bg-white/88 backdrop-blur-2xl border border-[#D6DCE8] shadow-[0_2px_6px_rgba(20,24,33,0.05),0_20px_48px_-14px_rgba(20,24,33,0.16)]`）。移动端（`<640px`）自动适配为圆润的双层 `rounded-[26px]` 胶囊（`w-full max-w-[358px]`），将 5 枚 44px 触控图标按钮均匀排列于 5 列操作条，下方紧贴精简状态与 [PRIMARY_ACTION] 按钮行，零文字截断、零横向滚动。
   动效：紧凑胶囊与展开工具栏之间的共享布局弹簧形变、滑动激活工具指示块、悬停/聚焦弹簧提示气泡及指针按下微缩放段落感。
4. **极简角落舞台工具条与可复制 TSX 代码抽屉** — 固定于右下角（`fixed bottom-4 right-4 z-40`）的轻量悬浮控制胶囊，最外层容器必须携带 `data-vf-stage-chrome` 属性，使自动化缩略图与悬停视频仅呈现纯净的悬浮岛本体。内置：（1）紧凑/展开态快捷切换按钮，（2）Web Audio 触感音效静音/开启开关，（3）日光 / 午夜磨砂玻璃主题切换，（4）「复制 TSX」抽屉按钮，点击打开清晰代码面板，展示可独立复用的 React + TypeScript + Tailwind `<FloatingActionIsland />` 源码并支持一键复制反馈。
   布局：紧凑磨砂胶囊（`rounded-full px-2 py-1.5 bg-white/90 backdrop-blur-md border border-[#D6DCE8] shadow-md flex items-center gap-1`）；代码抽屉最大宽度 `640px` 并配备一键复制确认态。
   动效：代码抽屉采用 200ms 透明度与缩放弹簧展开，按钮悬停呈精致柔和底色。

## 素材
- icon：安装 `lucide-react` (ISC) 提供全部清晰矢量图标（MousePointer2、AlignHorizontalSpaceAround、MessageSquarePlus、ScanSearch、Layers、Sparkles、Share2、Check、Minimize2、Maximize2、Magnet、ZoomIn、ZoomOut、Volume2、VolumeX、Sun、Moon、Code2、Copy、X）。
- font：通过 `@fontsource` npm 包本地自托管 Space Grotesk (OFL)、Inter (OFL) 与 JetBrains Mono (OFL)，完整打包至 `dist/`。

## 禁忌事项
- 严禁在工作室画布上添加顶部导航栏、营销主标题、说明段落、侧边栏、伪设备外框或页面页脚——画布背景始终保持纯粹统一的 `#F5F5F7`。
- 严禁遗漏右下角悬浮控制胶囊最外层固定容器上的 `data-vf-stage-chrome` 属性。
- 严禁在文案、快捷键或代码中提及任何真实设计软件、操作系统、硬件厂商或商用软件品牌名称。
- 严禁绘制具有高辨识度的商用硬件专利外观轮廓（如手机挖孔刘海或特定桌面系统程序坞）。
- 严禁在界面或代码中出现任何公历日期、时间戳或年份数字。
- 严禁加载外部字体、CDN、统计脚本或外部音视频/图片链接。
- 严禁在 390x844 移动端视口产生横向溢出或标签截断。
- 严禁在 `dist/` 中输出 source map（保持 `build.sourcemap: false`），严禁包含任何后端 API 调用。

---
— 提示词由 VibeFather 原创提供 · https://vibefather.ai/t/floating-quick-action-island-toolbar · 采用 CC BY-NC 4.0 协议（非商用；商业使用需 VibeFather Pro 授权）· 下架申诉：https://vibefather.ai/takedown
