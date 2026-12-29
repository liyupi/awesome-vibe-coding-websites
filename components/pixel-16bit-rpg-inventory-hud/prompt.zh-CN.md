> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 像素 16-Bit RPG 背包状态面板

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色深邃暮紫画布（#130F23）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台正中呈现一枚锐利的 16-bit 像素风 RPG 英雄状态与背包 HUD 面板，配备阶梯像素边框、原创 16×16 内联像素 SVG 英雄头像、实时 ATK/DEF/LCK 属性徽章、分段式动画 HP/MP/XP 能量条、12 格可交互背包格子（内含 10 件纯代码手绘内联像素 SVG 道具：水晶之刃、余烬药水、星辰罗盘、符文之盾、魔力魔瓶、远古卷轴、寒霜匕首、庇护头盔、日曜指环、月莓馅饼，外加 2 个空槽）、点击穿戴/使用交互与上浮属性变化飘字、内嵌稀有度检视卡片，以及 Web Audio 合成的清脆 8-bit 芯片音效。静音开关、Controls 弹层与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，外层容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：独立游戏 UI 开发者、创意前端工程师与打造游戏化仪表盘、复古网页玩具及 16-bit 像素风 React 组件的设计师。
- 核心目标：在纯色深暮紫舞台上交付一枚辨识度拉满的 16-bit RPG 背包 HUD，默认打开即展示未满的 HP/MP/XP 分段槽、已穿戴传奇装备与当前选中道具的稀有度检视栏，让每一次点格选物、换装、喝药回血与 8-bit 提示音都爽快灵动。
- 整体调性：怀旧 16-bit 掌机温润质感、整数像素级锐利精度、宝石般明艳的 RPG 稀有度配色与俏皮触感反馈。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@fontsource/press-start-2p (OFL-1.1)、@fontsource/silkscreen (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/press-start-2p`（400）、`@fontsource/silkscreen`（400, 700）与 `@fontsource/jetbrains-mono`（500, 700）；严禁外部 CDN 字体链接。
  - 采用清晰模块化目录：`src/content.ts`、`src/types/rpg.ts`、`src/lib/pixelIcons.tsx`、`src/lib/chiptuneAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/PixelStatBar.tsx`、`src/components/InventorySlot.tsx`、`src/components/ItemInspector.tsx`、`src/components/PixelRpgInventoryHud.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音按钮、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便卡片缩略图与预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持纯均匀实色 `#130F23`，四周边缘严禁出现全屏星空、CRT 扫描线、暗角或触达视口边界的渐变。
  - 在 `src/lib/pixelIcons.tsx` 中基于严格 `16×16` 整数网格（`viewBox='0 0 16 16'`、`shapeRendering='crispEdges'`、纯 `<rect>` 像素块、零模糊渐变）手绘 11 枚原创像素 SVG 图标：1 枚英雄头像（带青光面甲与金羽冠的星界骑士头盔）及 10 件特色 RPG 道具：水晶之刃、余烬药水、星辰罗盘、符文之盾、魔力魔瓶、远古卷轴、寒霜匕首、庇护头盔、日曜指环、月莓馅饼。
  - 在 `src/index.css` 中通过多层整数像素 `box-shadow` 阶梯描边构建 16-bit 阶梯像素外框（严禁使用圆角模糊发光），并绘制带顶部高光像素条的分段式 HP（14 段，`#E8455A`）、MP（12 段，`#3AA6FF`）与 XP（14 段，`#F4B41B`）进度槽。
  - 预置初始英雄状态，让穿戴与消耗机制首屏即有得玩：HP 155/220、MP 82/140、XP 820/1000、Lv. 18，基础属性叠加已穿戴的水晶之刃（武器）、符文之盾（防具）与星辰罗盘（遗物）。单击格子即可选中并展示稀有度检视卡片；点击主操作按钮（或双击格子）可穿戴/卸下装备（同部位自动顶替并实时刷新 ATK/DEF/LCK），或使用堆叠药水/卷轴（回复 HP/MP、增加 XP 并在达到 1000 XP 时自动触发升级、数量递减至空），同时在状态条上方生成上浮像素属性变化飘字（如 `+45 HP`、`+14 ATK`、`升级成功!`）。
  - 在 `src/lib/chiptuneAudio.ts` 中使用纯 Web Audio API 合成地道 8-bit 芯片音效（零外部 `.mp3`/`.wav` 文件）：方波 660Hz→880Hz 选格嘀声、清脆三和弦穿戴音效、上行冒泡喝药扫频、下行卸装音与升级 5 音胜利琶音——严格在用户首次手势后初始化，并受 `data-vf-stage-chrome` 内静音按钮控制。
  - 确保 `PixelRpgInventoryHud.tsx`、`PixelStatBar.tsx`、`InventorySlot.tsx`、`ItemInspector.tsx`、`pixelIcons.tsx` 与 `chiptuneAudio.ts` 与 `StageCornerChrome` 100% 解耦，使代码抽屉一键复制导出干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构奇幻公会或游戏工坊名（默认：「星辉锻炉」）。显示在页面标题与导出 TSX 文件头的虚构复古 RPG 工坊名称。
- [HERO_NAME] — 虚构英雄角色名（默认：「莱拉·荆棘」）。显示在 16×16 英雄像素头像旁的角色名。
- [HERO_CLASS] — 英雄等级与职业头衔（默认：「LV. 18 星界骑士」）。显示于英雄名下方的简短像素职业副标题。
- [GOLD_COUNT] — 初始金币数额（默认：「1,840 G」）。显示于 HUD 顶栏右侧徽章的像素金币读数。
- [PACK_TITLE] — 背包网格标题标签（默认：「行囊 [10/12]」）。位于 12 格像素背包上方的标题标签（随道具数动态更新）。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/pixel-16bit-rpg-inventory-hud（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

## 设计规范
### 色彩
- 深邃暮紫画布 `#130F23` — 默认 100dvh 均匀纯色舞台背景
- 黑曜石板岩面板 `#1E1836` — 16-bit RPG 状态与背包 HUD 主外壳底色
- 凹陷像素槽腔 `#151029` — 内凹背包格子与能量条底槽色
- 暮紫阶梯像素边框 `#4B3F7A` — 阶梯式外沿倒角描边与结构分隔线
- 像素象牙白 `#F4F1FF` — 像素主标题、属性数值与道具名称（对比度 >14:1）
- 淡薰衣草文字 `#B3A8D6` — 道具背景小传、格子角标与辅助说明（对比度 >6.8:1）
- 绯红生命 HP `#E8455A` — 分段 HP 血条填充与余烬药水高光色
- 蔚蓝魔力 MP `#3AA6FF` — 分段 MP 蓝条填充与稀有道具边框色
- 曜金经验 XP `#F4B41B` — 分段 XP 经验条、传奇稀有度边框、已穿戴角标与选中准星
- 星界紫罗兰史诗 `#B76BFF` — 史诗稀有度徽章、符文之盾镶边与奥术点缀色
- 翠绿草药精良 `#3DE39A` — 精良道具边框、正向属性增量飘字与使用确认高光

### 字体排版
- 英雄名、像素印记与飘字数值：Press Start 2P (OFL)，字重 400
- 道具名、稀有度标签、属性数值与操作按钮：Silkscreen (OFL)，字重 400/700
- 易读道具描述与 TSX 代码抽屉：JetBrains Mono (OFL)，字重 500/700

### 布局与动效
- 间距规范：全屏 100dvh 居中弹性舞台，将一枚锐利 16-bit RPG 背包 HUD 正中呈现于充裕的 `#130F23` 暮紫留白中。桌面端面板宽 `clamp(460px, 38vw, 540px)`，阶梯像素内边距 18px–20px，4×3 背包网格间距 10px（桌面每格 ≥56px×56px，390px 手机端 ≥48px），底部集成稀有度检视栏；390×844 手机端宽 `calc(100vw - 24px)`、严格 0px 水平溢出；右下角控制胶囊固定于距边 16px（`bottom-4 right-4`）。
- 圆角规范：HUD 外壳、背包槽位、分段 HP/MP/XP 条、操作按钮与像素徽章全员严格 0px 阶梯像素角（借整数像素 `box-shadow` 构成经典阶梯缺角）；右下角控制胶囊采用 2px 微阶梯像素廓形。
- 动效：分段像素槽逐格填充：回复 HP、补充 MP 或获取 XP 时，能量块按格逐段点亮并伴随 180ms 高光闪烁。
- 动效：上浮属性变化飘字：穿戴装备或饮用药水时，上方弹出像素风数值徽章（`+45 HP`、`+18 ATK`、`LEVEL UP!`），以阶梯帧感向上飘移 28px 并在 900ms 内利落淡出。
- 动效：选中槽位准星脉冲：当前选中格子四角亮起曜金（`#F4B41B`）像素角括弧，以经典 2 步 16-bit 节奏轻柔闪烁。
- 动效：Web Audio 8-bit 芯片音效：选格、穿戴、消耗与升级均触发方波/三角波微琶音，严格由用户首次手势激活并受 `data-vf-stage-chrome` 内静音开关控制。
- 动效：减弱动态兼容：遵循 `prefers-reduced-motion: reduce`，关闭准星闪烁与飘字位移，保留即时清晰的像素状态切换。
- 视觉素材：100% 原创整数网格内联像素 SVG 插画（16×16 `crispEdges` 矩形手绘英雄头像及全部 10 件 RPG 道具）、阶梯 CSS 像素边框与分段像素槽——零外部精灵图、位图与外链 URL。

## 页面与区块
### [BRAND] — 像素 16-Bit RPG 背包状态面板 (`index.html`)
1. **纯色深邃暮紫舞台** — 全视口均匀纯色深暮紫画布（`#130F23`），零常驻导航栏、零大标题或营销段落、零侧边栏、零页脚、零 VibeFather 署名文字，正中聚焦展示唯一的 16-bit RPG 背包状态 HUD 并留足画廊呼吸感。
   布局：`min-h-[100dvh] w-full bg-[#130F23] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative`。
   动效：静止均匀纯色 `#130F23` 背景，边缘零星空、暗角或扫描线。
2. **英雄头像、核心属性与分段 HP/MP/XP 能量条** — HUD 顶部阶梯像素区：左侧镶金边框内展示 16×16 原创像素英雄头像，右侧排列「[HERO_NAME]」、「[HERO_CLASS]」、金币袋「[GOLD_COUNT]」及随装备实时演算的 ATK / DEF / LCK 三枚属性徽章；下方呈现三条等宽数字分段像素条：HP（`#E8455A`，初始 155/220）、MP（`#3AA6FF`，初始 82/140）、XP（`#F4B41B`，初始 820/1000），并叠加属性增量飘字层。
   布局：阶梯像素顶栏内含头像与身份行、三行分段能量条及三列 ATK/DEF/LCK 属性栏，以 2px `#362C5B` 像素线分隔。
   动效：分段能量条逐块填充动画 + 穿戴/消耗/升级上浮像素飘字。
3. **12 格可交互像素背包网格** — 中段 4×3 排布的 12 枚内凹像素槽位（`#151029` 底槽、按稀有度着色的内边框、36px–40px 清晰呈现 16×16 `crispEdges` SVG 道具图）。预置 10 件原创像素道具（水晶之刃[已穿戴]、余烬药水 ×3、星辰罗盘[已穿戴]、符文之盾[已穿戴]、魔力魔瓶 ×2、远古卷轴 ×2、寒霜匕首、庇护头盔、日曜指环、月莓馅饼 ×4）与 2 个留白空槽。已穿戴道具右上角带曜金 `E` 像素角标，消耗品右下角标堆叠数（`×3`）。单击选中并点亮金角准星，双击直接穿戴或使用。
   布局：`grid grid-cols-4 gap-2.5 p-4 border-b-2 border-[#362C5B]`。
   动效：选中槽位 2 步闪烁金色像素准星 + 点击 1px 阶梯下压手感。
4. **稀有度检视面板与穿戴/使用操作栏** — 集成于 HUD 底部的像素道具检视托盘（默认预选余烬药水或水晶之刃，首屏即展现饱满稀有度卡片与鲜明操作按钮）。展示放大版像素图鉴、按稀有度着色的道具名与标签（传奇 / 史诗 / 稀有 / 精良 / 普通）、凝练一行风味设定文案、属性加成标签（如 `+45 HP`、`ATK +18`）以及醒目的阶梯像素主按钮（`使用药水` / `穿戴` / `卸下`），点击立即更新数值、弹出属性飘字并播放 8-bit 芯片音效。
   布局：`p-4 bg-[#18122E] flex items-center justify-between gap-3 flex-wrap sm:flex-nowrap`。
   动效：稀有度强调色即时切换与利落阶梯像素按钮下压反馈。
5. **右下角舞台控制胶囊、设置弹层与可复制 TSX 代码抽屉（`data-vf-stage-chrome`）** — 严格固定于 `fixed bottom-4 right-4`（距边 16px），外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。默认折叠为一枚极简 16-bit 深色像素胶囊（高 38px，阶梯 `#4B3F7A` 边框，`bg-[#1E1836]/95`），含三个触发器：8-bit 音频静音/开启按钮（Volume2/VolumeX）、「Controls」（SlidersHorizontal）与「Code」（Code2）。点击「Controls」展开紧凑像素弹层，支持舞台色板切换（深暮紫 `#130F23`、地牢岩灰 `#0D131F`、酒馆余烬 `#1B1318`）、快捷演练按钮（「承受伤害 -35 HP」便于测试喝药与「重置行囊」）及音效开关；点击「Code」从右侧滑出代码抽屉，展示干净独立、一键可复制的 shadcn/Tailwind + React TypeScript 组件代码（`PixelRpgInventoryHud.tsx`）。
   布局：外层包装含 `data-vf-stage-chrome` 且 `fixed bottom-4 right-4 z-30`；Controls 弹层 `fixed bottom-[62px] right-4 w-[292px] max-w-[calc(100vw-24px)]`；Code 抽屉 `fixed inset-y-0 right-0 w-full max-w-[540px] z-50`。
   动效：150ms 像素弹层显现与 220ms 右侧代码抽屉滑入，支持 Escape 与点击外部关闭。

## 素材
- icon：在 `src/lib/pixelIcons.tsx` 中纯代码手绘 11 枚 16×16 整数网格内联像素 SVG 图标（英雄头像 + 10 件 RPG 道具），搭配 `lucide-react`（ISC 协议）提供角落控制栏工具图标（Volume2、VolumeX、SlidersHorizontal、Code2、Copy、Check、RotateCcw、X）。
- font：在 `src/main.tsx` 中通过 `@fontsource/press-start-2p`（OFL-1.1）、`@fontsource/silkscreen`（OFL-1.1）与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管字体，零外部 CDN 链接。

## 禁忌事项
- 严禁省略右下角悬浮控制栏外层 `fixed` 容器（`fixed bottom-4 right-4`）上的精确 HTML 属性 `data-vf-stage-chrome`。
- 严禁在居中 RPG HUD 之外渲染任何常驻顶部导航栏、页面标题、游戏地图、侧边栏、营销段落或页面页脚。
- 严禁在全屏 `#130F23` 舞台背景四周边缘绘制星空、CRT 扫描线或径向渐变；外围舞台画布必须严格保持均匀纯色 `#130F23`。
- 严禁在在线界面中渲染任何「VibeFather」或「Template by VibeFather」署名文字、徽章或链接——本纯净舞台独立组件不渲染 [CREDIT]。
- 严禁引用任何受版权保护的游戏 IP、真实角色名或商标化道具名称。
- 严禁在界面文案或道具背景设定中出现任何公历日期或年份。
- 严禁加载外部精灵图片、CDN 字体或外部 `.mp3`/`.wav` 音频文件；全部像素图须以内联 `crispEdges` SVG 绘制，全部 8-bit 音效由 Web Audio API 合成，Vite 须配置 `base: './'` 与 `build.sourcemap: false`。
- 严禁在用户首次点击或键盘手势之前初始化或播放 Web Audio 音频。
- 严禁在 390×844 手机端或 1440×900 桌面端出现水平溢出，严禁通过滚动或 IntersectionObserver `opacity-0` 隐藏 HUD 首屏显示。
- 严禁在 `PixelRpgInventoryHud.tsx` 或导出的一键复制 TSX 代码中导入任何演示外框组件。

---
— Prompt by VibeFather · https://vibefather.ai/t/pixel-16bit-rpg-inventory-hud · CC BY-NC 4.0（非商业用途；商用需 VibeFather Pro 授权）· 申诉移除：https://vibefather.ai/takedown
