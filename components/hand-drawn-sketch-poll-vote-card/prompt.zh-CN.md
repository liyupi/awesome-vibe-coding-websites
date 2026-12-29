> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 手绘速写社区投票卡片

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色暖奶油手账纸画布（#FAF7F0）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚带有有机手绘 SVG 墨线边框的社区投票微件，围绕「[POLL_QUESTION]」提供 4 个虚构创意手作工具选项。点击任意选项即可触发手绘斜向马克笔/交叉排线 SVG 进度条抖动填充动画、流畅滚动计数的得票百分比、伴随细小星芒笔触的手绘庆祝对勾涂鸦，以及基于用户手势触发的轻柔毡尖笔沙沙摩擦 Web Audio 音效。支持随时改选投票或点击重置清空投票状态。静音开关、纸张/笔触 Controls 弹层与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，外层容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 打造温润手绘交互微件的独立创作者、Newsletter 作者、创意社区与前端设计师。
- 核心目标：在纯暖奶油舞台中央呈现一枚充满人情味与手账触感的手绘投票卡，默认打开即展现生动的斜向排线马克笔投票条与手绘对勾涂鸦，邀请访客随手改投、看数字滚动、听毡尖笔沙沙声或一键重置重新投票。
- 整体调性：温暖、手作感、地道速写本氛围、亲切且富有趣味——宛如黑色档案针管笔墨线与粉彩马克笔落在厚实奶油棉纸之上。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@fontsource/caveat (OFL-1.1)、@fontsource/patrick-hand (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/caveat`（600, 700）、`@fontsource/patrick-hand`（400）与 `@fontsource/jetbrains-mono`（500, 600）；严禁外部 CDN 字体链接。
  - 采用清晰模块化目录：`src/content.ts`、`src/types/poll.ts`、`src/lib/sketchPaths.ts`、`src/lib/penAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/SketchBorderSvg.tsx`、`src/components/SketchCheckDoodle.tsx`、`src/components/SketchPollOption.tsx`、`src/components/SketchPollVoteCard.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便卡片缩略图与预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持纯均匀实色 `#FAF7F0`，严禁在视口外围边缘铺设全屏横格线、纸张装订边或底纹。
  - 在 `src/components/SketchBorderSvg.tsx` 中用确定性轻抖双笔三次贝塞尔曲线路径（2px 主墨线 `#231F20` + 偏移 0.32 透明度 1px 淡速写辅线）绘制卡片外框与每个选项的手绘 SVG 墨线框，并配合 `vectorEffect='non-scaling-stroke'` 保证各尺寸清晰锐利。
  - 在 `src/content.ts` 中预置 4 个虚构创意手作工具选项、逼真基础票数与专属马克笔色彩：1）「[OPTION_ONE]」（「弹簧曲线画板」，橘粉马克笔 `#F2845C`，148 票）、2）「SVG 抖动半调工坊」（鼠尾草绿马克笔 `#72B896`，112 票）、3）「触感 Web Audio 拟音盒」（蜂蜜黄马克笔 `#F2C14E`，89 票）、4）「手写贴纸生成器」（柔雾长春花紫 `#8E9BE0`，53 票）。默认以高辨识度已投票态（选中选项 1）打开，首屏立现斜向排线马克笔进度条、百分比读数与手绘对勾涂鸦；点击其他任意选项即时改投（新项 +1、旧项 -1），触发新一轮排线填充动画、`requestAnimationFrame` 百分比滚动计数、对勾描边绘出与毡尖笔摩擦音效；点击「[RESET_LABEL]」清空当前投票回归清爽未投速写状态。
  - 在每个选项内借助按实时百分比裁切的内联 SVG 实现手绘斜向马克笔/交叉排线填充条，结合轻抖粉彩底涂与斜向交叉排线笔触（支持在 Controls 中切换「交叉排线」与「宽头荧光笔」两种笔触），并在 `src/components/SketchCheckDoodle.tsx` 中通过 `stroke-dashoffset` 绘出庆祝手绘对勾与 3 道细小放射星芒笔触。
  - 在 `src/lib/penAudio.ts` 中使用纯 Web Audio API 合成轻柔且需用户手势激活的毡尖笔摩擦音效（零外部音频文件）：投票/改投时触发 110ms 逼真毡尖马克笔涂色沙沙声（1.4 kHz–2.8 kHz 带通滤波白噪配合双笔韵律包络）、对勾落笔触发 22ms 干脆笔尖轻点、点击重置触发 65ms 柔和橡皮擦拂过声——严格受 `data-vf-stage-chrome` 内静音开关控制。
  - 确保 `SketchPollVoteCard.tsx` 及其 SVG/音频模块与 `StageCornerChrome` 100% 解耦，使代码抽屉一键复制导出干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构创意社区名称（默认：「回形针手作社」）。用于页面标题与导出 TSX 文件头的虚构创作者社区名。
- [POLL_BADGE] — 手写顶栏印章（默认：「社区投票」）。位于投票标题上方的简短分类印记。
- [POLL_QUESTION] — 社区投票问题（默认：「下一款手作工具我们该先发哪一个？」）。展示于投票卡片核心位置的手绘大标题问题。
- [OPTION_ONE] — 首个虚构投票选项（默认：「弹簧曲线画板」）。第一项创意工具候选名称。
- [RESET_LABEL] — 重置投票操作文字（默认：「重置投票」）。位于卡片底部的紧凑操作链接，方便访客清空投票重新体验。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/hand-drawn-sketch-poll-vote-card（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

## 设计规范
### 色彩
- 暖奶油手账画布 `#FAF7F0` — 默认 100dvh 均匀纯色舞台背景
- 棉纸奶油卡面 `#FFFDF8` — 温润档案速写本投票卡片底色
- 档案针管笔墨黑 `#231F20` — 手绘 SVG 墨线边框、主问题标题、选项文案与手绘对勾（对比度 >15:1）
- 暖铅笔石墨灰 `#6B6258` — 辅助提示、总票数与轻盈手账注释（对比度 >5.5:1）
- 柔和纸张投影 `#E5DEC9` — 卡片下方手工错位暖纸阴影
- 橘粉马克笔 `#F2845C` — 选项 1 斜向交叉排线马克笔填充与星芒点缀色
- 鼠尾草绿马克笔 `#72B896` — 选项 2 斜向交叉排线马克笔填充色
- 蜂蜜黄荧光笔 `#F2C14E` — 选项 3 马克笔填充与顶栏印章手绘高亮底划线
- 柔雾长春花紫 `#8E9BE0` — 选项 4 斜向交叉排线马克笔填充色
- 牛皮纸饰面 `#F0E7D5` — Controls 弹层内可选的复古暖牛皮纸舞台画布饰面
- 黑板粉笔墨黑 `#1C1E22` — Controls 弹层内可选的深色黑板手绘舞台饰面

### 字体排版
- 手绘投票问题主标题与庆祝点缀：Caveat (OFL)，字重 600/700
- 投票选项标签、引导提示与友好手绘按钮：Patrick Hand (OFL)，字重 400
- 等宽百分比数字、票数统计与 TSX 代码抽屉：JetBrains Mono (OFL)，字重 500/600

### 布局与动效
- 间距规范：全屏 100dvh 居中弹性舞台，将一枚有机手绘 SVG 投票卡正中呈现于充裕的 `#FAF7F0` 暖奶油留白之中。桌面端卡片宽 `clamp(430px, 36vw, 500px)`，内边距 24px–28px，4 行宽敞选项（每行高 ≥54px）间距 12px，底部配手绘分隔统计栏；390×844 手机端宽 `calc(100vw - 28px)`、内边距 20px、严格 0px 水平溢出；右下角控制胶囊固定于距边 16px（`bottom-4 right-4`）。
- 圆角规范：有机手绘 SVG 贝塞尔轮廓（卡片外框约 14px–18px 不规则手账圆角，投票选项框约 10px–12px 手绘圆角）；右下角控制胶囊采用 9999px 手绘椭圆廓形；Controls 弹层为 14px 手绘墨线框。
- 动效：手绘斜向马克笔/交叉排线填充动画：点击任意选项，其 SVG 裁切斜向排线进度条以 420ms `cubic-bezier(0.22, 1, 0.36, 1)` 舒展填充并伴随细腻笔触绘出。
- 动效：流畅百分比滚动计数：每次投票、改投或重置时，总票数与各选项占比通过 `requestAnimationFrame` 与 `tabular-nums` 在 360ms 内平滑计数过渡。
- 动效：庆祝手绘对勾涂鸦：选中选项旁以 SVG `stroke-dashoffset` 在 280ms 内生动绘出墨线对勾与 3 道小星芒。
- 动效：手绘选项悬停轻抬：悬停任一选项时，手绘框轻盈上浮 -1.5px 并略微加深暖墨阴影。
- 动效：手势激活毡尖笔摩擦音效：投票/改投触发柔和合成马克笔涂色沙沙声，重置触发橡皮擦轻拂声，由 `data-vf-stage-chrome` 内静音按钮控制。
- 动效：减弱动态兼容：遵循 `prefers-reduced-motion: reduce`，排线填充、对勾涂鸦与百分比在 100ms 内利落切换，无晃动。
- 视觉素材：100% 纯代码绘制的有机手绘 SVG 墨线框、斜向交叉排线马克笔底纹、庆祝对勾涂鸦与角标小星星——零外部纸张贴图、位图与外链 URL。

## 页面与区块
### [BRAND] — 手绘速写社区投票卡片 (`index.html`)
1. **纯色暖奶油手账舞台** — 全视口均匀纯色暖奶油手账画布（`#FAF7F0`），零常驻导航栏、零大标题或营销文案、零侧边栏、零页脚、零 VibeFather 署名文字，正中聚焦展示唯一的手绘速写投票卡片并保留充裕画廊留白。
   布局：`min-h-[100dvh] w-full bg-[#FAF7F0] flex items-center justify-center p-4 sm:p-8 overflow-x-hidden relative`。
   动效：静止均匀纯色 `#FAF7F0` 画布，边缘零全屏横格线或纸张底纹。
2. **有机 SVG 墨线框与投票顶栏** — 位于轻抖手绘 SVG 墨线边框 `#FFFDF8` 卡纸面板顶部（下衬暖纸错位阴影 `#E5DEC9`，右上角点缀一枚小小手绘星芒涂鸦）。呈现带蜂蜜黄（`#F2C14E`）手绘高亮底划线的「[POLL_BADGE]」、大号生动 Caveat 手写投票问题「[POLL_QUESTION]」以及一行友好提示（「点击任意选项即可投票或改选」）。
   布局：`px-6 pt-6 pb-4 flex flex-col gap-1.5 relative`。
   动效：首屏自带温润手绘墨韵质感，零延迟呈现。
3. **4 项交互交叉排线马克笔投票选项** — 纵向排布的 4 枚手绘 SVG 边框选项按钮：「[OPTION_ONE]」（橘粉 `#F2845C`，初始已投 148 票）、「SVG 抖动半调工坊」（鼠尾草绿 `#72B896`，112 票）、「触感 Web Audio 拟音盒」（蜂蜜黄 `#F2C14E`，89 票）与「手写贴纸生成器」（柔雾紫 `#8E9BE0`，53 票）。每项内置按实时比例缩放的内联 SVG 斜向马克笔/交叉排线填充条、亲切 Patrick Hand 选项文字、当前胜选/已选项旁的动态手绘对勾与小星芒涂鸦，以及右对齐 JetBrains Mono 等宽占比与票数（「37% · 148」）。点击其他项即时改投，触发排线动画、百分比计数滚动、新对勾绘出与柔和毡尖笔摩擦音效。
   布局：`px-6 py-2 flex flex-col gap-3`；每个选项按钮 `min-h-[56px] relative overflow-hidden flex items-center justify-between px-4 py-3`。
   动效：420ms 斜向马克笔/排线扫入、360ms 百分比计数滚动、280ms 手绘对勾描边与毡尖笔摩擦音效。
4. **手绘页脚票数统计与重置投票栏** — 以一条手绘虚线/轻抖横线 SVG 隔开的卡片底栏。左侧以等宽 JetBrains Mono 实时显示总票数（「共 402 票」或重置后的「401 票 · 选出你的一项」）；右侧提供手绘下划线风格的「[RESET_LABEL]」按钮（配 RotateCcw 微图标），点击伴随轻柔橡皮擦音效清空投票，方便从零重新体验投票过程。
   布局：`px-6 pt-3 pb-5 flex items-center justify-between gap-3`。
   动效：悬停笔触下划线微动与利落重置状态切换。
5. **右下角舞台控制胶囊、设置弹层与可复制 TSX 代码抽屉（`data-vf-stage-chrome`）** — 严格固定于 `fixed bottom-4 right-4`（距边 16px），外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。默认折叠为一枚极简手绘墨线奶油胶囊（高 38px，1.5px `#231F20` 边框，`bg-[#FFFDF8]/95 shadow-[2px_2px_0px_#231F20]`），包含三个触发器：笔触音效静音/开启按钮（Volume2/VolumeX）、「Controls」（SlidersHorizontal）与「Code」（Code2）。点击「Controls」展开暖色手绘弹层，提供舞台纸张饰面（暖奶油 `#FAF7F0`、牛皮纸 `#F0E7D5`、黑板 `#1C1E22`）、马克笔笔触模式（斜向交叉排线 / 宽头荧光笔）与「重置投票」按钮；点击「Code」从右侧滑出代码抽屉，展示干净独立、一键可复制的 shadcn/Tailwind + React TypeScript 组件代码（`SketchPollVoteCard.tsx`）。
   布局：外层包装含 `data-vf-stage-chrome` 且 `fixed bottom-4 right-4 z-30`；Controls 弹层 `fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]`；Code 抽屉 `fixed inset-y-0 right-0 w-full max-w-[540px] z-50`。
   动效：180ms 速写本弹层弹出与 240ms 右侧代码抽屉滑入，支持 Escape 与点击外部关闭。

## 素材
- icon：纯代码手绘有机内联 SVG 墨线框、斜向交叉排线马克笔底纹、手绘对勾与星芒笔触，搭配 `lucide-react`（ISC 协议）提供角落控制栏工具图标（Volume2、VolumeX、SlidersHorizontal、Code2、Copy、Check、RotateCcw、X）。
- font：在 `src/main.tsx` 中通过 `@fontsource/caveat`（OFL-1.1）、`@fontsource/patrick-hand`（OFL-1.1）与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管字体，零外部 CDN 链接。

## 禁忌事项
- 严禁省略右下角悬浮控制栏外层 `fixed` 容器（`fixed bottom-4 right-4`）上的精确 HTML 属性 `data-vf-stage-chrome`。
- 严禁在居中手绘投票卡之外渲染任何常驻顶部导航栏、页面大标题、营销段落、多投票面板、侧边栏或页面页脚。
- 严禁在全屏 `#FAF7F0` 舞台背景四周绘制横格笔记本线条、点阵或触达视口边界的纸张贴图；外围舞台画布必须严格保持均匀纯色 `#FAF7F0`。
- 严禁在在线界面中渲染任何「VibeFather」或「Template by VibeFather」署名文字、徽章或链接——本纯净舞台独立组件不渲染 [CREDIT]。
- 严禁在投票选项或文案中出现任何真实设计工具或软件商标名称。
- 严禁在界面文案中出现任何公历日期、投票截止日或年份。
- 严禁加载外部纸张位图、CDN 字体或外部音频文件；全部墨线边框与马克笔排线须由内联 SVG 绘制，毡尖笔摩擦音效由 Web Audio API 合成，Vite 须配置 `base: './'` 与 `build.sourcemap: false`。
- 严禁在用户首次点击或键盘手势之前初始化或播放 Web Audio 音频。
- 严禁在 390×844 手机端或 1440×900 桌面端出现水平溢出，严禁通过滚动或 IntersectionObserver `opacity-0` 隐藏投票卡首屏显示。
- 严禁在 `SketchPollVoteCard.tsx` 或导出的一键复制 TSX 代码中导入任何演示外框组件。

---
— Prompt by VibeFather · https://vibefather.ai/t/hand-drawn-sketch-poll-vote-card · CC BY-NC 4.0（非商业用途；商用需 VibeFather Pro 授权）· 申诉移除：https://vibefather.ai/takedown
