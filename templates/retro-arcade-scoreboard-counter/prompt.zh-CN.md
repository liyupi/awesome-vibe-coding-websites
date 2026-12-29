> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 复古街机高分计分板计数器

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色暮光街机画布（#110E1F）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚锐利阶梯像素风复古街机高分与实时连击计分板小组件，内置发光七段琥珀金（`#FBBF24`）与电青色（`#22D3EE`）平滑滚动数字、实时连击倍率能量槽、三枚厚实触感街机实体按键（「SCORE +250」「COMBO ×4」「BONUS」，按下即触发利落阶梯像素火花迸射与漂浮加分像素标签）、默认指向「[DEFAULT_INITIALS]」的交互式 3 字母街机玩家代号选择器（每格支持上下箭头循环切换 A–Z）、随分数攀升实时动态重排并高亮超越名次的前三名虚构排行榜，以及地道的手势解锁 8-bit 芯片音乐 Web Audio 音效。静音开关、Controls 参数弹层（屏幕扫描线微纹开关、像素火花开关、重置高分）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮控制栏内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 打造趣味像素风计分器、游戏化微件与 8-bit 芯片音效交互的创意开发者、独立游戏制作人与产品设计师。
- 核心目标：在纯粹的 `#110E1F` 暮光舞台中央呈现一枚令人会心一笑的阶梯像素复古街机计分板，让猛击 `SCORE +250`、`COMBO ×4` 与 `BONUS` 即刻引爆发光琥珀/青色数字滚动、像素火花、前三名榜单实时反超、自定义 3 字母代号与纯正 8-bit 芯片音效。
- 整体调性：利落阶梯像素街机怀旧、电光琥珀与青色暮光对比、机械按键厚实回弹与灵动 8-bit 工艺。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/silkscreen (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)、@fontsource/inter (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/silkscreen`（400, 700）、`@fontsource/jetbrains-mono`（400, 600, 700）与 `@fontsource/inter`（400, 500, 600）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/arcade.ts`、`src/lib/chiptuneAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/SegmentedScoreDisplay.tsx`、`src/components/PixelSparkLayer.tsx`、`src/components/InitialsSelector.tsx`、`src/components/RetroArcadeScoreboard.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制栏外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 关键要求：外层 100dvh 舞台视口严格保持均匀纯色 `#110E1F`，严禁全屏扫描线、环境光晕外溢或暗角边缘！所有细腻 CRT 扫描线微纹必须严格裁切于凹嵌计分屏框体内部（`overflow-hidden`）。
  - 打造纯正阶梯像素几何质感：2px 像素阶梯硬边、硬质立体底部偏移阴影（`shadow-[0_4px_0_#...]`），按下 3 枚街机按键时物理下陷（`translate-y-[3px] shadow-[0_1px_0_#...]`），杜绝模糊软渐变 SaaS 风格。
  - 在 `src/components/SegmentedScoreDisplay.tsx` 中构建锐利 6 位发光七段 SVG/CSS 街机数字计分器（初始分数设为 `004250`，首屏即显鲜活饱满），采用发光琥珀金（`#FBBF24` 配局部克制辉光），旁侧搭配发光电青色（`#22D3EE`）实时连击徽章（`x1` -> `x4` -> `x8`）与分段充能条；每次得分变动通过 `requestAnimationFrame` 在约 340ms 内顺滑向上滚动数字（`prefers-reduced-motion` 下即时更新）。
  - 精准连接 3 枚厚实触感街机按键：(1)「SCORE +250」（琥珀金按键：累加 `250 * combo` 分，触发琥珀/青色像素火花与浮升 `+250` / `+1000` 像素标签）、(2)「COMBO ×4」（电青色按键：将倍率拉升至 `×4`，连按可在 `×4` / `×8` 间切换，点亮青色连击能量条并播放上行芯片琶音）、(3)「BONUS」（霓虹珊瑚红按键：奖励 `+1,500` 关卡加分，伴随多色阶梯像素火花迸射与 8-bit 金币凯旋音效）。
  - 在 `src/components/PixelSparkLayer.tsx` 中构建轻量局部 SVG/Canvas 阶梯像素火花浮层，严格限制在计分屏幕内（`pointer-events-none overflow-hidden`）：每次击键释放 14–20 颗锐利 4px×4px 方形像素火花（琥珀 `#FBBF24`、电青 `#22D3EE`、珊瑚红 `#F43F5E`）沿离散像素轨迹迸发（在 `prefers-reduced-motion` 下干净停用）。
  - 内置交互式 3 字母街机代号选择器，默认指向「[DEFAULT_INITIALS]」（`V`、`F`、`R`），每个字母块上下配置像素尖角箭头循环切换 A–Z（支持键盘聚焦），紧邻凹嵌式前三名虚构排行榜条（`1ST  KAI  012400`、`2ND  ZED  008600`、`3RD  VFR  004250`——分数越过 `008600` 与 `012400` 时即时重排并点亮闪烁像素「NEW HI!」徽章）。
  - 在 `src/lib/chiptuneAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次交互手势解锁）：合成地道 8-bit 方波/三角波街机音效——点击「SCORE +250」触发轻快双音吃币声（B5 -> E6 方波），点击「COMBO ×4」触发上行四音充能琶音（C5-E5-G5-C6），点击「BONUS」触发六音闪耀加分凯旋曲，切换字母触发清脆 8-bit 菜单滴声（660Hz 24ms 方波），反超榜单对手时触发庆祝升榜和弦。
  - 确保 `RetroArcadeScoreboard.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉可一键复制干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构复古游戏工作室名（默认：「像素锻造社」）。用于页面标题、机台眉标与导出 TSX 文件头的虚构街机工作室名。
- [CABINET_TITLE] — 计分板顶部横幅标题（默认：「ARCADE HI-SCORE」）。渲染于计分板顶框的大写阶梯像素主标。
- [DEFAULT_INITIALS] — 默认 3 字母玩家代号（默认：「V F R」）。街机代号选择器初始选中的 3 位空格分隔大写字母。
- [STAGE_BADGE] — 像素关卡徽章（默认：「STAGE 01」）。展示于顶框右侧的紧凑关卡标识（严禁公历年份）。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/retro-arcade-scoreboard-counter（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

## 设计规范
### 色彩
- 暮光街机深空 `#110E1F` — 默认 100dvh 均匀纯色画廊舞台画布
- 机台外框暗梅 `#1B1633` — 阶梯像素计分板机台外壳与角落控制栏底面
- CRT 深邃屏底 `#0C0918` — 凹嵌数字视窗与前三名排行榜内槽底色
- 像素钢蓝硬边 `#3A3166` — 2px 阶梯像素外框描边与内部分隔硬线
- 街机琥珀数字 `#FBBF24` — 主发光七段数字、榜首皇冠位与 `SCORE +250` 按键帽
- 电青连击高亮 `#22D3EE` — 连击倍率读数（x4）、当前玩家排行高亮与 `COMBO x4` 按键帽
- 霓虹珊瑚奖励 `#F43F5E` — `BONUS` 触感按键、像素迸射火花点缀与 `NEW HI` 警示徽章
- 荧光乳白主墨 `#F8FAFC` — 高对比像素标签、排行榜玩家代号与按键字样（对比度 >14:1）
- 柔薰衣草次墨 `#9B92C4` — 关卡次级标、名次序号与未激活代号切换箭头（对比度 >6:1）

### 字体排版
- 机台横幅标题、按键字样、代号字母块与名次标签：Silkscreen (OFL)，字重 400/700
- 排行榜分数、连击遥测读数与导出 TSX 代码：JetBrains Mono (OFL)，字重 400/600/700
- Controls 弹层说明与代码抽屉界面：Inter (OFL)，字重 400/500/600

### 布局与动效
- 间距规范：全屏 100dvh 居中弹性画廊舞台，将一枚阶梯像素复古街机计分板正中置于充裕 `#110E1F` 暮光留白中。桌面端卡片宽 `clamp(500px, 46vw, 600px)`，外框内边距 22px，居中呈现醒目凹嵌 6 位琥珀/青色视窗、3 列触感街机按键排（`SCORE +250`、`COMBO ×4`、`BONUS`，按键高 ≥48px）及均衡底部分栏（左侧 3 字母代号选择器 + 右侧前三名排行榜条）；390×844 手机端宽 `calc(100vw - 24px)`，代号与榜单优雅上下排布且 0px 水平溢出；右下角控制栏严格固定于距边 16px（`bottom-4 right-4`）。
- 圆角规范：利落阶梯像素 2px–4px 硬朗街机转角，涵盖机台外壳（4px）、凹嵌数字视窗（2px）、实体立体按键（4px 配 4px 实色底部挤出阴影）、代号块（2px）与角落控制栏（4px）。
- 动效：滚动七段数字：得分增长通过 `requestAnimationFrame` 在 340ms 内平滑向上滚动并逐段点亮 LED 发光段。
- 动效：实体街机按键下压：按下 `SCORE +250`、`COMBO ×4` 或 `BONUS` 时，立体键帽在 70ms 内下沉 3px 并在松开时利落回弹。
- 动效：阶梯像素火花迸射：每次加分在计分视窗内裁切释放 14–20 颗 4px 方形像素火花与上浮 `+points` 像素飘字。
- 动效：榜单实时反超：分数突破对手阈值时立刻重排前三名榜单条并闪烁清脆电青色「NEW HI」高亮徽章。
- 动效：减弱动态兼容：遵循 `prefers-reduced-motion: reduce`，火花暂停、扫描线静止、分数直接刷新无滚动帧。
- 视觉素材：100% 纯代码自定义 7 段 SVG 数字、阶梯像素火花粒子、限定于视窗内的 CSS CRT 微扫描线与 Lucide 图标——零外部精灵图、音频文件或 CDN 字体。

## 页面与区块
### [BRAND] — 复古街机高分计分板计数器 (`index.html`)
1. **暮光街机画廊舞台** — 全视口均匀纯色暮光街机画布（`#110E1F`），零常驻导航栏、零营销首屏文案、零侧边栏、零页脚、零 VibeFather 署名文字，正中聚焦呈现复古街机高分计分板计数器并保留充裕暗色留白。
   布局：`min-h-[100dvh] w-full bg-[#110E1F] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative`。
   动效：静止均匀纯色 `#110E1F` 暮光背景，边缘绝无扫描线或光晕外泄。
2. **像素机台顶栏与发光七段数字视窗** — `#1B1633` 机台顶框展示「[CABINET_TITLE]」、「[STAGE_BADGE]」与实时闪烁「1UP」状态点。正下方为凹嵌 `#0C0918` CRT 视窗，容纳 6 位发光琥珀七段数字（初始 `004250`）、电青色连击倍率徽章（`COMBO ×1` / `×4` / `×8`）配分段充能条、内部细腻扫描线及局部阶梯像素火花浮层。
   布局：`flex flex-col gap-3.5`。
   动效：340ms 滚动七段数字爬升、局部 4px 方形像素火花迸射与浮升加分像素标。
3. **触感街机实体按键排（SCORE +250 / COMBO ×4 / BONUS）** — 横跨 3 列的厚实阶梯像素街机操作键：琥珀「SCORE +250」、电青「COMBO ×4」与霓虹珊瑚「BONUS」。每键配清晰像素字样、4px 实色机械底部厚度、实体下压行程与即时 8-bit 芯片 Web Audio 合成音效。
   布局：`grid grid-cols-3 gap-2.5 sm:gap-3 my-4`。
   动效：70ms 键帽物理下压（`translateY +3px`），同步触发方波芯片琶音与得分爆发。
4. **三字母街机代号选择器与前三名排行榜条** — 底部分栏将交互式 3 格街机代号选择器（初始「[DEFAULT_INITIALS]」，每格配上下像素箭头循环 A–Z 并发菜单滴声）与凹嵌前三名虚构排行榜条（`1ST KAI 012400`、`2ND ZED 008600`、`3RD VFR 004250`）并置，实时同步玩家代号并在超越对手时以电青高亮动态重排。
   布局：`grid grid-cols-1 sm:grid-cols-[auto_1fr] gap-3.5 pt-4 border-t-2 border-[#3A3166] items-stretch`。
   动效：字母块利落切字与反超对手时的榜单实时高亮脉冲。
5. **右下角舞台控制栏、参数弹层与可复制 TSX 抽屉（`data-vf-stage-chrome`）** — 严格固定于 `fixed bottom-4 right-4`（距边 16px），外层 `fixed` 容器必须携带精确 HTML 属性 `data-vf-stage-chrome`。默认折叠为一枚阶梯像素暗梅控制条（高 38px，`border-2 border-[#3A3166]`，`bg-[#1B1633]/95`），包含三个触发器：芯片音效静音/开启（Volume2/VolumeX）、「Controls」（SlidersHorizontal）与「Code」（Code2）。点击「Controls」展开像素参数弹层，支持开关「视窗扫描线」、开关「像素火花」与「重置计分板」；点击「Code」从右侧滑出代码抽屉，展示干净独立、一键可复制的 shadcn/Tailwind + React TypeScript 组件代码（`RetroArcadeScoreboard.tsx`）。
   布局：外层包装含 `data-vf-stage-chrome` 且 `fixed bottom-4 right-4 z-30`；Controls 弹层 `fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]`；Code 抽屉 `fixed inset-y-0 right-0 w-full max-w-[540px] z-50`。
   动效：160ms 利落像素弹层显现与 220ms 代码抽屉滑出，支持 Escape 与点击外部关闭。

## 素材
- icon：通过 npm 安装 `lucide-react`（ISC 协议）提供代号切换箭头、奖杯徽章、静音开关与角落控制栏图标（ChevronUp、ChevronDown、Trophy、Sparkles、Zap、RotateCcw、Volume2、VolumeX、SlidersHorizontal、Code2、Copy、Check、X）。
- font：在 `src/main.tsx` 中通过 `@fontsource/silkscreen`（OFL-1.1）、`@fontsource/jetbrains-mono`（OFL-1.1）与 `@fontsource/inter`（OFL-1.1）自托管字体，零外部字体请求。

## 禁忌事项
- 严禁省略右下角悬浮控制栏外层 `fixed` 容器（`fixed bottom-4 right-4`）上的精确 HTML 属性 `data-vf-stage-chrome`。
- 严禁在居中复古街机高分计分板计数器之外渲染任何常驻顶部导航栏、游戏门户页头、营销首屏文案、侧边栏或页面页脚。
- 严禁在 `#110E1F` 暮光画布边缘绘制覆盖全视口的扫描线、光晕外泄或暗角边框；外层视口必须严格保持均匀纯色 `#110E1F`，扫描线与火花严格裁切于计分视窗内部。
- 严禁在在线界面中渲染任何「VibeFather」或「Template by VibeFather」署名文字、徽章或链接——本纯净舞台独立组件不渲染 [CREDIT]。
- 严禁在计分板任意位置显示公历年份（如 1984、2024、2025、2026）或日期。
- 严禁提及真实注册商标的街机游戏名、主机品牌或受版权保护的复古角色（前三名代号须 100% 原创虚构）。
- 严禁加载外部音频文件、精灵图、CDN 字体或外部网络请求；须严格通过手势解锁 Web Audio API 合成 8-bit 芯片音效，本地打包字体，Vite 须配置 `base: './'` 与 `build.sourcemap: false`。
- 严禁在 390×844 手机端或 1440×900 桌面端出现水平溢出或按键文案裁切。
- 严禁在 `RetroArcadeScoreboard.tsx` 或导出的一键复制 TSX 代码中导入任何演示外框组件。

---
— Prompt by VibeFather · https://vibefather.ai/t/retro-arcade-scoreboard-counter · CC BY-NC 4.0（非商业用途；商用需 VibeFather Pro 授权）· 申诉移除：https://vibefather.ai/takedown
