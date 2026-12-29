> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 形变展开式搜索胶囊

请严格按照下方规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局与交互规范保持不变。

## 简介
这是一个纯净舞台极简原子级 UI 组件展台，在纯正清透工作室白（#FFFFFF）的 100dvh 全屏画布正中央，以大气的主角级比例（桌面端约 58% 视口宽度）独立呈现 [BRAND] 的雕塑感悬浮瓷白玻璃可展开搜索栏：首屏即以干净优雅的展开态亮相，呈现自带柔光晕的搜索输入框（预填入 [INITIAL_QUERY]）、带弹簧滑动指示胶囊的实时分类筛选芯片（All / Docs / Components / Flows）以及 3 条清晰高亮命中行；配套流畅的胡克定律弹簧折叠按钮，可丝滑形变收起为紧凑的「[PILL_LABEL] ⌘/」悬浮胶囊，并在点击或按下「/」键时弹性重展；同时具备手势门控 Web Audio 微音效，以及右下角唯一一枚默认收起的精巧浮层胶囊（Controls | Code，高度 <= 40px），用于展开统一的四质感皮肤切换器、实时弹簧物理滑杆、音效开关与一键 Copy TSX 抽屉。

- 受众：[AUDIENCE]，用于打造高质感浅色及自适应快速搜索栏、文档检索入口与触感形变玻璃控件（React 19 + Tailwind CSS 4）。
- 目标：在首屏呈现博物馆级纯净工作室白（#FFFFFF）极简舞台，无任何顶部导航栏、常驻展开控制面板、常驻代码栏或页脚；访客打开页面即可直观检视 All、Docs、Components 与 Flows 的实时高亮检索结果，点击或按「/」体验展开面板与紧凑胶囊之间的雕塑感弹簧形变，微调实时弹簧物理参数，并一键复制 100% 自包含的 TSX 模块。
- 语气：澄澈通透、建筑几何感、瓷白玻璃般细腻且光学精准——犹如悬浮于纯净画廊白幕之上的精细倒角白蓝宝石仪器。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：lucide-react (ISC), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './'、@tailwindcss/vite 插件与 build.sourcemap: false，确保静态构建产物使用相对资源路径且零 source map。
  - 在 src/main.tsx 中引入自托管字体 @fontsource/plus-jakarta-sans (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)；严禁在 index.html 中添加任何外部 CDN 字体链接。
  - 将工程模块化组织为 20 个清晰的 TypeScript、TSX 与 CSS 文件：src/content.ts、src/types/searchPill.ts、src/lib/finishes.ts、src/lib/searchFilter.ts、src/lib/springSolver.ts、src/lib/soundEngine.ts、src/lib/codeHighlight.ts、src/lib/exportTsx.ts、src/hooks/useReducedMotion.ts、src/hooks/useMorphSpring.ts、src/hooks/useKeyboardShortcuts.ts、src/components/CategoryFilterChips.tsx、src/components/SearchMatchRow.tsx、src/components/MorphingSearchPill.tsx、src/components/FloatingCornerPill.tsx、src/components/ControlsPopover.tsx、src/components/CodeDrawer.tsx、src/App.tsx、src/main.tsx 与 src/index.css。
  - 保持 src/components/MorphingSearchPill.tsx（连同其纯子组件 CategoryFilterChips.tsx 与 SearchMatchRow.tsx，并在 exportTsx.ts 中整合为完整单文件源码）与演示外框（FloatingCornerPill、ControlsPopover、CodeDrawer）100% 解耦，使开发者可直接将独立 TSX 组件复制粘贴至任意 React 19 + Tailwind CSS 4 代码库。
  - 在 src/index.css 中将全部四种工作室质感皮肤（studio-white、warm-alabaster、cool-mist、pitch-obsidian）绑定至根节点单一 [data-finish] 属性的 CSS 自定义变量，实现舞台背景、瓷白玻璃填充、1px 建筑细边框、环境阴影柔和度、文字对比度与命中高亮色的原子级同步切换，且全页无任何重复主题开关。
  - 在 src/lib/springSolver.ts 与 src/hooks/useMorphSpring.ts 中运行基于 requestAnimationFrame 的实时二阶胡克定律弹簧求解器（由实时刚度 Stiffness、阻尼 Damping 与形变过冲 Morph Overshoot 滑杆校准），在紧凑胶囊形态（宽 232px、高 56px、圆角 9999px）与大气展开工作区形态（桌面端约 58% 视口宽度、28px 连续大圆角）之间平滑插值，并配以分类芯片与结果行的利落错落显现。
  - 在 src/lib/searchFilter.ts 中基于 12 条本地工作区索引（覆盖 Docs、Components 与 Flows）实现纯函数实时查询过滤、各分类实时命中计数与匹配子串高亮分词，使初始查询 [INITIAL_QUERY] 在首屏精准呈现 3 条清晰高亮命中行，清空或继续键入时零延迟刷新。
  - 在 src/hooks/useKeyboardShortcuts.ts 中绑定全局键盘导航：收起胶囊态按下「/」或 Cmd/Ctrl+K 立即展开并聚焦搜索框；按 Escape 清空输入或流畅折叠回紧凑胶囊；ArrowUp / ArrowDown / Enter 导航结果并触发内联非阻塞选中确认。
  - 在 src/index.css 中通过 @media (hover: none), (pointer: coarse) 规则在触屏设备上隐藏所有快捷键键帽徽章（如「⌘/」、「Esc」、「↵」等 .kbd-hint 元素），并提供完整的 @media (prefers-reduced-motion: reduce) 降级样式，将弹簧形变过冲替换为利落的 110ms 直接状态切换。
  - 将全部默认变量值、分类标签与 12 条本地搜索索引集中维护在 src/content.ts，使修改变量可同步反映于实时预览与 Copy TSX 导出代码中。

## 变量
- [BRAND] — 工作区 / 文档品牌名（默认："瓷白索引"）。用于页面标题与导出 TSX 头部注释的虚构产品或文档工作区名称。
- [PILL_LABEL] — 折叠胶囊触发文案（默认："搜索"）。在紧凑折叠悬浮胶囊中紧邻放大镜图标显示的简短动词。
- [SEARCH_PLACEHOLDER] — 展开输入框占位提示（默认："搜索文档、组件或交互流..."）。清空查询词时在柔光输入框内显示的占位提示文案。
- [INITIAL_QUERY] — 首屏预填查询词（默认："弹簧"）。初始渲染时自动填入的示例检索词，用于在首屏直观展现 3 条即时高亮命中行。
- [AUDIENCE] — 目标开发者受众（默认："前端工程师与设计系统团队"）。用于简介与组件说明中的目标使用者描述。
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/morphing-expandable-search-pill 的小型 "Template by VibeFather" 署名链接（默认：yes；删除此行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构改写所有标题、文案、标签与示例数据；布局、色彩、字体与动效保持原规范不变。
请将全部文案、路径与配置集中存放在单一内容文件中（例如 `src/content.ts`），按区块组织键值，便于后续替换内容而无需修改组件逻辑。

## 设计规范
### 色彩
- 纯工作室白 `#FFFFFF` — 默认全屏 100dvh 澄澈纯白工作室画布，留出充裕宁静的展廊留白
- 瓷白玻璃表面 `#FAFBFD` — 雕塑感半透明磨砂瓷白玻璃搜索壳体，搭配柔和多层展廊弥散投影
- 建筑细框描边 `#E2E8F0` — 精密 1px 光学细棱，将瓷白玻璃胶囊与展开面板干净利落地从 #FFFFFF 画布中托出
- 深岩板主墨色 `#0F172A` — 输入框文字、命中行标题、当前激活筛选文案与代码抽屉主标题（在 #FFFFFF 上对比度 >17:1）
- 石墨灰次级墨色 `#475569` — 命中行摘要、输入占位词与等宽分类计数（WCAG AAA 对比度 >7.5:1）
- 电气钴蓝聚焦光晕 `#2563EB` — 搜索输入框聚焦柔光环、Docs 分类点缀与精微光学边框高光
- 鸢尾紫罗兰组件色 `#7C3AED` — Components 分类图标底色、徽章点缀与次级玻璃棱镜光泽
- 翠薄荷交互流色 `#059669` — Flows 分类图标底色、徽章点缀与内联选中确认脉冲
- 晴空琥珀命中高亮 `#FEF08A` — 包裹命中查询子串的温暖荧光标记底色，搭配 #92400E 高对比度深琥珀墨色
- 暖雪花石膏皮肤 `#F8F6F2` — 可选展馆暖纸石膏画布，搭配 #FFFDF9 暖瓷玻璃与 #D97706 琥珀钴蓝高光棱线
- 冷雾冰晶玻璃皮肤 `#F1F5F9` — 可选冷银薄雾工作室底色，托起高透纯白晶莹玻璃（#FFFFFF）与清脆蓝灰细框
- 纯黑曜石暗色皮肤 `#040507` — 可选夜幕深邃暗黑工作室皮肤，搭配 #0D1119 黑曜石玻璃胶囊、#F8FAFC 亮白墨色与 #60A5FA 澄蓝微光

### 字体排版
- 搜索输入、命中标题与抽屉标题：Plus Jakarta Sans (OFL)，字重 500/600/700
- 分类芯片、摘要与控制项：Inter (OFL)，字重 400/500/600
- 结果计数、键帽与 TSX 代码：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距与构图：全屏 100dvh 居中 Flexbox 舞台，在充裕纯白画廊负空间正中央独立陈列单一雕塑感瓷白玻璃搜索组件。在 1440×900 桌面端首屏预展开状态下，壳体宽度约占 58% 视口（clamp(620px, 58vw, 840px)），自上而下优雅整合 64px 柔光搜索输入栏、46px 实时分类筛选芯片条、3 条利落的 62px 即时高亮命中行与 36px 极简微状态底栏；折叠后在同一视觉轴心平滑形变为 232px × 56px 雕塑感悬浮胶囊。在 390×844 移动端，展开态宽为 calc(100vw - 24px)，分类芯片紧凑不拥挤且 3 条命中行清爽无截断，严格保持 0px 横向溢出；右下角浮层胶囊保持 20px 边角留白。
- 圆角规范：展开态瓷白玻璃壳体采用 28px 连续大圆角，折叠时通过弹簧插值平滑形变为全胶囊圆角（9999px）；分类筛选芯片、滑动高亮胶囊与右下角浮层胶囊均采用全胶囊圆角（9999px）；高亮结果行采用 14px 圆角；浮动 Controls 气泡采用 22px 圆角；右侧滑出 Code 抽屉左侧采用 16px 圆角。
- 动效：胡克定律流畅折叠/展开形变：在展开搜索栏与紧凑「[PILL_LABEL] ⌘/」胶囊间切换时，通过实时 JS 弹簧积分器（默认刚度 320、阻尼 26、过冲倍率 1.0x）同步插值宽度、高度、圆角（28px <-> 9999px）与瓷白玻璃投影纵深，收束时带干脆的弹性阻尼定位。
- 动效：光学柔光聚焦光环：聚焦或键入搜索框时，瓷白玻璃顶栏外缘点亮柔和的电气钴蓝（#2563EB）径向柔光与利落内环，随实时筛选柔和呼吸。
- 动效：分类筛选芯片弹簧滑块：点击 All、Docs、Components 或 Flows 时，半透明白底胶囊沿轨道以弹簧物理滑动至当前激活项，同时平滑刷新下方命中结果行。
- 动效：即时高亮命中排版：每次击键瞬时重算 12 条本地索引，以晴空琥珀（#FEF08A）光学荧光块高亮匹配字符片段，并以等宽数字零抖动刷新各分类计数。
- 动效：手势门控 Web Audio 微音效：严格在首次用户交互后初始化 Web Audio API，合成轻盈细腻的触感声效——展开时伴随柔和晶莹上扬气音，折叠时发出清脆瓷质轻扣，切换分类时触发轻微刻度咔哒，点选命中结果时奏出温暖双音确认和声，并在 Controls 中提供一键静音开关。
- 动效：动态减弱无障碍兼容：在 prefers-reduced-motion: reduce 环境下，弹簧形变过冲与结果行错落入场均优雅降级为利落的 110ms 直接透明度与尺寸切换。
- 视觉与图像风格：100% 纯代码精绘的瓷白磨砂玻璃质感、精密光学细边框、多层画廊弥散环境光影、温暖荧光命中标记与锐利 Lucide 矢量图标——零照片、零位图、零外部链接。

## 页面与区块
### [BRAND] — 形变展开式搜索胶囊 (`index.html`)
1. **纯工作室白舞台与雕塑感瓷白玻璃形变搜索栏** — 100dvh 全屏纯正清透工作室白（#FFFFFF）极简展廊画布，零顶部导航栏、零常驻多行控制/预设面板、零常驻代码栏、零页脚，且不渲染任何 VibeFather 署名文字。画布正中央以大气主角比例（桌面端约 58% 视口宽度）悬浮着唯一一枚雕塑感瓷白玻璃可展开搜索组件，首屏即以干净的展开态亮相，让全部视觉与交互细节立即可见。带柔光的顶部输入栏左侧为钴蓝微光 Search 图标，中部为预填入 [INITIAL_QUERY]（「弹簧」）的实时文本输入框，有内容时显现利落的圆形清空按钮（×），右侧配备具触感反馈的弹簧折叠按钮（Minimize2 图标 +「收起」或触屏自动隐藏的「Esc」.kbd-hint 键帽），点击即可将整个组件丝滑形变为紧凑的「[PILL_LABEL] ⌘/」瓷白悬浮胶囊；点击折叠胶囊或按下「/」（以及 Cmd/Ctrl+K）即可再次弹簧展开并自动聚焦输入。
   布局：100dvh 全屏 Flexbox 舞台将瓷白玻璃组件水平与垂直居中，四周留出充裕纯白呼吸空间。桌面端展开宽度 clamp(620px, 58vw, 840px)，采用 rounded-[28px] 壳体、border border-[#E2E8F0]、bg-[#FAFBFD]/92 backdrop-blur-2xl、钴蓝柔光聚焦边框与柔和多层展廊投影；折叠态紧凑胶囊尺寸为 232px × 56px rounded-full，含 Search 图标、[PILL_LABEL] 文案与触屏隐藏的「⌘/」键帽徽章。390×844 移动端展开宽 calc(100vw - 24px)、折叠宽 216px，严格 0px 横向溢出。
   动效：首屏即以 100% 不透明度呈预展开态。点击收起或按 Escape 触发胡克定律弹簧形变平滑收缩为紧凑胶囊；点击紧凑胶囊或按「/」键以利落弹性过冲重新展开，并伴随轻柔的手势门控 Web Audio 反馈。
2. **实时分类筛选芯片与即时高亮命中行** — 展开态瓷白玻璃面板内紧邻柔光输入栏下方，陈列着带有 JetBrains Mono 等宽实时命中计数的四项分类筛选芯片：「All」、「Docs」、「Components」与「Flows」。芯片栏下方为清晰利落的实时命中列表，首屏针对 [INITIAL_QUERY] 即刻呈现 3 条即时高亮命中行（出自完整的 12 条原创本地工作区索引：输入「弹簧」时即刻高亮「弹簧物理 Token 指南」[Docs · 钴蓝]、「弹簧阻尼抽屉面板」[Components · 紫罗兰] 与「弹簧命令引导流程」[Flows · 翠绿]；清空查询词后可浏览覆盖 Docs、Components 与 Flows 的更多条目，如「光学瓷白表面规范」、「无障碍焦点光环指南」、「流体形变卡片堆叠」、「磁吸操作工具栏」、「手势音频反馈流」与「快捷键路由工作流」）。所有命中查询子串均以晴空琥珀（#FEF08A 底色配 #92400E 高对比深琥珀文字）瞬间点亮。使用 ArrowUp / ArrowDown 导航或点击任意结果行时，底栏微横幅内联展示非阻塞确认提示（如「已打开 · 弹簧物理 Token 指南」）并奏出轻柔确认音；当查询无结果时呈现简洁空态与一键「重置查询」按钮。
   布局：横向胶囊筛选条（px-5 py-2.5 border-y border-[#E2E8F0]/80 flex items-center gap-2，窄屏支持平滑横向内滑且绝不导致页面溢出）下方衔接宽松的垂直命中列表（p-2.5 space-y-1.5），首屏清晰展示 3 条匹配行（无筛选时最多平滑滚动 5 行），每行配有 36px 分类着色图标块、Plus Jakarta Sans 标题与带高亮片段的单行摘要、分类徽章及聚焦行右侧触屏隐藏的「↵」键帽；底部以 36px 细线微状态栏收尾，展示实时命中总数与快捷键提示（触屏端经 .kbd-hint 自动隐藏）。
   动效：切换分类芯片时，半透明高亮胶囊以弹簧物理平滑滑移至激活项；实时打字时高亮字符片段与命中列表以 140ms 清脆透明度过渡瞬时刷新，容器全程零跳动。
3. **右下角默认收起浮层胶囊** — 初始加载时低调锚定于右下角的唯一一枚半透明瓷白玻璃胶囊（高度 38px，严格 <= 40px），以 1px 细竖线分隔且仅包含两项利落入口：「Controls」（SlidersHorizontal 图标）与「Code」（Code2 图标）。默认收起以守护纯工作室白画布的静谧完整。
   布局：fixed bottom-5 right-5 z-30 inline-flex h-[38px] items-center rounded-full border border-[#E2E8F0] bg-white/88 backdrop-blur-xl shadow-[0_8px_28px_rgba(15,23,42,0.08)]，并在切换至纯黑曜石暗色皮肤时无缝自适应深色玻璃质感。
   动效：悬停 160ms 细腻提亮边框与浮升感，点击呈现 0.97 干脆按压阻尼；清晰映射 Controls 或 Code 的开启状态。
4. **浮动 Controls 磨砂控制气泡** — 点击「Controls」后在右下角胶囊正上方弹出半透明磨砂玻璃浮层（首屏默认关闭）。内含：（1）唯一统一的 4 款质感皮肤切换器（纯工作室白 #FFFFFF、暖雪花石膏 #F8F6F2、冷雾冰晶玻璃 #F1F5F9、纯黑曜石 #040507——全页无其他重复深浅主题切换）；（2）3 根带 JetBrains Mono 等宽读数的实时弹簧物理滑杆：弹簧刚度 Spring Stiffness（180–520，默认 320）、弹簧阻尼 Spring Damping（16–40，默认 26）、形变过冲 Morph Overshoot（0.6x–1.5x，默认 1.0x）；（3）手势门控 Web Audio 微音效开关（开/关，配 Volume2/VolumeX 图标）；（4）一键 Reset Defaults 按钮，立即恢复初始查询词、展开态、默认物理参数与纯工作室白皮肤。
   布局：fixed bottom-[68px] right-5 z-40 w-[312px] max-w-[calc(100vw-24px)] rounded-[22px] p-4 border backdrop-blur-2xl shadow-[0_24px_60px_rgba(15,23,42,0.14)]；按 Escape 或点击外部区域利落收起。
   动效：以右下角为原点 180ms 弹簧轻弹展开；拖动任意滑杆即刻校准实时胡克定律形变积分器并可选播放轻微调节刻度音。
5. **Copy TSX 右侧滑出代码抽屉** — 点击「Code」后滑出精致的右侧抽屉，展示独立组件 MorphingSearchPill 的完整自包含、零 CDN、React 19 + Tailwind CSS 4 TSX 源码（动态内嵌当前调节的弹簧刚度、阻尼、形变过冲倍率、当前皮肤配色令牌与 [BRAND] 工作区条目）。顶部配备一键「Copy TSX」按钮（点击即时确认「Copied TSX ✓」）、标注「Standalone TSX · Zero CDN」微徽章，以及轻量级本地 TypeScript 语法高亮代码视口。
   布局：fixed right-0 top-0 bottom-0 z-50 w-full max-w-[540px] flex flex-col border-l backdrop-blur-2xl，底层覆以轻盈半透明遮罩；顶栏展示「MorphingSearchPill.tsx」标题、一键 Copy TSX 按钮与关闭按钮，下方为清晰可滚动的等宽代码视口。
   动效：右侧边缘 240ms 平滑滑入并联动 180ms 遮罩淡入；按 Escape 或点击遮罩均可优雅关闭。

## 素材
- 图标：通过 npm 本地安装 lucide-react（ISC 协议），用于搜索与分类控件图标（Search、X、Minimize2、ArrowUpRight、FileText、Blocks、Workflow、SlidersHorizontal、Code2、Copy、Check、Volume2、VolumeX、RotateCcw）。
- 字体：通过 @fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1) 与 @fontsource/jetbrains-mono (OFL-1.1) 在 src/main.tsx 中本地自托管引入；零外部 CDN 字体链接。

## 禁忌事项
- 严禁在实时舞台上渲染任何全宽顶部导航栏、工作室顶栏、常驻展开的多行控制/预设面板、常驻代码栏或页脚。
- 严禁在实时界面任何角落渲染「VibeFather」或「Template by VibeFather」署名文字、徽章或链接——本纯净舞台原子组件中务必省略 [CREDIT] 的前台渲染。
- 严禁设置重复的深浅模式或主题开关——全站仅在收起的 Controls 浮层中保留唯一统一的四质感皮肤切换器。
- 严禁在界面、分类或示例搜索索引中出现任何真实品牌名、商标、专有应用图标、商用硬件轮廓，或任何公历日期与版权年份。
- 严禁加载任何外部 CDN 样式表、脚本、统计埋点、音频文件或远程字体；所有字体须通过 Fontsource 自托管，且 Vite 构建须配置 base: './' 与 build.sourcemap: false。
- 严禁在交互元素上使用真实外部 URL；搜索控件与命中行一律使用原生 button 与 input 元素，仅在确有需要时为锚点使用 href='#'。
- 严禁在首次用户指针或键盘手势之前初始化或触发 Web Audio，且严禁附带外部 .mp3 或 .wav 音频文件。
- 严禁在触屏设备上展示快捷键提示徽章——务必通过 @media (hover: none), (pointer: coarse) 隐藏全部 .kbd-hint 元素（「⌘/」、「Esc」、「↵」）。
- 严禁在 390×844 移动端或 1440×900 桌面端产生任何横向溢出，且严禁将首屏预展开的搜索胶囊藏匿于滚动或 IntersectionObserver opacity-0 触发门控之后。
- 严禁在独立组件 MorphingSearchPill 或导出的 Copy TSX 模块中导入任何演示外框组件（FloatingCornerPill、ControlsPopover、CodeDrawer）。
- 严禁包含任何后端代码、API 请求、source map 或受版权限制的第三方 UI 组件库源码。

---
— VibeFather 原创提示词 · https://vibefather.ai/t/morphing-expandable-search-pill · CC BY-NC 4.0（个人非商用免费；商业与客户交付需 VibeFather Pro 授权） · 权利申诉：https://vibefather.ai/takedown
