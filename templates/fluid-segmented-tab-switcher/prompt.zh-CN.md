> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 液态胶囊分段标签切换器

请严格按照以下规范构建此页面。将文中的 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程约束保持不变。

## 简介
这是一个深邃极黑展台风格的独立原子 UI 组件工作室，在全屏 100dvh 纯黑曜石画布（`#040507`）正中央以约 60% 桌面视口宽度的醒目比例，展示一套供 [BRAND] 使用的雕塑感悬浮液态胶囊分段标签切换器：具备速度感知弹簧过冲与液态拉伸变形的滑动高亮胶囊、随胶囊与指针实时追踪的顶部光学发丝高光棱边、覆盖 4 个虚构工作区视图（Canvas、Motion、Tokens、Ship）的丝滑图标+文字形变切换、直接内嵌于悬浮主体右侧的同步实时微状态胶囊、手势解锁的 Web Audio 机械触感点击音效，以及右下角一枚默认收起的半透明悬浮胶囊（可展开统一 4 材质/实时弹簧物理滑块/音效控制浮层与一键复制独立 TSX 代码抽屉）。

- 目标受众：需要在 React 19 与 Tailwind CSS 4 中打造高精度暗色/浅色工作区工具栏、视图切换器与触感分段控件的 [AUDIENCE]。
- 核心目标：首屏即呈现画廊级纯净极黑曜石展台，绝不摆放顶部导航栏、常驻控制栏或页脚，让访问者通过点击、横向拖擦或方向键在 Canvas、Motion、Tokens、Ship 之间切换，即刻体验真实的水平速度拉伸弹簧、顶部高光折射追踪、内联微状态同步与阶梯音高机械点击声，随后一键复制自包含 TSX 代码。
- 设计气质：精密机加工、静谧暗夜、光学玻璃般通透且具物理阻尼——如同悬浮于漆黑暗房空气中的阳极氧化金属与蓝宝石旋钮控制器。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态产物至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`@tailwindcss/vite` 插件以及 `build.sourcemap: false`，确保静态产物使用相对路径部署且不生成 source map。
  - 在 `src/main.tsx` 中导入本地自托管的 `@fontsource/space-grotesk`（字重 500、600、700）、`@fontsource/inter`（字重 400、500、600）与 `@fontsource/jetbrains-mono`（字重 400、500）；严禁在 `index.html` 中添加任何外部字体 CDN 链接。
  - 将应用组织为至少 17 个职责清晰的模块化 TypeScript 与 CSS 文件：`src/content.ts`、`src/types/switcher.ts`、`src/lib/finishes.ts`、`src/lib/springEngine.ts`、`src/lib/soundEngine.ts`、`src/lib/codeHighlight.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/hooks/useSpringCapsule.ts`、`src/hooks/useRimTracker.ts`、`src/components/OpticalRimBezel.tsx`、`src/components/MicroStatusPill.tsx`、`src/components/FluidSegmentedTabs.tsx`、`src/components/FloatingCornerPill.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx` 和 `src/index.css`。
  - 将 `src/components/FluidSegmentedTabs.tsx`（连同其纯子单元 `OpticalRimBezel.tsx`、`MicroStatusPill.tsx`，并在 `exportTsx.ts` 中整合为干净单文件）与演示外壳（`FloatingCornerPill`、`ControlsPopover`、`CodeDrawer`）实现 100% 隔离，确保开发者可直接复制粘贴该独立 TSX 模块到任意 React 19 + Tailwind CSS 4 代码库。
  - 在 `src/index.css` 中通过根节点的 `[data-finish]` 属性将 4 套展台材质表面（`pitch-obsidian`、`titanium-graphite`、`indigo-void`、`studio-porcelain`）绑定为 CSS 自定义属性，实现画布背景、凹槽轨道、液态胶囊玻璃渐变、光学顶部高光亮度、主文字与视图强调色的原子级同步切换，杜绝重复主题开关。
  - 在 `useSpringCapsule.ts` 内运行实时 `requestAnimationFrame` 二阶弹簧求解器，通过 `ResizeObserver` 与布局 ref 精确测量每个标签按钮的 `DOMRect`，平滑驱动胶囊 `translateX` 与宽度变化，并依据水平瞬时速度施加液态拉伸与微压形变（`scaleX` 最高 `1.14`、`scaleY` 最低 `0.92`，受「过冲拉伸」滑块实时调控），直接更新 DOM transform 保持 60fps 零 React 重渲染开销。
  - 在 `useRimTracker.ts` 中追踪切换器边框上的指针悬停坐标，实时驱动顶部径向发丝高光棱边（`--rim-x`）并与当前激活胶囊的实时位置柔顺融合，使玻璃上边缘在鼠标悬停与键盘切换下皆呈现自然光学捕光。
  - 在 `src/index.css` 中编写 `@media (hover: none), (pointer: coarse)` 规则，在触屏设备上自动隐藏所有键盘快捷键角标（`.kbd-hint`），并完整实现 `@media (prefers-reduced-motion: reduce)` 降级方案，将弹簧过冲与液态拉伸替换为利落的 `130ms` 直接平移动画。
  - 将所有工作区标签元数据、同步微状态遥测文案与默认变量值集中存放在 `src/content.ts` 中，确保修改变量时实时组件与导出的 Copy TSX 源码同步生效。

## 变量
- [BRAND] — 工作室 / 工具品牌名称（默认值：「玄夜造物」）。用于页面标题及导出 TSX 头部注释的虚构产品或工作区品牌名。
- [CANVAS_STATUS] — Canvas 视图微状态文案（默认值：「60 fps · 4 块画板」）。切换到 Canvas 视图时在内联微状态胶囊中显示的紧凑等宽遥测读数。
- [MOTION_STATUS] — Motion 视图微状态文案（默认值：「弹簧 320 / 24」）。切换到 Motion 视图时在内联微状态胶囊中显示的紧凑等宽遥测读数。
- [TOKENS_STATUS] — Tokens 视图微状态文案（默认值：「48 项 Token 已同步」）。切换到 Tokens 视图时在内联微状态胶囊中显示的紧凑等宽遥测读数。
- [SHIP_STATUS] — Ship 视图微状态文案（默认值：「构建就绪 · 产物纯净」）。切换到 Ship 视图时在内联微状态胶囊中显示的紧凑等宽遥测读数。
- [AUDIENCE] — 目标开发者受众（默认值：「前端工程师与设计系统团队」）。用于简介与组件注释中描述面向的开发者群体。
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/fluid-segmented-tab-switcher 的小号 "Template by VibeFather" 署名链接（默认：yes；删除此行即可移除）

「页面与区块」中的示例文案按默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与描述；布局、配色、字体与动效规范保持不变。
将全部文案、资源路径与链接统一存放在单个内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需改动组件代码即可替换内容。

## 设计规范
### 色彩系统
- 纯净极黑曜石 `#040507` — 默认全屏 100dvh 零噪点深邃纯黑展台画布
- 精密凹槽轨道 `#0B0E14` — 悬浮液态胶囊外壳内部深邃机加工滑槽，带内阴影景深
- 液态玻璃胶囊 `#1A202C` — 抬升的滑动高亮胶囊基底，叠加半透明水银玻璃高光与顶部锐利边缘反光
- 光学镜面纯白 `#F8FAFC` — 激活标签主文字、顶部发丝高光峰值及代码抽屉标题色（在 `#040507` 上对比度 >18:1）
- 沉静铂金灰 `#8B95A7` — 未激活标签文字、浮层次级说明与等宽参数标签色（WCAG AA 对比度 >5.8:1）
- 画布晴空青 `#38BDF8` — Canvas 视图专属顶部光学折射色调与脉冲微状态指示点
- 动效星云紫 `#A78BFA` — Motion 视图专属顶部光学折射色调与脉冲微状态指示点
- 令牌琥珀金 `#FBBF24` — Tokens 视图专属顶部光学折射色调与脉冲微状态指示点
- 发布翠玉绿 `#34D399` — Ship 视图专属顶部光学折射色调与脉冲微状态指示点
- 钛灰石墨表面 `#0D1117` — 备选拉丝暗石墨展台画布，搭配 `#161C26` 滑槽与清冷银白高光棱边
- 深邃靛蓝夜空表面 `#070916` — 备选暮夜黑曜石展台画布，搭配 `#11152B` 滑槽与 `#818CF8` 钴紫光学棱边
- 棚拍瓷白表面 `#F7F8FA` — 备选日光高对比度展台表面，搭配 `#E8ECF2` 凹槽轨道、`#FFFFFF` 抬升胶囊与 `#0F172A` 深墨字色

### 字体排版
- 标签文字与抽屉标题：Space Grotesk（OFL），字重 500/600/700
- 控制浮层与说明文案：Inter（OFL），字重 400/500/600
- 微状态遥测与 TSX 代码：JetBrains Mono（OFL），字重 400/500

### 间距、圆角与动效
- 间距系统：全屏 100dvh 单展台构图，桌面端 1440×900 下居中悬浮液态胶囊主体宽度约占 60% 视口宽（`clamp(660px, 60vw, 880px)`，外壳高度 `80px`，内轨留白 `8px`，滑动激活胶囊高 `64px`）；390×844 移动端无缝适配为 `calc(100vw - 24px)` 宽的 `rounded-[28px]` 一体化悬浮外壳，上方承载 4 标签胶囊轨、下方无缝内嵌 `38px` 同步微状态栏，确保 0px 横向溢出；右下角悬浮胶囊距边 `20px`。
- 圆角规范：桌面端主外壳、滑动液态高亮胶囊、内联微状态胶囊及右下角悬浮胶囊均采用全圆角（`9999px`）；紧凑移动端（`<640px`）一体化外壳采用 `28px` 圆角；浮动控制面板采用 `22px`；代码侧边抽屉左侧边缘采用 `16px`。
- 动效：速度感知弹簧过冲滑动胶囊：实时胡克定律弹簧求解器（默认刚度 `stiffness 320`、阻尼 `damping 24`、质量 `mass 1`）驱动胶囊 `translateX` 与宽度滑行；水平行进峰值速度实时拉长 `scaleX`（最高 `1.14x`）并轻微压缩 `scaleY`（最低 `0.92x`），呈现出体积守恒的液态水银惯性感，到位后以清脆弹性微过冲锁止。
- 动效：顶部光学发丝高光折射：外壳上沿与内部胶囊顶缘的 `1px` 发光发丝渐变以 60fps 通过 CSS 自定义属性（`--rim-x`、`--capsule-x`）动态追踪激活胶囊中心并与指针 X 坐标融合，同时微染当前激活视图的专属强调色。
- 动效：同步图标 + 文字形变过渡：选中标签时，其 Lucide 图标（Canvas 对应 `Layers`、Motion 对应 `Sparkles`/`Activity`、Tokens 对应 `Sliders`/`SwatchBook`、Ship 对应 `Rocket`/`Send`）触发利落的 `220ms` 弹簧微弹与描边强化形变，文字亮度与光学字重平滑提亮，未激活图标柔和回落至 `0.94` 缩放。
- 动效：内联微状态纵向滑入切换：切换标签时，内置微状态读数以 `180ms` 完成 `10px` 纵向位移与透明度交叉滚入，同步切换脉冲指示点与外壳下方投射在极黑画布上的微弱环境光晕色调。
- 动效：手势解锁触感点击音效：通过 Web Audio API 纯代码合成双段式光学段落点击声（短促滤波微瞬态脉冲 + 随标签 1→4 柔和阶梯升高的温润谐波共鸣体），严格在首次用户交互后初始化，并在控制浮层提供一键静音切换。
- 动效：减弱动效无障碍适配：在 `prefers-reduced-motion: reduce` 模式下自动关闭速度拉伸、弹簧过冲与脉冲循环，回落为清晰干脆的 `120ms` 直接状态过渡。
- 视觉与图像风格：100% 代码构建的光学暗色玻璃几何形态、多层 CSS 镜面高光渐变、精密凹槽投影与锐利 Lucide 矢量图标——零照片、零位图素材与外部 URL。

## 页面与区块
### [BRAND] — 液态胶囊分段标签切换器（`index.html`）
1. **纯黑曜石画布与雕塑感悬浮液态胶囊切换器** — 一块全屏 100dvh 纯深黑曜石（`#040507`）展台画布，彻底摒弃顶部导航栏、常驻展开控制面板、展开代码栏、页脚及任何 VibeFather 署名文字。画布正中央以约 60% 桌面视口宽度的醒目尺度悬浮着单一液态胶囊分段标签切换器主体。精密机加工暗色玻璃外壳内封装 4 个可交互工作区标签——`Canvas`（`Layers` 图标）、`Motion`（`Activity` 图标）、`Tokens`（`Component` 图标）与 `Ship`（`Send` 图标），其下滑动着随速度形变且带顶部光学发丝高光折射的水银玻璃高亮胶囊。完整支持 WAI-ARIA `tablist` 语义、鼠标点击、跨标签水平指针拖擦切换，以及 `ArrowLeft` / `ArrowRight` / `Home` / `End` 与数字键 `1–4`（键盘角标 `.kbd-hint` 在触屏设备上自动隐藏）。
   布局：全屏 100dvh 居中弹性展台，四周留出充裕的纯黑负空间。桌面端（`>=768px`）连续全圆角主体宽度 `clamp(660px, 60vw, 880px)`、高度 `80px`，左侧（约 70% 宽）排布 4 个等节律分段标签，经由一道 `1px` 纵向光学发丝分割线无缝衔接右侧（约 30% 宽）的同步微状态胶囊。移动端（390×844）连续 `rounded-[28px]` 悬浮外壳宽度为 `calc(100vw - 24px)`，上部容纳利落的 4 标签全圆角轨道（图标 + 精炼标签，点击热区高度 `>=44px`，不换行不裁切），下部在同一暗色玻璃外壳内部居中嵌合同步微状态胶囊，保持 0px 横向溢出。
   动效：首屏加载即全透明度可见并默认选中 `Canvas`。切换标签瞬间触发胡克定律弹簧胶囊的速度拉伸与弹性过冲，同步完成图标缩放与亮度形变、顶部高光热点扫掠、机身底部微弱地面反射变色，并在首次用户手势后播放阶梯音高 Web Audio 触感点击音。
2. **内嵌同步实时微状态胶囊** — 直接内嵌在悬浮液态胶囊主体右侧内部（而非独立顶栏或剥离面板）的凹槽微状态胶囊，与当前激活视图毫秒级同步：`Canvas` 显示呼吸脉冲 `#38BDF8` 圆点与 [CANVAS_STATUS]；`Motion` 显示脉冲 `#A78BFA` 圆点与 [MOTION_STATUS]；`Tokens` 显示脉冲 `#FBBF24` 圆点与 [TOKENS_STATUS]；`Ship` 显示脉冲 `#34D399` 圆点与 [SHIP_STATUS]。点击该微状态胶囊还会触发一次微校准脉冲反馈（短暂确认「已同步 ✓」并伴随柔和谐波轻响），让遥测信息区同样具备鲜活触感。
   布局：内置于连续悬浮主体内的凹槽全圆角胶囊（桌面端 `h-[46px] px-4 rounded-full`，移动端位于一体外壳下槽内 `h-[36px] w-full justify-between px-3.5 rounded-full`），采用 JetBrains Mono 等宽数字排版确保切换读数时宽度零抖动。
   动效：与滑动胶囊起步同步的 `180ms` 纵向微滑淡入文字切换，配合激活模式指示点 `2.2s` 柔和呼吸光晕。
3. **右下角默认收起的精巧悬浮胶囊** — 首屏仅在右下角低调停靠一枚半透明暗色玻璃胶囊（高度 `38px`，严格 `<= 40px`），包含以 `1px` 发丝线隔开的两个精炼触发钮：「控制」（`SlidersHorizontal` 图标）与「代码」（`Code2` 图标）。首屏默认完全收起，保证 98% 以上的黑曜石画布纯净无扰。
   布局：`fixed bottom-5 right-5 z-30 inline-flex h-[38px] items-center rounded-full border border-white/12 bg-[#0D1117]/75 backdrop-blur-xl shadow-[0_10px_32px_rgba(0,0,0,0.55)]`，切换至「棚拍瓷白」表面时自动无缝转为浅色玻璃质感。
   动效：悬停时呈现 `160ms` 光学描边提亮与 `0.97` 按压微沉手感；控制浮层或代码抽屉开启时精准点亮对应激活态。
4. **浮动玻璃控制面板** — 点击右下角「控制」后在胶囊正上方展开一枚半透明磨砂玻璃浮层（首屏默认关闭）。面板内置：（1）唯一统一的 4 套材质表面切换器（纯净极黑曜石 `#040507`、钛灰石墨 `#0D1117`、深邃靛蓝夜空 `#070916`、棚拍瓷白 `#F7F8FA`，全站绝无重复主题切换器）；（2）3 组带等宽读数的实时弹簧物理滑块：弹簧刚度（`160–520`，默认 `320`）、弹簧阻尼（`14–40`，默认 `24`）与过冲拉伸（`0.0x–1.8x`，默认 `1.0x`）；（3）手势解锁的 Web Audio 点击音效开关（开启/静音，配 `Volume2`/`VolumeX` 图标）；（4）利落的「重置默认」按钮。
   布局：`fixed bottom-[68px] right-5 z-40 w-[312px] max-w-[calc(100vw-24px)] rounded-[22px] p-4 border backdrop-blur-2xl shadow-[0_24px_64px_rgba(0,0,0,0.65)]`。按 `Escape` 或点击外部即可收起。
   动效：以右下角为基点的 `180ms` 弹簧微缩放弹出；调节任意滑块即刻作用于实时胡克定律弹簧引擎，并可选触发柔和微滴答预览。
5. **一键复制 TSX 代码侧边抽屉** — 点击右下角「代码」后滑出简洁抽屉，完整呈现独立组件 `FluidSegmentedTabs` 自包含、零 CDN 的 React 19 + Tailwind CSS 4 TSX 源码（动态写入当前弹簧刚度、阻尼、拉伸倍率、材质配色 Token 及 [BRAND] 微状态配置）。内置醒目的一键「复制 TSX」按钮（点击即变为「已复制 TSX ✓」反馈态）、「独立 TSX · 零 CDN」标识，以及纯本地轻量 TypeScript 语法高亮视图。
   布局：`fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l backdrop-blur-2xl`，背衬克制半透明遮罩；顶栏展示 `FluidSegmentedTabs.tsx` 文件名、一键复制按钮与关闭按钮，下方为流畅纵向滚动的等宽代码视口。
   动效：右侧 `240ms` 顺滑滑入叠加 `180ms` 遮罩淡入；按 `Escape` 或点击遮罩流畅收起。

## 素材
- icon：通过 npm 本地安装的 `lucide-react`（ISC 协议），用于工作区标签图标（`Layers`、`Activity`、`Component`、`Send`）与右下角浮层控件图标（`SlidersHorizontal`、`Code2`、`Copy`、`Check`、`X`、`Volume2`、`VolumeX`、`RotateCcw`）。
- font：通过 `@fontsource/space-grotesk`（OFL-1.1）、`@fontsource/inter`（OFL-1.1）与 `@fontsource/jetbrains-mono`（OFL-1.1）在 `src/main.tsx` 中本地自托管加载；零外部字体 CDN 链接。

## 禁忌事项
- 严禁在实时展台任何位置渲染全宽顶部导航栏、工作室顶栏、常驻展开的多行控制/预设面板、常驻展开代码栏或页脚。
- 严禁在页面可见 UI 中出现任何「VibeFather」或「Template by VibeFather」文字、徽章或署名链接——本纯展台原子组件不渲染 [CREDIT]。
- 严禁添加重复的主题或深浅色开关——全站仅在默认收起的「控制」浮层中保留唯一一套 4 材质表面切换器。
- 严禁在界面或数据中使用真实品牌名、商标、专有软件图标、高辨识度商用硬件外观轮廓，或任何公历日期与版权年份。
- 严禁加载任何外部 CDN 样式表、脚本、统计埋点、外部音频文件或远程字体；所有字体必须经由 Fontsource 自托管，并以 Vite `base: './'` 与 `build.sourcemap: false` 打包为纯本地静态产物。
- 严禁在交互元素上使用真实外部链接；标签与按钮优先采用原生 `<button>`，如确需使用 `<a>` 则仅限 `href="#"`。
- 严禁在首次用户点击或键盘手势之前初始化或播放 Web Audio，且绝不打包外部 `.mp3` 或 `.wav` 音频文件。
- 严禁在触屏设备上展示键盘快捷键角标——必须使用 `@media (hover: none), (pointer: coarse)` 隐藏 `.kbd-hint`。
- 严禁在 390×844 移动端或 1440×900 桌面端产生任何横向溢出，也绝不可用滚动或 IntersectionObserver 将悬浮标签切换器隐藏为透明状态。
- 严禁将演示外壳（`FloatingCornerPill`、`ControlsPopover`、`CodeDrawer`）导入或混入独立 `FluidSegmentedTabs` 组件及其导出的 Copy TSX 模块中。
- 严禁包含任何后端代码、外部 API 请求、source map 或受限第三方商用 UI 套件源码。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/fluid-segmented-tab-switcher · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
