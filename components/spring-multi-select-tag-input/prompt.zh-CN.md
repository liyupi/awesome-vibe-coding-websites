> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 弹簧物理多选标签输入框

请严格按照下方规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局与交互规范保持不变。

## 简介
这是一个纯净舞台极简原子级 UI 组件展台，在纯正深邃黑曜石（#040507）的 100dvh 全屏画布正中央，以大气的主角级比例（桌面端约 58% 视口宽度）独立呈现 [BRAND] 的雕塑感交互式多选标签组合框：初始即预置 3 枚带色彩编码的触感工作区标签（[TAG_ONE]、[TAG_TWO]、[TAG_THREE]），内联实时模糊搜索输入框并在首屏直接展开清晰的浮动联想气泡（展示 4 条匹配标签），内置增删标签时的胡克定律弹簧入场/退场物理动效、空输入时双按 Backspace 高亮预删机制、按 Enter 即时创建自定义标签、手势门控的 Web Audio 触感点击音效，以及右下角唯一一枚默认收起的精巧浮层胶囊（Controls | Code，高度 <= 40px），可展开统一的四质感皮肤切换器、实时弹簧物理滑杆、音效开关与一键 Copy TSX 抽屉。

- 受众：[AUDIENCE]，用于构建具备键盘优先体验与真实触感的标签输入框、工作区筛选组合框及高质感深浅双模式 React 19 + Tailwind CSS 4 UI 组件库。
- 目标：在首屏呈现博物馆级纯净黑曜石（#040507）极简展台，无任何顶部导航栏、常驻展开控制面板、常驻代码栏或页脚；访客打开页面即可直观看到并体验 3 枚预置彩色弹簧标签与 4 条实时联想建议，测试双按退格删除与按 Enter 新建自定义标签，实时调节弹簧物理参数，并一键复制 100% 独立可用的 TSX 组件源码。
- 语气：精密机加工、夜幕沉静、光学玻璃般澄澈且具物理阻尼感——宛如悬浮于无声深黑空间中的深色阳极氧化工作室精密控件。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC), @fontsource/space-grotesk (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './'、@tailwindcss/vite 插件与 build.sourcemap: false，确保静态构建产物使用相对资源路径且零 source map。
  - 在 src/main.tsx 中引入自托管字体 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)；严禁在 index.html 中添加任何外部 CDN 字体链接。
  - 将工程模块化组织为 20 个清晰的 TypeScript、TSX 与 CSS 文件：src/content.ts、src/types/tagInput.ts、src/lib/finishes.ts、src/lib/fuzzyMatch.ts、src/lib/springSolver.ts、src/lib/soundEngine.ts、src/lib/codeHighlight.ts、src/lib/exportTsx.ts、src/hooks/useReducedMotion.ts、src/hooks/useSpringValue.ts、src/hooks/useRimTracker.ts、src/components/SpringTagChip.tsx、src/components/TagSuggestionPopover.tsx、src/components/SpringMultiSelectTagInput.tsx、src/components/FloatingCornerPill.tsx、src/components/ControlsPopover.tsx、src/components/CodeDrawer.tsx、src/App.tsx、src/main.tsx 与 src/index.css。
  - 保持 src/components/SpringMultiSelectTagInput.tsx（连同其纯子组件 SpringTagChip.tsx 与 TagSuggestionPopover.tsx，并在 exportTsx.ts 中整合为完整单文件源码）与演示外框（FloatingCornerPill、ControlsPopover、CodeDrawer）100% 解耦，便于开发者将独立 TSX 模块直接复制粘贴到任意 React 19 + Tailwind CSS 4 项目中。
  - 在 src/index.css 中将全部四种工作室质感皮肤（pitch-obsidian、carbon-slate、midnight-indigo、studio-alabaster）绑定至根节点单一 [data-finish] 属性的 CSS 自定义变量，实现画布背景、组合框玻璃壳体、顶部高光棱线、标签对比度、联想浮层磨砂质感与文字色板的原子级同步切换，且全页无任何重复主题开关。
  - 在 src/lib/springSolver.ts 与 src/hooks/useSpringValue.ts 中实现基于 requestAnimationFrame 的实时二阶胡克定律弹簧求解器（由实时刚度 Stiffness、阻尼 Damping、回弹倍率 Bounce 滑杆动态校准），以零布局抖动驱动标签弹入缩放/位移、标签退场收缩、退格预删微震与联想浮层滑入。
  - 在 src/lib/fuzzyMatch.ts 中实现纯函数模糊与子串匹配算法，返回按相关度排序的标签建议及精确匹配字符分段以支持高亮渲染；首屏优雅限定展示 4 条未选中匹配项，并完整支持 ArrowUp / ArrowDown / Enter / Escape / Tab 键盘操作。
  - 在 src/hooks/useRimTracker.ts 中实时追踪指针在组合框边框上的水平坐标，以 60fps 驱动顶部 1px 光学镜面高光棱线（--rim-x）。
  - 在 src/index.css 中通过 @media (hover: none), (pointer: coarse) 规则在触屏设备上自动隐藏全部快捷键键帽徽章（.kbd-hint），并提供完整的 @media (prefers-reduced-motion: reduce) 降级样式，将弹簧过冲与预删抖动平稳切换为利落的 110ms 直接状态过渡。
  - 将全部默认变量值、初始预选标签、完整 10 枚工作区标签目录与皮肤元数据集中维护在 src/content.ts，使变量修改可同步生效于实时预览与 Copy TSX 导出代码。

## 变量
- [BRAND] — 工作区 / 工作室品牌名（默认："玄曜织境"）。用于页面标题与导出 TSX 头部注释的虚构工作区或工作室名称。
- [TAG_ONE] — 第一枚预选标签（默认："设计系统"）。初始加载时渲染于组合框内的青色点缀工作区标签。
- [TAG_TWO] — 第二枚预选标签（默认："边缘运行时"）。初始加载时渲染于组合框内的紫罗兰点缀工作区标签。
- [TAG_THREE] — 第三枚预选标签（默认："60fps 动效"）。初始加载时渲染于组合框内的琥珀金点缀工作区标签。
- [INPUT_PLACEHOLDER] — 内联组合框占位提示（默认："筛选或创建标签..."）。显示在已选标签胶囊右侧内联输入框中的简短提示文案。
- [AUDIENCE] — 目标开发者受众（默认："前端工程师与产品设计团队"）。用于简介与组件说明中的目标使用者描述。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/spring-multi-select-tag-input 的小型 "Template by VibeFather" 署名链接（默认：yes；删除此行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构改写所有标题、文案、标签与示例数据；布局、色彩、字体与动效保持原规范不变。
请将全部文案、路径与配置集中存放在单一内容文件中（例如 `src/content.ts`），按区块组织键值，便于后续替换内容而无需修改组件逻辑。

## 设计规范
### 色彩
- 纯黑曜石画布 `#040507` — 默认全屏 100dvh 极黑工作室舞台背景，留出充裕纯净的展廊负空间
- 组合框玻璃壳体 `#0C0F16` — 悬浮深黑曜石磨砂玻璃输入框与浮动联想气泡的承托表面
- 凹陷悬停行底 `#151A25` — 联想浮层内键盘选中与鼠标悬停行的高亮底色，以及精巧内凹控件底槽
- 光学镜面白 `#F8FAFC` — 主输入文字、高亮建议项标题、顶部镜面高光峰值与代码抽屉主标题（在 #040507 上对比度 >18:1）
- 铂灰次级墨色 `#8B95A7` — 输入占位文字、建议分类元标签与等宽数字计数（WCAG AA 对比度 >5.8:1）
- 澄青标签点缀 `#38BDF8` — [TAG_ONE] 与系统类标签的状态光点、1px 细描边着色与匹配高光
- 霓紫标签点缀 `#A78BFA` — [TAG_TWO] 与运行时类标签的状态光点、细描边与聚焦棱线光晕
- 琥珀标签点缀 `#FBBF24` — [TAG_THREE] 与动效类标签的状态光点与暖金光学边框着色
- 翠绿标签点缀 `#34D399` — 基础设施、同步及用户新建自定义标签的状态光点与胶囊着色
- 珊瑚红预删光环 `#FB7185` — 双按退格预删状态下赋予末尾标签的高辨识度警示描边与柔和脉冲底色
- 碳素岩灰皮肤 `#0E1117` — 可选拉丝深石墨工作室画布，搭配 #171C26 玻璃槽体与冷银镜面棱线
- 午夜靛蓝皮肤 `#070918` — 可选深邃暮光工作室画布，搭配 #111630 玻璃壳体与 #818CF8 钴紫光学棱线
- 展馆雪花白皮肤 `#F5F7FA` — 可选日光高对比工作室皮肤，搭配 #FFFFFF 瓷白玻璃壳体、#0F172A 深墨文字与高饱和标签胶囊

### 字体排版
- 标签胶囊与抽屉标题：Space Grotesk (OFL)，字重 500/600/700
- 搜索输入与联想行：Inter (OFL)，字重 400/500/600
- 计数徽章、键帽与 TSX 代码：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距与构图：全屏 100dvh 居中 Flexbox 展廊舞台，在 1440×900 桌面端以约 58% 视口宽度居中陈列单一雕塑感多选标签组合框总成（宽度 clamp(620px, 58vw, 840px)；标签输入槽最小高度 68px，内边距 12px 16px，标签间距 10px；浮动联想气泡紧贴下方 10px 处且等宽对齐，内置 4 条利落的 48px 建议行，使展开态整体在黑曜石画布上下留有充裕呼吸空间）。在 390×844 移动端，总成自适应于 calc(100vw - 24px) 宽度内，标签胶囊优雅换行（最小高度 36px，触控热区充裕），联想行紧凑为 44px，全程严守 0px 横向溢出；右下角浮层胶囊保持 20px 边角留白。
- 圆角规范：雕塑感组合框玻璃壳体与浮动联想气泡采用 22px 连续大圆角；每枚彩色标签胶囊、已选计数徽章与右下角浮层胶囊采用全胶囊圆角（9999px）；联想高亮行采用 12px 圆角；浮动 Controls 气泡采用 22px 圆角；右侧滑出 Code 抽屉左侧采用 16px 圆角。
- 动效：胡克定律弹簧标签入场与退场：通过点击或 Enter 添加标签时触发实时 JS 弹簧求解动画（默认刚度 340、阻尼 24、回弹倍率 1.0x），胶囊从 0.78 顺滑弹升至 1.0 并带克制的弹性过冲；移除标签时在 170ms 内弹簧收缩缩放与宽度至 0 后卸载，相邻标签平滑补位。
- 动效：双按 Backspace 预删高亮反馈：当文本输入框为空时，首次按下 Backspace 会为最右侧标签点亮利落的 #FB7185 珊瑚红警示光环并伴随 220ms 阻尼水平微震；再次按下 Backspace 立即弹射移除该标签，而输入任意字符或失焦时自动解除预删态。
- 动效：顶部光学镜面高光追踪：组合框壳体上缘的 1px 发光细线以 60fps 实时跟随指针水平坐标（--rim-x），并在输入聚焦时柔和绽放青紫交融的微弱光晕。
- 动效：浮动联想气泡弹簧滑入：展开或切换建议托盘时通过弹簧插值平滑驱动 translateY（-8px -> 0px）、scale（0.985 -> 1.0）与透明度变化，使用 ArrowUp / ArrowDown 切换高亮行时响应瞬时利落。
- 动效：手势门控 Web Audio 触感音效：严格在首次用户交互后初始化 Web Audio API，纯代码合成细腻微机械声效——添加标签时发出清脆上扬双音轻弹，预删武装时发出低沉静音咔哒，移除标签时发出柔和下行释放音，创建自定义标签时奏出温暖双音和声，并在 Controls 中提供一键静音开关。
- 动效：动态减弱无障碍兼容：在 prefers-reduced-motion: reduce 环境下，弹簧过冲、标签弹跳与预删微震均优雅退化为利落的 110ms 直接透明度与边框过渡。
- 视觉与图像风格：100% 纯代码精绘的深色光学玻璃几何结构、多层镜面边框渐变、色彩编码半透明标签表面与锐利 Lucide 矢量图标——零照片、零位图、零外部链接。

## 页面与区块
### [BRAND] — 弹簧物理多选标签输入框 (`index.html`)
1. **纯黑曜石舞台与雕塑感多选标签组合框** — 100dvh 全屏纯正深邃黑曜石（#040507）极简工作室画布，零顶部导航栏、零常驻多行控制/预设面板、零常驻代码栏、零页脚，且不渲染任何 VibeFather 署名文字。画布正中央以大气主角比例（桌面端约 58% 视口宽度）悬浮着雕塑感光学玻璃多选标签组合框，初始即预置 3 枚色彩编码的触感工作区标签：[TAG_ONE]（青色 #38BDF8 光点与半透明青釉玻璃胶囊）、[TAG_TWO]（紫罗兰 #A78BFA 光点与靛紫玻璃胶囊）与 [TAG_THREE]（琥珀金 #FBBF24 光点与暖金玻璃胶囊）。每枚胶囊内置 6px 微光分类圆点、Space Grotesk 中等字重标签文案以及利落的圆形 × 移除按钮（带完整无障碍 aria-label）。紧贴标签右侧为无边框内联实时搜索框，展示占位提示 [INPUT_PLACEHOLDER]；最右侧配有一枚 JetBrains Mono 等宽数字计数胶囊（如 3 / 8）、存在标签时显现的克制一键清空触发器，以及可旋转的联想气泡展开/收起箭头。当输入为空时按一次 Backspace 会以珊瑚红 #FB7185 描边与微震武装最末标签，再按一次 Backspace 即弹簧移除。
   布局：100dvh 全屏 Flexbox 舞台居中陈列组合框容器（>=768px 桌面端宽度 clamp(620px, 58vw, 840px)；390×844 移动端宽度 calc(100vw - 24px)，严格 0px 横向溢出）。输入槽采用 flex-wrap items-center gap-2.5 px-4 py-3 min-h-[68px] rounded-[22px] border border-white/12 bg-[#0C0F16]/90 backdrop-blur-2xl shadow-[0_24px_70px_rgba(0,0,0,0.65)]，顶部覆以 1px 指针追踪光学镜面棱线。
   动效：首屏即以 100% 不透明度完整呈现。新增与移除标签均由实时胡克定律弹簧求解器平滑驱动；首次空退格触发 220ms 阻尼微震；悬停或聚焦时柔和提亮顶部 1px 高光棱线，并在首次手势后触发 Web Audio 触感微点击音效。
2. **浮动实时模糊联想建议气泡** — 紧贴标签组合框正下方锚定，并在首屏即清晰预展开以便访客一眼洞悉完整交互魅力。磨砂深色玻璃联想气泡默认展示来自 10 枚原创工作区标签库中的 4 条匹配未选建议（首屏默认 4 条建议：「着色器管线」[图形 · 青色]、「微交互物理」[动效 · 琥珀]、「空间设计 Token」[系统 · 紫罗兰]、「零延迟同步」[运行时 · 翠绿]；其余可检索标签池包含「本地优先状态」、「矢量原语」、「弹簧曲线」、「焦点光环」、「离线缓存」与「模块化栅格」）。在内联输入框键入字符时，系统实时执行模糊/子串筛选并以澄澈白/青色高亮命中字符片段；当输入内容未精确匹配既有标签时，动态呈现「+ 创建 "<输入词>"」专属动作行，附带配色预览圆点与 Enter 键帽提示，按 Enter 或点击即可直接新建并弹簧插入自定义标签。点击组合框外部优雅收起气泡，再次点击输入槽或按 ArrowDown 即刻弹簧展开。
   布局：定位于输入槽正下方 10px 且保持等宽（rounded-[22px] p-2 border border-white/10 bg-[#0C0F16]/95 backdrop-blur-2xl shadow-[0_28px_80px_rgba(0,0,0,0.75)]）。最多清晰呈现 4 条充裕的交互选项行（min-h-[46px] px-3.5 rounded-[12px]），遵循 WAI-ARIA listbox/option 语义，包含分类光点、带命中字符高亮的标签标题、右对齐分类标签，以及键盘当前选中行上的触屏自动隐藏 .kbd-hint「↵」徽章；底部配有 34px 细线微提示栏「↑↓ 切换 · ↵ 添加或新建 · ⌫×2 删除」（触屏端通过 .kbd-hint 隐藏）。
   动效：首屏全不透明预展开，收起与再展开均伴随柔和弹簧阻尼过渡；选中某条建议时触发干脆按压回弹，上方标签胶囊弹簧入场的同时，下一条候选标签平滑递补进入 4 行建议列表。
3. **右下角默认收起浮层胶囊** — 初始加载时低调锚定于右下角的唯一一枚半透明深色玻璃胶囊（高度 38px，严格 <= 40px），以 1px 细竖线分隔且仅包含两项利落入口：「Controls」（SlidersHorizontal 图标）与「Code」（Code2 图标）。默认收起以确保纯净黑曜石舞台保持极高完整度。
   布局：fixed bottom-5 right-5 z-30 inline-flex h-[38px] items-center rounded-full border border-white/12 bg-[#0C0F16]/80 backdrop-blur-xl shadow-[0_10px_32px_rgba(0,0,0,0.55)]，并在切换至四种工作室皮肤时同步适配配色。
   动效：悬停 160ms 提亮顶部微光棱线并带 0.97 干脆按压反馈；清晰指示当前已打开的 Controls 或 Code 状态。
4. **浮动 Controls 磨砂控制气泡** — 点击「Controls」后在右下角胶囊正上方弹出半透明磨砂玻璃浮层（首屏默认关闭）。内含：（1）唯一统一的 4 款质感皮肤切换器（纯黑曜石 #040507、碳素岩灰 #0E1117、午夜靛蓝 #070918、展馆雪花白 #F5F7FA——全页无其他重复深浅主题切换）；（2）3 根带 JetBrains Mono 等宽读数的实时弹簧物理滑杆：弹簧刚度 Spring Stiffness（180–540，默认 340）、弹簧阻尼 Spring Damping（14–38，默认 24）、标签回弹倍率 Chip Bounce Scale（0.6x–1.5x，默认 1.0x）；（3）手势门控 Web Audio 点击音效开关（开/关，配 Volume2/VolumeX 图标）；（4）一键 Reset Defaults 按钮，立即恢复初始 3 枚标签、物理参数与默认皮肤。
   布局：fixed bottom-[68px] right-5 z-40 w-[312px] max-w-[calc(100vw-24px)] rounded-[22px] p-4 border backdrop-blur-2xl shadow-[0_24px_64px_rgba(0,0,0,0.65)]；按 Escape 或点击外部区域自动收起。
   动效：以右下角为原点 180ms 弹簧轻弹展开；拖动任意滑杆即刻更新底层弹簧物理积分器并可选播放轻微调节刻度音。
5. **Copy TSX 右侧滑出代码抽屉** — 点击「Code」后滑出精致的右侧抽屉，展示独立组件 SpringMultiSelectTagInput 的完整自包含、零 CDN、React 19 + Tailwind CSS 4 TSX 源码（动态内嵌当前调节的弹簧刚度、阻尼、回弹倍率、当前皮肤配色令牌与 [BRAND] 初始标签）。顶部配备一键「Copy TSX」按钮（点击即时反馈「Copied TSX ✓」）、标注「Standalone TSX · Zero CDN」微徽章，以及轻量级本地 TypeScript 语法高亮视图。
   布局：fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l backdrop-blur-2xl，底层覆以克制半透明遮罩；顶栏包含「SpringMultiSelectTagInput.tsx」标题、一键 Copy TSX 按钮与关闭按钮，下方为流畅可滚动的等宽代码视口。
   动效：右侧边缘 240ms 平滑滑入并联动 180ms 背景遮罩淡入；按 Escape 或点击遮罩均可利落收起。

## 素材
- 图标：通过 npm 本地安装 lucide-react（ISC 协议），用于组合框交互图标（Search、X、Plus、ChevronDown、Sparkles、SlidersHorizontal、Code2、Copy、Check、Volume2、VolumeX、RotateCcw）。
- 字体：通过 @fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1) 与 @fontsource/jetbrains-mono (OFL-1.1) 在 src/main.tsx 中本地自托管引入；零外部 CDN 字体链接。

## 禁忌事项
- 严禁在实时舞台上渲染任何全宽顶部导航栏、工作室顶栏、常驻展开的多行控制/预设面板、常驻代码栏或页脚。
- 严禁在实时界面任何角落渲染「VibeFather」或「Template by VibeFather」署名文字、徽章或链接——本纯净舞台原子组件中务必省略 [CREDIT] 的前台渲染。
- 严禁设置重复的深浅模式或主题开关——全站仅在收起的 Controls 浮层中保留唯一统一的四质感皮肤切换器。
- 严禁在界面、标签或示例数据中出现任何真实品牌名、商标、专有应用图标、商用硬件轮廓，或任何公历日期与版权年份。
- 严禁加载任何外部 CDN 样式表、脚本、统计埋点、音频文件或远程字体；所有字体须通过 Fontsource 自托管，且 Vite 构建须配置 base: './' 与 build.sourcemap: false。
- 严禁在交互元素上使用真实外部 URL；组合框控件一律采用原生 button 与 input 元素，仅在确有需要时为锚点使用 href='#'。
- 严禁在首次用户指针或键盘手势之前初始化或触发 Web Audio，且严禁附带外部 .mp3 或 .wav 音频文件。
- 严禁在触屏设备上展示快捷键提示徽章——务必通过 @media (hover: none), (pointer: coarse) 隐藏全部 .kbd-hint 元素。
- 严禁在 390×844 移动端或 1440×900 桌面端产生任何横向溢出，且严禁将组合框或首屏联想气泡藏匿于滚动或 IntersectionObserver opacity-0 触发门控之后。
- 严禁在独立组件 SpringMultiSelectTagInput 或导出的 Copy TSX 模块中导入任何演示外框组件（FloatingCornerPill、ControlsPopover、CodeDrawer）。
- 严禁包含任何后端代码、API 请求、source map 或受版权限制的第三方 UI 组件库源码。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/spring-multi-select-tag-input · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
