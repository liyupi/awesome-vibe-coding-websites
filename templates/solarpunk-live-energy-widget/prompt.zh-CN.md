> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 太阳朋克实时清洁能源组件

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色暖阳羊皮纸画布（#F7F4EA）之上，全屏零常驻页头、零导航栏、零营销首屏文案、零侧边栏与零页脚。舞台中央呈现一枚宁静明朗的太阳朋克（Solarpunk）生态家居清洁能源遥测组件，标题为「[WIDGET_TITLE]」（「[BRAND] · [SITE_BADGE]」），以植物深翡翠绿（#15614C）与暖阳黄铜金（#D99B26）精制于植物奶油纸面（#FCFBF5）之上。核心内置动态 SVG 能量流导管弧线图，衔接三枚雕琢感节点——「光伏天棚（Solar Canopy，+4.8 kW）」、「家用储能电池（Home Battery，92% 附动态圆形翡翠电量环）」与「起居用电负荷（Living Load，1.6 kW）」；点击底部 3 枚可交互天气与时段胶囊（「High Sun」「Dappled Cloud」「Evening Dusk」），能量脉冲流速、电池状态与 SVG 流动方向即刻动态再平衡：正午晴空（High Sun）时充沛黄铜翡翠能量同时流向电池（+3.2 kW 充电中）与起居负载（1.6 kW）；林荫多云（Dappled Cloud）时光伏（+1.9 kW）平衡供给负载（1.6 kW）并涓流充入电池（+0.3 kW，84%）；暮色黄昏（Evening Dusk）时面板输出减弱（0.2 kW），SVG 能量流肉眼可见地反转方向，由储能电池（-1.9 kW 放电中，71%）直接供电至起居负载（2.1 kW）。顶栏配有醒目的植物绿减碳徽章胶囊（18.4 kg [CARBON_LABEL]），切换时段伴随轻柔手势解锁 Web Audio 有机木琴提示音。静音开关、Controls 参数弹层（脉冲速度切换、社区并网余电开关、重置正午晴空）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 打造温暖生态数据组件的清洁能源创业者、智能家居可持续应用团队、太阳朋克设计系统爱好者与前端工程师。
- 核心目标：在纯粹的 #F7F4EA 暖阳羊皮纸画布中央呈现一枚宁静乐观的太阳朋克实时能源遥测组件，让植物翡翠绿与暖阳黄铜色动态 SVG 能量流弧线在晴空、多云与暮色之间真实变换流向与储能状态。
- 整体调性：暖阳太阳朋克乐观美学、有机植物工艺质感、典藏黄铜仪表细节与清透可读的清洁能源遥测。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/fraunces`（500, 600, 700）、`@fontsource/plus-jakarta-sans`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500, 600）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/energy.ts`、`src/lib/organicAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/EnergyFlowCanvas.tsx`、`src/components/SolarpunkEnergyWidget.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx` 与 `src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台视口严格保持均匀纯色 #F7F4EA 暖阳羊皮纸，严禁绘制触及视口边缘的植物纹饰边框、外围暗角或全屏纹理叠加。
  - 在 `src/content.ts` 中定义 3 组丰富的太阳与气象实时状态：（1）默认首屏「High Sun」：`solarKw = +4.8`、`batteryPct = 92`、`batteryFlowKw = +3.2`（充电中）、`loadKw = 1.6`、`co2SavedKg = 18.4`、`selfPoweredPct = 100`、`solarToBattery = true`、`batteryToLoad = false`、`solarToLoad = true`；（2）「Dappled Cloud」：`solarKw = +1.9`、`batteryPct = 84`、`batteryFlowKw = +0.3`（平衡）、`loadKw = 1.6`、`co2SavedKg = 11.2`、`selfPoweredPct = 100`、`solarToBattery = true`、`batteryToLoad = false`、`solarToLoad = true`；（3）「Evening Dusk」：`solarKw = +0.2`、`batteryPct = 71`、`batteryFlowKw = -1.9`（放电中）、`loadKw = 2.1`、`co2SavedKg = 14.6`、`selfPoweredPct = 94`、`solarToBattery = false`、`batteryToLoad = true`、`solarToLoad = true`（微弱涓流）。同时支持点击任意一枚遥测节点，在图表正下方呈现克制的单行实时明细注记。
  - 在 `src/components/EnergyFlowCanvas.tsx` 中精绘清晰锐利的响应式 SVG 能量流图（`viewBox='0 0 560 220'`），呈有机拱形排布 3 枚植物黄铜细框徽章节点：左侧「Solar Canopy」（暖阳黄铜 #D99B26）、中央微升「Home Battery」（深植物翡翠绿 #15614C 附动态圆形电量进度环）、右侧「Living Load」（暖灰鼠尾草 #4A6B5D），以优雅三次贝塞尔导管相连并附带平滑循环的发光能量脉冲粒子（`stroke-dashoffset` 与路径光球动效），切换晴空、多云与暮色时实时变化颜色、速度与物理流向（暮色态清晰反转电池 -> 负载流向）。
  - 在卡片顶栏渲染醒目的触感减碳徽章胶囊（`bg-[#E7F3EE] border-[#B7DBCD] text-[#15614C]`），搭配叶片图标、实时等宽减碳数值（18.4 kg [CARBON_LABEL]）与「100% Clean」微标，切换气象时段时数字在 360ms 内顺滑过渡。
  - 在卡片底栏排布 3 枚交互式气象/时段胶囊（High Sun 太阳图标、Dappled Cloud 多云图标、Evening Dusk 暮星图标）：激活胶囊点亮深植物翡翠绿（#15614C）配黄铜高光描边与象牙白字（#FCFBF5），未激活胶囊落于暖沙底面（#EFEAD9）配深林墨字（#1D3A30）。
  - 在 `src/lib/organicAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次交互手势解锁）：切换气象胶囊时奏响轻柔宁静的有机木琴提示音（温润基频正弦波叠加柔和二次泛音，160ms 自然指数衰减：High Sun 为明亮 G5/B5、Dappled Cloud 为平和 E5/G5、Evening Dusk 为暖调 C5/G4），令每次气象转换皆具生态韵律。
  - 确保 `SolarpunkEnergyWidget.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉可一键复制干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构生态家居能源系统名（默认：「绿廊光庭」）。用于页面标题、眉标与导出 TSX 文件头的虚构清洁能源家居品牌名。
- [WIDGET_TITLE] — 能源组件主标题（默认：「庭院微网能量流」）。展示于能源组件左上角的温润 Fraunces 衬线标题。
- [SITE_BADGE] — 家居微网状态徽标（默认：「MICROGRID · LIVE」）。紧凑等宽运行状态标签（严禁公历年份）。
- [CARBON_LABEL] — 减碳徽章后缀文案（默认：「已减碳」）。与实时每日减碳公斤数搭配于翡翠绿胶囊内的精炼文字。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/solarpunk-live-energy-widget（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

## 设计规范
### 色彩
- 暖阳羊皮纸画布 `#F7F4EA` — 默认 100dvh 均匀纯色画廊舞台画布
- 植物奶油卡片 `#FCFBF5` — 居中有机清洁能源组件底面与角落控制胶囊
- 暖沙凹槽底面 `#EFEAD9` — 能源流图柔和内底、未激活气象胶囊与遥测底槽
- 羊皮纸细框线 `#DDD5BF` — 1px 建筑卡片边框、内图框描边与精致分隔线
- 植物深翡翠主色 `#15614C` — 家用电池电量环、激活气象胶囊填充、减碳徽标文字与翡翠导管（奶油底对比度 >7.2:1）
- 深林冠主墨 `#142923` — Fraunces 展示标题、等宽千瓦读数与节点主标签（对比度 >14:1）
- 鼠尾草苔次级色 `#4A645B` — 节点副标、未激活胶囊文案与遥测元数据（对比度 >5.8:1）
- 暖阳黄铜强调 `#D99B26` — 光伏天棚节点高亮、日光能量导管描边与动态能量光球
- 暖蜜日光晕 `#F4DFAD` — 光伏天棚徽章内部柔和日光晕填充与黄铜脉冲高光
- 薄荷林冠浅底 `#E6F3EE` — 植物减碳徽章底色与家用电池内部微光晕

### 字体排版
- 能源组件标题与太阳朋克叙事点缀：Fraunces (OFL)，字重 500/600/700
- 节点标题、气象/时段胶囊与 Controls 弹层界面：Plus Jakarta Sans (OFL)，字重 400/500/600
- 实时千瓦读数（+4.8 kW、92%、1.6 kW）、减碳量与 TSX 代码：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距规范：全屏 100dvh 居中弹性画廊舞台，将一枚宁静的太阳朋克清洁能源组件正中置于充裕 #F7F4EA 暖阳羊皮纸留白中。桌面端宽 `clamp(520px, 46vw, 620px)`，内边距 24px，顶栏排布标题与植物翡翠减碳胶囊，中段 220px 高画框承载三节点动态 SVG 能量导管图与清晰等宽千瓦指标，底栏集成 3 枚气象/时段切换胶囊；390×844 手机端宽 `calc(100vw - 24px)`，SVG 导管清晰自适应缩放、胶囊舒适换行（触控目标 ≥44px）且 0px 水平溢出；右下角控制胶囊严格固定于距边 16px（`bottom-4 right-4`）。
- 圆角规范：26px 有机奶油卡片外壳配精致羊皮纸细框；18px 嵌入式能量流图画框；9999px 全圆角减碳胶囊、气象/时段胶囊、圆形节点徽章与角落控制胶囊。
- 动效：连续 SVG 能量导管流动：暖阳黄铜（#D99B26）与植物翡翠（#15614C）光珠沿贝塞尔弧线平滑循环滑行，速率随千瓦负载动态变化，并在暮色黄昏时物理反转由电池流向负载。
- 动效：实时电池电量环与等宽数值过渡：切换晴空、多云与暮色时，圆形 SVG 电量弧（92% -> 84% -> 71%）与千瓦读数在 420ms `cubic-bezier(0.22, 1, 0.36, 1)` 内顺滑过渡。
- 动效：气象胶囊切换木琴音：200ms 植物翡翠激活底色切换，同步触发柔和手势解锁 Web Audio 有机木琴音。
- 动效：减弱动态兼容：遵循 `prefers-reduced-motion: reduce`，流动脉冲光珠静止为清晰方向箭头，实时数值与电量弧仍顺滑更新。
- 视觉素材：100% 纯代码太阳朋克植物黄铜动态 SVG 能量流导管、径向电池电量环、极简日光/叶片/家居徽章与 Lucide 矢量图标——零外部图片、音频文件或 CDN 请求。

## 页面与区块
### [BRAND] — 太阳朋克实时清洁能源组件 (`index.html`)
1. **暖阳羊皮纸纯净舞台** — 全视口均匀纯色暖阳羊皮纸画布（#F7F4EA），零常驻导航栏、零营销首屏文案、零侧边栏、零页脚、零 VibeFather 署名文字，正中呈现太阳朋克实时清洁能源组件并保留宁静留白。
   布局：`min-h-[100dvh] w-full bg-[#F7F4EA] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative`。
   动效：静止均匀纯色 #F7F4EA 暖阳羊皮纸背景，边缘零纸纹装饰。
2. **植物遥测顶栏与减碳胶囊** — `#FCFBF5` 有机奶油组件上部区域，左侧排布「[BRAND] · [SITE_BADGE]」与 Fraunces 衬线主标「[WIDGET_TITLE]」，右侧展示醒目的植物翡翠减碳胶囊（18.4 kg [CARBON_LABEL]，附叶片图标与「100% Clean」微标）。
   布局：`flex flex-wrap items-center justify-between gap-3 pb-4 border-b border-[#E8E1CE]`。
   动效：切换气象时平滑更新等宽减碳数值与胶囊微光色调。
3. **动态 SVG 能量流导管示意图** — 嵌于暖阳浅沙画框（#F3EFE2，边框 #E3DBC5）的核心能量流可视化：三枚雕琢感能源徽章由植物翡翠（#15614C）与暖阳黄铜（#D99B26）贝塞尔弧线串联，持续流淌发光能量脉冲——左侧「Solar Canopy（+4.8 kW）」、中央微升「Home Battery（92% · +3.2 kW 充电中）」配动态环形电量表、右侧「Living Load（1.6 kW）」。点击任意节点即可在图底展开单行精炼遥测注记；切至「Evening Dusk」时能量脉冲清晰反转，由电池直接流向起居负载。
   布局：`my-4 rounded-[18px] bg-[#F3EFE2] border border-[#E3DBC5] px-3 py-4 sm:px-5 sm:py-5 overflow-hidden`。
   动效：60fps 持续 SVG 能量光珠流动、昼夜充放电物理方向反转及 420ms 电量环平滑扫动。
4. **交互式气象与时段切换胶囊** — 卡片底部触控条，提供 3 枚可选生态气象胶囊——「High Sun」（默认激活）、「Dappled Cloud」与「Evening Dusk」，旁配安静的实时净余电徽标（「净盈余 +3.2 kW」/「供需平衡」/「储能供电」）。
   布局：`mt-4 flex flex-wrap items-center justify-between gap-2.5 pt-3.5 border-t border-[#E8E1CE]`。
   动效：200ms 植物翡翠激活态平滑过渡，配轻柔手势解锁 Web Audio 有机木琴音。
5. **右下角舞台控制胶囊、参数弹层与可复制 TSX 抽屉（`data-vf-stage-chrome`）** — 严格固定于 `fixed bottom-4 right-4`（距边 16px），外层 `fixed` 容器必须携带精确 HTML 属性 `data-vf-stage-chrome`。默认折叠为一枚奶油羊皮纸极简悬浮胶囊（高 38px，边框 #DDD5BF，`bg-[#FCFBF5]/95 backdrop-blur-md`），包含音频静音/开启（Volume2/VolumeX）、「Controls」（SlidersHorizontal）与「Code」（Code2）三个触发器。点击「Controls」展开生态参数弹层，支持调节「脉冲流速」（舒缓 / 灵动）、开关「社区微网余电共享」或一键「重置至正午晴空」；点击「Code」从右侧滑出代码抽屉，提供干净独立、一键可复制的 shadcn/Tailwind + React TypeScript 组件代码（`SolarpunkEnergyWidget.tsx`）。
   布局：外层包装含 `data-vf-stage-chrome` 且 `fixed bottom-4 right-4 z-30`；Controls 弹层 `fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]`；Code 抽屉 `fixed inset-y-0 right-0 w-full max-w-[540px] z-50`。
   动效：180ms 弹层缩放淡入与 240ms 代码抽屉滑出，支持 Escape 与点击外部关闭。

## 素材
- icon：通过 npm 安装 `lucide-react`（ISC 协议）提供光伏、储能、负载、气象胶囊、减碳叶片、静音与角落控制栏图标（Sun、CloudSun、MoonStar、Leaf、BatteryCharging、Home、Zap、RotateCcw、Volume2、VolumeX、SlidersHorizontal、Code2、Copy、Check、X）。
- font：在 `src/main.tsx` 中通过 `@fontsource/fraunces`（OFL-1.1）、`@fontsource/plus-jakarta-sans`（OFL-1.1）与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管字体，零外部字体请求。

## 禁忌事项
- 严禁省略右下角悬浮控制栏外层 `fixed` 容器（`fixed bottom-4 right-4`）上的精确 HTML 属性 `data-vf-stage-chrome`。
- 严禁在居中太阳朋克实时清洁能源组件之外渲染任何常驻顶部导航栏、智能家居侧边栏、营销首屏文案或页面页脚。
- 严禁在 #F7F4EA 画布边缘绘制触边植物框饰或暗角阴影；外层 100dvh 舞台画布必须严格保持均匀纯色 #F7F4EA。
- 严禁在在线界面中渲染任何「VibeFather」或「Template by VibeFather」署名文字、徽章或链接——本纯净舞台独立组件不渲染 [CREDIT]。
- 严禁在遥测组件任意位置显示公历年份（如 2024、2025、2026）或绝对日历日期。
- 严禁提及真实光伏或储能硬件商标（如 Tesla、Powerwall、Enphase、Sunrun、Nest）。
- 严禁加载外部音频文件、图片、CDN 字体或外部网络请求；须严格通过手势解锁 Web Audio API 合成柔和有机木琴提示音，Vite 须配置 `base: './'` 与 `build.sourcemap: false`。
- 严禁在 390×844 手机端或 1440×900 桌面端出现 SVG 文字裁切或水平溢出。
- 严禁在 `SolarpunkEnergyWidget.tsx` 或导出的一键复制 TSX 代码中导入任何演示外框组件。

---
— Prompt by VibeFather · https://vibefather.ai/t/solarpunk-live-energy-widget · CC BY-NC 4.0（非商业用途；商用需 VibeFather Pro 授权）· 申诉移除：https://vibefather.ai/takedown
