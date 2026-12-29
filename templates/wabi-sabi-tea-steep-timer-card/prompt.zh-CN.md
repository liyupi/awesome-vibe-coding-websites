> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 侘寂陶瓷工夫茶冲泡计时卡片

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色原浆和纸画布（#F3EFE6）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚沉静温润的粗陶与水墨工夫茶冲泡计时卡片：以温润陶釉白（#FAF7F0）与细腻窑灰细线（#DDD5C7）构筑，内置 4 款精选茶类预设（煎茶 75°C、玉露 60°C、乌龙 92°C、焙茶 95°C）、交互式泡数步进器（第 1 泡 / 第 2 泡 / 第 3 泡自动按各茶性调整冲泡秒数）、一枚以窑灰炭墨（#23201D）与京都苔绿（#5C6B57）绘就的诗意手绘笔触圆形 SVG 进度环并饰以陶土红印章、克制的开始/暂停与重置按钮，以及冲泡完成时轻鸣的手势解锁 Web Audio 陶瓷颂钵余韵清音。静音开关、Controls 参数弹层（计时倍率 1x 实时 / 5x 预览、温度单位 °C/°F、墨环色调、重置）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：为冥想疗愈、精品饮品工具与克制编排界面寻找正宗侘寂风有机计时器微件的设计师、独立开发者与消费级产品团队。
- 核心目标：在纯粹的 `#F3EFE6` 原浆和纸画布中央交付一枚禅意粗陶水墨工夫茶计时器，切换茶叶与泡数、凝望手绘苔绿炭墨圆环缓缓流转并聆听陶钵清音，全程从容自然、宛若美术馆器物。
- 整体调性：日式侘寂自然残缺美、克制「间（Ma）」留白韵律、原浆手工和纸暖意与不疾不徐的粗陶工艺感。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/cormorant-garamond`（400, 500, 600）、`@fontsource/dm-sans`（400, 500, 600）与 `@fontsource/ibm-plex-mono`（400, 500）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/tea.ts`、`src/lib/ceramicAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/BrushProgressRing.tsx`、`src/components/WabiSabiTeaTimerCard.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx` 与 `src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持纯均匀实色 `#F3EFE6`，严禁出现触及视口边缘的纸纹边框、径向水渍或暗角。
  - 在 `src/content.ts` 中编写 4 款地道工夫茶预设：（1）「煎茶 Sencha」（75°C / 167°F，三泡秒数 `[45, 20, 55]`，风味注记：「蒸青松针与清甜春汤」）、（2）「玉露 Gyokuro」（60°C / 140°F，三泡秒数 `[90, 30, 75]`，风味注记：「荫培丝绒鲜韵与晨露青苔」）、（3）「乌龙 Oolong」（92°C / 198°F，三泡秒数 `[40, 50, 70]`，风味注记：「炭焙兰香与温润果核」）与（4）「焙茶 Hojicha」（95°C / 203°F，三泡秒数 `[30, 45, 60]`，风味注记：「炙烤雪松炭火与干可可壳」）。初始加载默认选中「煎茶」与「第 1 泡」。
  - 在 `src/components/BrushProgressRing.tsx` 中绘制 224px 禅意「圆相（Enso）」手绘笔触圆形 SVG 进度环：素陶浅底轨道（`#E5DEC9`）之上叠加窑灰炭墨（`#23201D`）与京都苔绿（`#5C6B57`）双层水墨笔触描边，借助严格局限于圆环内部元素的轻量 SVG `feTurbulence` + `feDisplacementMap` 滤镜呈现自然宣纸毛边质感与收笔渐细。初始暂停满时状态下展示完整的 100% 诗意笔触圆环，开屏即尽显水墨器物美学；开始计时后笔触随 `requestAnimationFrame` / 高精度计时器平滑舒缓消退。
  - 圆环正中展示沉静的 Cormorant Garamond 等宽倒计时（「00:45」）、所选茶名与水温（「煎茶 · 75°C」）、一枚微型窑烧陶土印章（「一煎 / 二煎 / 三煎」或「1ST / 2ND / 3RD」），以及倒计时归零后的温润提示语（「[COMPLETE_NOTE]」）。
  - 圆环正下方内置直观的 3 阶泡数步进器（「第 1 泡」「第 2 泡」「第 3 泡」），切换时自动同步该茶类的精确冲泡时长曲线（例如煎茶第 1 泡 45s -> 第 2 泡 20s -> 第 3 泡 55s），下方搭配克制的「开始冲泡 / 暂停」、「重置」与「听钵音」预览触发键。
  - 在 `src/lib/ceramicAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次交互手势解锁）：冲泡完成或点击试听时响起空灵温润的陶瓷颂钵清音（528Hz 基音正弦 + 1058Hz 暖调非谐泛音 + 1589Hz 轻盈余韵，18ms 柔缓木槌起振与 2.6s 悠长指数衰减）；切换茶叶或泡数时伴以极轻的干竹轻叩声（340Hz 阻尼 22ms 脉冲）。
  - 确保 `WabiSabiTeaTimerCard.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉一键导出干净独立且具备完整键盘无障碍支持的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构陶艺茶室名（默认：「桐窑茶寮」）。用于页面标题与导出 TSX 注释头的虚构粗陶茶室名。
- [CARD_TITLE] — 计时卡片主标题（默认：「工夫茶冲泡计时」）。展示在粗陶卡片左上角的克制衬线主标题。
- [VESSEL_NOTE] — 茶器投茶量注记（默认：「150 ml 急须 · 5g 干茶」）。卡片顶栏右侧的细腻等宽茶器比例标注。
- [COMPLETE_NOTE] — 冲泡完成提示语（默认：「茶汤已成，请出汤」）。倒计时归零时于水墨圆环内浮现的宁静提示文案。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/wabi-sabi-tea-steep-timer-card（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

## 设计规范
### 色彩
- 原浆和纸白 `#F3EFE6` — 默认 100dvh 均匀纯色画廊舞台画布
- 温润陶釉白 `#FAF7F0` — 居中粗陶茶计时卡片主体与角落控制胶囊
- 素陶浅凹槽 `#EFE9DC` — 茶叶预设栏底槽、未激活泡数胶囊与柔和悬停底色
- 窑灰细描边 `#DDD5C7` — 1px 有机卡片细框、轻量分割线与未激活笔触底轨
- 窑灰炭墨色 `#23201D` — Cormorant Garamond 主倒计时、卡片标题、外层水墨笔触与主播放按钮（对比度 >14:1）
- 风化石副墨 `#6B645A` — 茶香风味注记、投茶比例与未激活预设文字（对比度 >5.6:1）
- 京都苔藓绿 `#5C6B57` — 主手绘圆形 SVG 进度环水墨着色、激活茶叶指示与计时呼吸微光
- 苔雾淡釉底 `#E8ECE5` — 激活茶叶预设与计时状态胶囊背后的柔和植物浅晕
- 窑烧陶土红 `#9A5B3E` — 微型泡数印章（一煎/二煎/三煎）与完成态微暖强调
- 枯芦苇细标 `#B4A894` — 细腻环形方位微刻度与次级图标描边

### 字体排版
- 卡片标题、宁静倒计时数字与茶香风味注记：Cormorant Garamond (OFL)，字重 400/500/600
- 茶叶预设标签、开始/暂停按钮与 Controls 界面：DM Sans (OFL)，字重 400/500/600
- 冲泡水温、秒数时长、泡数步进与 TSX 代码：IBM Plex Mono (OFL)，字重 400/500

### 布局与动效
- 间距规范：全屏 100dvh 居中弹性画廊舞台，将一枚沉静粗陶茶计时卡片正中置于充裕的 `#F3EFE6` 原浆和纸留白之中。桌面端宽 `clamp(420px, 38vw, 490px)`，内边距 28px，4 列紧凑茶叶预设栏，正中 224px 手绘 SVG 进度环配 24px 充裕上下留白，3 阶泡数条与底部从容控制行（触控热区 ≥44px）；390×844 手机端宽 `calc(100vw - 24px)`、内边距 20px、0px 水平溢出；右下角控制胶囊固定于距边 16px（`bottom-4 right-4`）。
- 圆角规范：24px 有机粗陶卡片外框配 1px 窑灰细线与轻柔暖调阴影；14px 内凹茶叶托盘与泡数步进栏；10px 预设按钮；9999px 开始/暂停粗陶胶囊与右下角控制胶囊。
- 动效：手绘 SVG 进度环：随冲泡经过时间连续平滑回退 `stroke-dashoffset`，辅以细腻有机水墨边缘置换纹理。
- 动效：茶叶预设与泡数切换：不疾不徐的 260ms `cubic-bezier(0.22, 1, 0.36, 1)` 粗陶底块滑移，风味注记与时长宁静淡入淡出。
- 动效：冲泡完成呼吸涟漪：倒计时归零瞬间，一道宁静 1.4s 苔绿陶韵水波沿圆环外缘缓缓荡开一次，同步响起 Web Audio 颂钵清音。
- 动效：减弱动态兼容：遵循 `prefers-reduced-motion: reduce`，关闭水波扩散，进度环按每秒整拍沉静刷新。
- 视觉素材：100% 纯代码手绘书法感 SVG 进度环（内置局部有机墨迹滤镜）、微型陶土印章图形与 Lucide 矢量图标——零位图或外部 URL。

## 页面与区块
### [BRAND] — 侘寂陶瓷工夫茶冲泡计时卡片 (`index.html`)
1. **原浆和纸舞台** — 全视口均匀纯色原浆和纸画布（`#F3EFE6`），零常驻导航栏、零营销首屏文案、零侧边栏、零页脚、零 VibeFather 署名文字，正中呈现唯一的粗陶工夫茶计时卡片并保留充裕日式「间」留白。
   布局：`min-h-[100dvh] w-full bg-[#F3EFE6] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative`。
   动效：静止均匀纯色 `#F3EFE6` 画布，边缘零纹理或暗角。
2. **粗陶顶栏与四款茶类预设** — `#FAF7F0` 粗陶卡片顶区。顶行左侧排布 Cormorant Garamond 衬线标题「[CARD_TITLE]」，右侧配等宽注记「[VESSEL_NOTE]」；正下方为 4 列素陶选茶条：「煎茶」（75°C，默认激活）、「玉露」（60°C）、「乌龙」（92°C）与「焙茶」（95°C），每格显示茶名与水温，点选即刻切换对应冲泡时长曲线与风味注记。
   布局：`pb-4 border-b border-[#E7E0D3]`；选茶栏 `mt-4 grid grid-cols-4 gap-1.5 p-1 bg-[#EFE9DC] rounded-[14px]`。
   动效：260ms 从容苔雾底色过渡与轻柔干竹微叩音效。
3. **诗意手绘笔触圆形 SVG 进度环** — 居中 224px 禅意圆相手绘 SVG 进度环，以窑灰炭墨（`#23201D`）与京都苔绿（`#5C6B57`）叠绘于素陶浅轨（`#E5DEC9`）之上。环心排布微型陶土泡数印章（「1ST」/「2ND」/「3RD」）、大号 Cormorant Garamond 等宽倒计时（「00:45」）与茶名水温小字（「煎茶 · 75°C」），环下配一句温润斜体茶香风味注记。
   布局：`my-6 flex flex-col items-center justify-center gap-3`。
   动效：手绘笔触圆环平滑连续流转，归零时绽放一道宁静苔绿水波。
4. **泡数步进器与从容计时控制区** — 分段式 3 阶泡数步进栏（「第 1 泡 · 45s」、「第 2 泡 · 20s」、「第 3 泡 · 55s」，随所选茶类实时刷新各泡秒数）位于克制操作行上方：窑灰炭墨主按钮「开始冲泡 / 暂停」、素陶「重置」键以及一枚精致「颂钵试音」图标键，随时轻触即可聆听陶瓷颂钵清音。
   布局：`flex flex-col gap-3.5 pt-4 border-t border-[#E7E0D3]`。
   动效：200ms 轻柔按钮落位与 Web Audio 陶瓷颂钵余韵。
5. **右下角舞台控制胶囊、参数弹层与可复制 TSX 抽屉（`data-vf-stage-chrome`）** — 严格固定于 `fixed bottom-4 right-4`（距边 16px），外层 `fixed` 容器必须携带精确 HTML 属性 `data-vf-stage-chrome`。默认折叠为一枚宁静粗陶胶囊（高 38px，边框 `#DDD5C7`，`bg-[#FAF7F0]/95 backdrop-blur-md`），包含三个触发器：颂钵音效静音/开启（Volume2/VolumeX）、「Controls」（SlidersHorizontal）与「Code」（Code2）。点击「Controls」展开克制参数弹层，支持切换计时倍率（「1x 实时」与「5x 预览」）、温度单位（「°C」与「°F」）及「重置默认」；点击「Code」从右侧滑出代码抽屉，展示干净独立、一键可复制的 shadcn/Tailwind + React TypeScript 组件代码（`WabiSabiTeaTimerCard.tsx`）。
   布局：外层包装含 `data-vf-stage-chrome` 且 `fixed bottom-4 right-4 z-30`；Controls 弹层 `fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]`；Code 抽屉 `fixed inset-y-0 right-0 w-full max-w-[540px] z-50`。
   动效：200ms 宁静弹层淡入缩放与 260ms 右侧代码抽屉滑入，支持 Escape 与点击外部关闭。

## 素材
- icon：通过 npm 安装 `lucide-react`（ISC 协议）提供播放/暂停、重置、颂钵试音与角落控制栏图标（Play、Pause、RotateCcw、Bell、Leaf、Volume2、VolumeX、SlidersHorizontal、Code2、Copy、Check、X）。
- font：在 `src/main.tsx` 中通过 `@fontsource/cormorant-garamond`（OFL-1.1）、`@fontsource/dm-sans`（OFL-1.1）与 `@fontsource/ibm-plex-mono`（OFL-1.1）自托管字体，零外部 CDN 请求。

## 禁忌事项
- 严禁省略右下角悬浮控制栏外层 `fixed` 容器（`fixed bottom-4 right-4`）上的精确 HTML 属性 `data-vf-stage-chrome`。
- 严禁在居中粗陶茶计时卡片之外渲染任何常驻顶部导航栏、营销首屏文案、侧边栏或页面页脚。
- 严禁在 `#F3EFE6` 原浆和纸舞台边缘绘制全屏纸纹边框、墨渍飞白或暗角；视口外围必须严格保持均匀纯色 `#F3EFE6`。
- 严禁在在线界面中渲染任何「VibeFather」或「Template by VibeFather」署名文字、徽章或链接——本纯净舞台独立组件不渲染 [CREDIT]。
- 严禁在界面文案中显示任何公历年份（如 2024、2025、2026）或绝对日历日期。
- 严禁使用真实茶室商标、商用茶器品牌名或抄袭既有冥想应用文案。
- 严禁加载外部音频文件、CDN 字体或外部网络请求；陶瓷颂钵清音须纯由手势解锁的 Web Audio API 合成，字体本地打包，Vite 须配置 `base: './'` 与 `build.sourcemap: false`。
- 严禁在 390×844 手机端或 1440×900 桌面端出现 SVG 滤镜裁切或水平溢出。
- 严禁在 `WabiSabiTeaTimerCard.tsx` 或导出的一键复制 TSX 代码中导入任何演示外框组件。

---
— Prompt by VibeFather · https://vibefather.ai/t/wabi-sabi-tea-steep-timer-card · CC BY-NC 4.0（非商业用途；商用需 VibeFather Pro 授权）· 申诉移除：https://vibefather.ai/takedown
