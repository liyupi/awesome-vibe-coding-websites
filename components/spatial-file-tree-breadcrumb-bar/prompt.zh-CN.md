> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 空间文件树面包屑导航栏

严格按以下规范构建此页面。将其中的 [VARIABLES] 替换为你自己的内容，其余视觉、交互与结构保持一致。

## 简介
为 [BRAND] 打造的独立静谧工作台多级面包屑导航栏与锚定式可折叠目录树组件：支持可点击同级目录切换菜单、语义化文件类型徽章、路径段行内重命名、实时斜杠路径一键复制与键盘快捷跳转筛选。整个组件单独居中陈列在纯净均匀的暖纸白摄影棚画布上，仅在右下角收敛一枚极简浮动胶囊，提供工作区预设切换、轻柔触感音效开关与可复制 TSX 代码抽屉。

- 目标受众：正在打造文档门户、云端文件管理器或协同编辑器的产品设计师、前端工程师与开发者工具团队，需要一套精致且开箱即用的空间路径导航组件。
- 核心目标：提供首屏即刻可交互、全键盘无障碍支持的工作区面包屑与目录树，在桌面端与移动端皆保持克制、疾速与温润触感，并附带可直接复制集成的 React + Tailwind 组件代码。
- 风格语气：宁静、编排严谨、零冗余干扰的现代工作台工艺美学，融合温润克制的微交互与锐利清晰的排版层级。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：framer-motion (MIT)、lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 工程配置：
  - 在 vite.config.ts 中配置 base: './' 与 build.sourcemap: false，确保静态构建产物使用相对路径加载且绝不输出 source map。
  - 在 src/main.tsx 中引入 @fontsource/inter（字重 400、500、600、700）与 @fontsource/jetbrains-mono（字重 400、500、600），并在 Tailwind 的 fontFamily 中将其分别映射为 sans 与 mono。
  - 将默认工作区目录树、多组备用工作区预设、文件类型徽章配色及可复制 TSX 组件源码统一集中管理在 src/content.ts 中，替换变量后所有可见路径自动保持同步。
  - 在 src/lib/sound.ts 中仅使用浏览器原生 Web Audio API 合成克制的轻柔机械点击音效，且仅在首次指针或键盘交互后才创建 AudioContext。
  - 使用 Framer Motion 的 MotionConfig reducedMotion='user' 包裹动效组件，并补充 CSS @media (prefers-reduced-motion: reduce) 降级样式。

## 变量
- [BRAND] — 工作区名称（默认值：「雪松空间」）。展示在根级面包屑胶囊与目录树顶部的虚构工作区名称。
- [ROOT_FOLDER] — 主顶层目录名称（默认值：「产品规格」）。默认面包屑轨迹中展开显示的顶级目录。
- [ACTIVE_FILE] — 初始选中文件名（默认值：「billing-engine.mdx」）。当前激活目录分支内默认高亮选中的叶子文档。
- [PATH_PREFIX] — 复制路径根标识（默认值：「cedarbase」）。点击一键复制完整斜杠路径时拼接在最前端的小写路径前缀。
- [CREDIT] — 在页脚保留一个低调的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/spatial-file-tree-breadcrumb-bar（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认变量编写。若你替换了变量值，请保持相同的长度、语气与信息结构重写所有标题、标签与说明；布局、色彩、排版与动效均严格遵循本规范。
将全部文案、资源路径与链接集中存放于单一内容文件（例如 `src/content.ts`）中并按区块组织，便于后续无需修改组件代码即可快速替换内容。

## 设计规范
### 色彩
- 暖纸画布 `#FBFBF9` — 平整均匀的全视口日光棚拍暖白画布底色，无纹理、无外围界面装饰
- 澄澈纸面 `#FFFFFF` — 主面包屑横轨与下方锚定式空间目录树面板表面
- 暖炭墨黑 `#1C1917` — 主文件名、当前激活面包屑路径段文字与清晰标题标签
- 静谧靛蓝 `#4338CA` — 当前选中目录树节点左侧强调竖条、键盘焦点高亮与 TSX 徽章文字色
- 靛蓝轻雾 `#EEF2FF` — 当前激活目录树行与 TSX 文件类型徽章的柔和底色
- 森林鼠尾草 `#15803D` — 路径已复制确认徽章、已同步状态圆点与 SVG 文件徽章文字色
- 陶土赤褐 `#C2410C` — MDX 文档类型徽章强调色，搭配暖杏柔底（#FFF7ED）
- 暖石浅槽 `#F5F4F0` — 快捷跳转筛选框底槽、列表行悬停轻底色及快捷键帽胶囊底色
- 暖岩柔灰 `#57534E` — 上级面包屑路径段、文件大小元数据与键盘提示文字（保持 >= 7:1 WCAG AA 对比度）
- 细石描边 `#E7E5E0` — 利落的 1px 外层卡片边框、嵌套目录纵向缩进引导线与柔和分割线

### 排版
- 工作区界面与目录标签：Inter (OFL)，字重 400/500/600/700
- 路径、文件徽章、快捷键帽与 TSX 代码：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距：全视口居中舞台（min-h-[100dvh] flex items-center justify-center p-4 sm:p-8），承载约束在 max-w-[660px] w-full 的单一完整组件组合；52px 高的面包屑横轨与下方锚定目录树面板（内部列表 max-h-[440px]）以 8px 空间间隙衔接，右下角控制胶囊距视口边缘 16px。
- 圆角：外层面包屑横轨与目录树卡片圆角 16px，搜索输入框与激活目录行圆角 10px，文件类型徽章与按键帽圆角 6px，状态圆点胶囊与右下角舞台控制胶囊采用全圆角（9999px）。
- 动效：目录展开/收起采用平滑高度与透明度弹簧过渡（220ms cubic-bezier(0.22, 1, 0.36, 1)），配合指示箭头 90 度平滑旋转。
- 动效：当前选中目录树高亮指示层使用 Framer Motion 共享元素 layoutId 在节点间丝滑滑行（stiffness 480、damping 36）。
- 动效：每当导航进入更深层级或切换同级文件时，面包屑路径段从右侧轻柔滑入（x: 8 至 0，180ms）。
- 动效：复制路径按钮在 1800ms 内伴随干脆的微缩放弹簧，从 Copy 图标切换为森林鼠尾草 Check 确认徽章。
- 动效：在 prefers-reduced-motion 环境下，所有弹簧过渡自动降级为干净利落的即时切换。
- 图像与视觉：纯代码矢量界面工艺——为 [BRAND] 定制内联 SVG 几何工作区徽标，搭配 lucide-react 1.5px 精细线性图标与语义化配色等宽扩展名徽章（MDX、TSX、JSON、SVG、SQL），零外部位图。

## 页面与区块
### [BRAND] — 空间文件树面包屑导航栏（`index.html`）
1. **纯净摄影棚居中舞台** — 完全平整均匀的暖纸白摄影棚画布（#FBFBF9），视口内仅居中呈现空间文件树面包屑导航组件组合（顶部面包屑横轨 + 默认展开的空间目录树卡片）与收敛在右下角的极简控制胶囊。严禁添加顶部页面导航栏、操作系统窗口红黄绿灯、营销文案块或页脚。
   布局：全视口高度弹性居中容器（min-h-[100dvh] w-full flex items-center justify-center bg-[#FBFBF9] px-4 py-8 sm:px-8），以真实可复用的工作区组件尺寸（w-full max-w-[660px]）居中排布，在 1440x900 桌面端与 390x844 移动端均保持零横向溢出。
   动效：静态零干扰纯色画布；组件在首帧绘制即完整可见，且目录树面板默认处于展开状态。
2. **多级空间面包屑横轨** — 悬浮式澄澈纸面（#FFFFFF）水平横轨，完整展示当前激活工作区路径：定制几何徽标 +「[BRAND]」/「[ROOT_FOLDER]」/「核心发布」/「[ACTIVE_FILE]」，以利落斜杠分隔并配微妙的同级切换箭头。点击任意父级路径段可展开紧凑悬浮同级下拉菜单，实现横向目录快速跳转。双击当前激活段（或点击其行内编辑图标）即可就地转为聚焦输入框进行行内重命名（回车同步提交更新面包屑与目录树，Esc 取消）。右侧工具操作组集成实时「复制路径」按钮（一键复制「[PATH_PREFIX]/product-specs/core-release/billing-engine.mdx」并呈现森林鼠尾草「已复制」状态）、快捷跳转聚焦按钮「⌘K」，以及目录树展开/收起切换按钮。
   布局：单行弹性横轨（min-h-[52px] px-3 py-2 flex items-center justify-between gap-2）并具备安全防溢出截断；在移动端（< 640px）自动将中间父级目录折叠进可交互的「…」省略号下拉胶囊，确保根目录、当前文件、复制路径与目录树开关保持宽松排布且触控热区 >= 44px。
   动效：路径变更时当前激活段胶囊在 180ms 内柔滑过渡；同级下拉菜单在点击段正下方轻盈弹出（scale 0.97 至 1，150ms）。
3. **快捷跳转筛选与可折叠目录树面板** — 紧贴面包屑横轨下方锚定呈现，且首屏加载即保持**默认展开**以直接展露组件标志性激活形态。面板顶部内嵌实时筛选输入框（「筛选文件或目录…」，带「/」快捷键帽、全局 Cmd/Ctrl+K 聚焦支持与匹配数胶囊），右侧配快捷「+ 新建文件」行内创建按钮。下方展示预填充真实虚构产品文档与代码模块的 3 级交互式工作区树结构，共含 3 个目录分支：「[ROOT_FOLDER]」（默认展开：「核心发布」展开，包含默认高亮选中的「[ACTIVE_FILE]」+「tier-pricing.tsx」+「webhook-schema.json」；「系统架构」展开，包含「event-stream.sql」+「diagram-nodes.svg」）以及「设计变量」（默认收起，点击可展开查看「palette-tokens.json」+「motion-curves.tsx」）。每一行均配有 1px 纵向缩进引导线、目录折叠箭头、锐利 Lucide 图标、语义配色等宽扩展名徽章（MDX / TSX / JSON / SVG / SQL）、状态标识（森林鼠尾草「已同步」、琥珀「草稿」、星标「置顶」）、JetBrains Mono 文件体积（「14 KB」、「6.2 KB」），以及悬停浮现的行内重命名与星标置顶快捷按钮。
   布局：澄澈纸面（#FFFFFF）16px 圆角卡片，搭配 1px 细石描边（#E7E5E0）、柔和建筑感阴影、8px 内边距与清晰的逐层 1px 纵向缩进线；完整支持键盘方向键（ArrowUp / ArrowDown / ArrowLeft / ArrowRight / Enter）在可见节点间无缝移动并呈现清晰焦点环。
   动效：带 3px 静谧靛蓝（#4338CA）左侧竖条的靛蓝轻雾（#EEF2FF）高亮背板通过共享元素动画在行间顺滑跟手滑行；子目录树以 220ms 流畅展开与收起。
4. **空间目录状态与键盘提示底栏** — 嵌于目录树卡片底部的 34px 轻盈状态条，左侧以等宽字体实时预览完整激活路径（「[PATH_PREFIX]/product-specs/core-release/[ACTIVE_FILE]」），中部显示动态条目计数（「8 个文件 · 4 个目录」），右侧呈现精简按键帽提示（「↑↓ 移动」、「↵ 打开」、「⌘K 跳转」、「双击重命名」）。
   布局：紧凑水平状态条（px-3.5 py-2 border-t border-[#E7E5E0] bg-[#FAF9F6] rounded-b-[16px] flex items-center justify-between gap-2 text-xs text-[#57534E]）；在 390px 窄屏移动端优雅隐藏按键帽提示，仅保留清爽的路径与计数。
   动效：静态沉稳锚定底栏，筛选或新建文件时计数以等宽数字即时刷新。
5. **角落舞台控制胶囊与 TSX 代码抽屉** — 收敛于视口外侧右下角的极简浮动胶囊，胶囊容器与可折叠代码抽屉遮罩层均必须携带 data-vf-stage-chrome 属性。内含三项精炼控制：（1）工作区预设切换器（「产品规格」/「设计单体库」/「研究档案库」），一键替换整套交互目录树数据；（2）轻柔 Web Audio 机械音效静音/开启图标按钮；（3）「TSX Code」按钮，点击滑出右侧代码抽屉，展示语法高亮且支持一键复制的 SpatialBreadcrumbTree.tsx 独立 React + Tailwind + shadcn 风格组件源码与 TypeScript Props 说明。
   布局：右下角固定包裹层（fixed bottom-4 right-4 z-40）并标注 data-vf-stage-chrome=''，样式为半透明白瓷胶囊（bg-white/90 backdrop-blur-md border border-[#E7E5E0] rounded-full p-1 shadow-sm flex items-center gap-1）。代码抽屉默认收起，展开时为 460px 宽右侧抽屉（390px 移动端全宽）且同样携带 data-vf-stage-chrome=''。
   动效：抽屉以 240ms cubic-bezier(0.22, 1, 0.36, 1) 从右侧顺滑滑入；复制按钮在 1800ms 内切换为森林鼠尾草勾选图标确认。

## 素材
- font：通过 @fontsource/inter 自托管 Inter（字重 400、500、600、700，OFL）。
- font：通过 @fontsource/jetbrains-mono 自托管 JetBrains Mono（字重 400、500、600，OFL）。
- icon：使用 lucide-react（ISC 协议）提供锐利的 1.5px 线性图标（Folder、FolderOpen、FileCode2、FileText、FileJson、Database、Image、ChevronRight、ChevronDown、Search、Copy、Check、Pencil、Plus、Star、Volume2、VolumeX、Code2、MoreHorizontal、X），并为 [BRAND] 绘制自定义内联 SVG 几何工作区标识。

## 禁忌事项
- 严禁在面包屑与目录树组件周围添加营销页头、宣传文案、侧边栏、桌面操作系统窗口外壳或页脚——保持视口为纯净均匀的 #FBFBF9 日光画布。
- 严禁遗漏右下角舞台控制胶囊包裹层及可折叠 TSX 代码抽屉遮罩层上的 data-vf-stage-chrome 精确 HTML 属性。
- 严禁在首屏加载时将目录树收起；必须直接以标志性激活态打开，同时呈现面包屑横轨与默认展开的 3 级目录树。
- 严禁将组件强行拉宽至 1440px；必须维持真实可复用的工作区组件尺寸（max-w-[660px]）居中陈列在摄影棚画布上。
- 严禁在文案或文件名中出现真实 IDE、设计工具或笔记软件品牌名、专有文件图标名、竞品名称或公历年份/日期。
- 严禁加载 Google Fonts、远程 CDN 脚本或外部音频/图片资源；全部 Fontsource 字体本地自托管，轻柔点击音效纯由 Web Audio API 合成。
- 严禁生成 source map 或依赖后端文件系统 API；必须在 vite.config.ts 中配置 base: './' 与 build.sourcemap: false。
- 严禁在 390x844 移动端出现横向溢出；小屏下必须将中间面包屑路径段折叠进可交互省略号菜单，并保持触控热区 >= 44px。

---
— 提示词由 VibeFather 制作 · https://vibefather.ai/t/spatial-file-tree-breadcrumb-bar · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 授权）· 申请下架：https://vibefather.ai/takedown
