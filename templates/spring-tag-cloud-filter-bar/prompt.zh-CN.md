> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 弹性标签云多选筛选栏

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色洁白画布（#FFFFFF）之上，全屏零常驻页头、零导航栏、零营销首屏文案、零侧边栏与零页脚。舞台中央呈现一枚轻快利落的 Bento 比例多选分面标签筛选卡片，标题为「[FILTER_TITLE]」（「[BRAND] · [CATALOG_TAG]」），包含 10 枚触感分类标签（全部、设计系统、3D 着色器、60fps 动效、字体排版、音频交互、CLI 工具、光学玻璃、Bento 网格、设计令牌，界面保留清晰英文/双语结构对应的 10 个核心标签：All、Design Systems、3D Shaders、60fps Motion、Typography、Audio、CLI Tools、Glass、Bento、Tokens）并附带实时等宽条目计数徽标、丝滑物理弹簧选中回弹动效（`cubic-bezier(0.34, 1.56, 0.64, 1)`）、滑动切换的「匹配任意（Match Any）/ 匹配全部（Match All）」分段逻辑开关、下方实时刷新的紧凑筛选结果胶囊预览托盘、利落的「[RESET_LABEL]」重置胶囊以及每次点选伴随的柔和手势解锁 Web Audio 气泡轻响。首屏默认预选「60fps Motion」与「Glass」（Match Any 模式），第一时间展现鲜活彩色激活标签、实时计数徽标、可用重置胶囊与下方 6–7 枚缤纷筛选结果胶囊。静音开关、Controls 参数弹层（标签密度切换、快速组合预设、清空全部）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 打造轻快多选分面筛选栏与标签云的前端工程师、设计系统维护者、独立开发者与 SaaS 产品团队。
- 核心目标：在纯粹的 #FFFFFF 纯白画廊舞台中央呈现一枚充满弹簧触感的多选标签筛选卡，让切换 10 枚带计数分类芯片、切换任意/全部匹配逻辑、浏览实时结果胶囊以及一键重置都干脆愉悦、开箱即用。
- 整体调性：洁白 Bento 清透秩序、轻快物理弹簧触感、明快平衡的分类色点与克制精良的软件工艺。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/plus-jakarta-sans`（500, 600, 700）、`@fontsource/inter`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500, 600）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/filter.ts`、`src/lib/popAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/TagChip.tsx`、`src/components/ResultPreviewStrip.tsx`、`src/components/SpringTagCloudFilterBar.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx` 与 `src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持均匀纯色 #FFFFFF，严禁出现全屏点阵背景、边缘渐变或外部横幅。
  - 在 `src/content.ts` 中预置 14 组原创虚构创意组件/模块条目（严禁真实品牌与公历年份），完整覆盖全部 9 个主题分面，确保每一枚标签都拥有真实的实时计数（如 All: 14、Design Systems: 5、3D Shaders: 3、60fps Motion: 5、Typography: 4、Audio: 3、CLI Tools: 3、Glass: 4、Bento: 4、Tokens: 5），且如「60fps Motion + Glass」的组合在「Match Any」（7 项）与「Match All」（2 项）两种模式下均能清晰流畅呈现。
  - 按顺序渲染 10 枚触感分类芯片：All、Design Systems、3D Shaders、60fps Motion、Typography、Audio、CLI Tools、Glass、Bento、Tokens。每枚芯片展示灵动分面色点（选中时切为清晰对勾）、标签名称与圆角等宽数字计数徽标。点击 All 清空单项选择恢复展示全部 14 项；点击任意主题芯片触发利落弹簧回弹动效（320ms `scale 0.92 -> 1.06 -> 1.0`，`cubic-bezier(0.34, 1.56, 0.64, 1)`）与高对比度激活底色（深炭黑 #111827 或专属主题色，对比度 ≥4.5:1）。
  - 首屏默认选中「60fps Motion」与「Glass」并置于 `matchMode = 'any'`，让访客打开瞬间即看到彩色激活弹簧标签、实时计数徽标、滑动分段开关、已启用的「[RESET_LABEL]」胶囊以及下方错落有致的筛选结果胶囊。
  - 在卡片顶栏实现滑动式「Match Any / Match All」分段切换器，#F3F4F6 浅凹轨道内嵌顺滑弹性滑动白色胶囊滑块，旁配展示已选数量的内联「[RESET_LABEL]」重置胶囊（如「重置 (2)」），一键顺滑回到 All 状态。
  - 在卡片下部柔灰 Bento 凹槽（`#F9FAFB` 底面配 `1px solid #ECEEF2` 细框）渲染实时筛选结果预览托盘（`ResultPreviewStrip.tsx`）：顶行显示等宽计数提示（「显示 X / 14 项」），下方陈列紧凑胶囊形结果卡片（每枚含分类色点、虚构创意套件名如「棱镜模糊画板」「弹性物理滑轨」「温润磁带合成器」「Bento 令牌栅格」及主标签徽标）。点击结果胶囊可触发细微脉冲高亮；当「Match All」交集为 0 时呈现友好空态胶囊与一键切换/重置按钮。
  - 在 `src/lib/popAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次交互手势解锁）：选中标签触发清脆轻快的上扬气泡轻响（420Hz -> 680Hz，28ms 正弦扫频），取消选中触发柔和下沉轻响（520Hz -> 340Hz，24ms），切换 Match Any/All 触发 16ms 清脆拨动声，点击重置触发轻盈双音拨弦。
  - 确保 `SpringTagCloudFilterBar.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉可一键复制干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构资源目录品牌名（默认：「风筝架组件库」）。用于页面标题、眉标与导出 TSX 文件头的虚构设计工程目录名称。
- [FILTER_TITLE] — 筛选卡片主标题（默认：「探索精选组件」）。显示于卡片左上角的简洁 Plus Jakarta Sans 标题。
- [CATALOG_TAG] — 套件集合计数标识（默认：「14 组精选套件」）。概括总条目数的紧凑等宽徽标（严禁公历年份）。
- [RESET_LABEL] — 重置胶囊按钮文案（默认：「重置」）。一键清空已选分类标签并恢复「全部」状态的按钮文字。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/spring-tag-cloud-filter-bar（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

## 设计规范
### 色彩
- 纯净洁白画布 `#FFFFFF` — 默认 100dvh 均匀纯色画廊舞台画布与悬浮卡片底面
- 柔和 Bento 凹槽 `#F8FAFC` — 下方实时筛选结果托盘与 Match Any/All 分段轨道底色
- 云灰未选芯片 `#F3F4F6` — 未选中分类标签底色与柔和计数徽标底槽
- 利落细框灰 `#E5E7EB` — 1px Bento 卡片边框、分隔细线与未选标签描边
- 炭黑主墨 `#0F172A` — 卡片主标题、激活态 All 芯片底色、激活匹配模式文字与主文案（对比度 >16:1）
- 岩灰次级色 `#64748B` — 条目计数说明、未激活模式文案与默认计数数字（对比度 >4.7:1）
- 弹簧靛蓝强调 `#4F46E5` — 动效、设计系统与令牌标签的标志性激活填充色（配白字对比度 >7:1）
- 棱镜晴空蓝 `#0284C7` — 玻璃、3D 着色器与 CLI 工具标签的激活填充色
- 珊瑚跃动红 `#E11D48` — 音频、字体排版与 Bento 标签的激活填充色
- 鲜活翡翠绿点 `#059669` — 实时匹配数脉冲圆点与激活状态指示强调

### 字体排版
- 筛选卡片标题与标签芯片文案：Plus Jakarta Sans (OFL)，字重 500/600/700
- 结果胶囊、Match Any/All 开关与 Controls 界面：Inter (OFL)，字重 400/500/600
- 等宽条目计数徽标、集合标识与 TSX 代码：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距规范：全屏 100dvh 居中弹性画廊舞台，将一枚清透 Bento 多选筛选卡正中置于充裕 #FFFFFF 洁白留白中。桌面端卡片宽 `clamp(540px, 48vw, 660px)`，内边距 24px，顶栏均衡排布标题、Match Any/All 滑动分段胶囊与重置按钮，中段 10 枚弹簧标签云间距 8px、高 36px，底段紧凑结果胶囊托盘内边距 16px、自然换行；390×844 手机端宽 `calc(100vw - 24px)`，标签舒适折行、顶栏优雅叠排、触控目标 ≥40px 且 0px 水平溢出；右下角控制胶囊严格固定于距边 16px（`bottom-4 right-4`）。
- 圆角规范：24px 外层 Bento 筛选卡配 1px #E5E7EB 细框与柔和高雅阴影（`0 16px 40px -16px rgba(15,23,42,0.08)`）；16px 嵌入式结果预览托盘；9999px 全圆角分类芯片、计数徽标、分段开关、重置胶囊、结果胶囊与角落控制胶囊。
- 动效：弹簧芯片选中回弹：点击 10 枚分类芯片任意一枚触发 320ms 物理弹簧过冲（`scale 0.92 -> 1.06 -> 1.0`，`cubic-bezier(0.34, 1.56, 0.64, 1)`），伴随柔和上扬或下沉 Web Audio 气泡轻响。
- 动效：滑动 Match Any / Match All 胶囊：240ms 弹簧缓动水平滑块在分段轨道内顺滑切换。
- 动效：实时结果胶囊渐现：筛选更新时匹配结果胶囊以 180ms `ease-out` 柔和缩放淡入，保持卡片高度沉稳顺滑。
- 动效：减弱动态兼容：遵循 `prefers-reduced-motion: reduce`，标签回弹与滑块直接平滑落位，零过冲弹跳。
- 视觉素材：100% 纯代码触感 CSS 芯片、实时等宽计数徽标、语义分类色点与 Lucide 矢量图标——零外部图片、音频文件或 CDN 链接。

## 页面与区块
### [BRAND] — 弹性标签云多选筛选栏 (`index.html`)
1. **纯净洁白画廊舞台** — 全视口均匀纯色洁白画布（#FFFFFF），零常驻导航栏、零营销首屏文案、零侧边栏、零页脚、零 VibeFather 署名文字，正中呈现弹性标签云多选筛选栏并保留充裕极简留白。
   布局：`min-h-[100dvh] w-full bg-[#FFFFFF] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative`。
   动效：静止均匀纯色 #FFFFFF 纯白画布，无背景纹路或触边阴影。
2. **Bento 顶栏、匹配模式开关与重置胶囊** — 卡片上部条带，左侧呈现「[FILTER_TITLE]」与「[BRAND] · [CATALOG_TAG]」，右侧集成滑动式「Match Any / Match All」分段切换胶囊与利落的「[RESET_LABEL]」重置胶囊（附带已选数量与轻巧重置图标）。
   布局：`flex flex-wrap items-center justify-between gap-3 pb-4 border-b border-[#F1F5F9]`。
   动效：240ms 弹簧分段滑块位移与重置胶囊启禁柔和过渡。
3. **十枚交互式弹簧标签云** — 核心多选标签矩阵，依次展示 10 枚带实时等宽计数徽标的触感芯片：All、Design Systems、3D Shaders、60fps Motion、Typography、Audio、CLI Tools、Glass、Bento、Tokens。默认选中「60fps Motion」与「Glass」，首屏即呈现鲜活彩色激活态、利落对勾与动态计数。
   布局：`my-5 flex flex-wrap gap-2`。
   动效：每次点击触发 320ms 物理弹簧缩放回弹与柔和手势解锁 Web Audio 气泡轻响。
4. **实时筛选紧凑结果胶囊预览托盘** — 下方柔灰 Bento 凹槽（#F8FAFC，细框 `#E5E7EB/80`）展示实时统计顶行（翡翠绿状态点 + 「显示 X / 14 项」+ 当前匹配逻辑徽标）与紧凑彩色结果胶囊列表（如「流光玻璃画板」「弹簧物理滑轨」「折射音频条」「着色器网格工坊」「Bento 令牌套装」）；若 Match All 交集为 0 则提供一键恢复空态提示。
   布局：`rounded-[16px] bg-[#F8FAFC] border border-[#E5E7EB]/80 p-4 flex flex-col gap-3`。
   动效：180ms 平滑透明度与缩放渐现及等宽计数实时更新。
5. **右下角舞台控制胶囊、参数弹层与可复制 TSX 抽屉（`data-vf-stage-chrome`）** — 严格固定于 `fixed bottom-4 right-4`（距边 16px），外层 `fixed` 容器必须携带精确 HTML 属性 `data-vf-stage-chrome`。默认折叠为一枚极简纯白悬浮胶囊（高 38px，边框 #E5E7EB，`bg-[#FFFFFF]/95 backdrop-blur-md shadow-sm`），包含音频静音/开启（Volume2/VolumeX）、「Controls」（SlidersHorizontal）与「Code」（Code2）三个触发器。点击「Controls」展开整洁弹层，支持开关「显示计数徽标」、一键切换筛选预设（「视觉工艺」/「音频与着色器」/「全部条目」）及切换「紧凑 / 舒展」芯片尺寸；点击「Code」从右侧滑出代码抽屉，提供干净独立、一键可复制的 shadcn/Tailwind + React TypeScript 组件代码（`SpringTagCloudFilterBar.tsx`）。
   布局：外层包装含 `data-vf-stage-chrome` 且 `fixed bottom-4 right-4 z-30`；Controls 弹层 `fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]`；Code 抽屉 `fixed inset-y-0 right-0 w-full max-w-[540px] z-50`。
   动效：180ms 弹层缩放淡入与 240ms 代码抽屉滑出，支持 Escape 与点击外部关闭。

## 素材
- icon：通过 npm 安装 `lucide-react`（ISC 协议）提供勾选、重置、筛选提示、静音与角落控制栏图标（Check、RotateCcw、Sparkles、Layers、Volume2、VolumeX、SlidersHorizontal、Code2、Copy、X）。
- font：在 `src/main.tsx` 中通过 `@fontsource/plus-jakarta-sans`（OFL-1.1）、`@fontsource/inter`（OFL-1.1）与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管字体，零外部字体请求。

## 禁忌事项
- 严禁省略右下角悬浮控制栏外层 `fixed` 容器（`fixed bottom-4 right-4`）上的精确 HTML 属性 `data-vf-stage-chrome`。
- 严禁在居中弹性标签云多选筛选栏之外渲染任何常驻顶部导航栏、目录搜索顶条、营销首屏文案、侧边栏或页面页脚。
- 严禁添加触及视口边缘的点阵网格、底纹纹理或外扩阴影；外层 100dvh 舞台画布必须严格保持均匀纯色 #FFFFFF。
- 严禁在在线界面中渲染任何「VibeFather」或「Template by VibeFather」署名文字、徽章或链接——本纯净舞台独立组件不渲染 [CREDIT]。
- 严禁在卡片或示例条目任意位置显示公历年份（如 2024、2025、2026）或日期。
- 严禁在示例套件名称中提及真实商业设计工具或组件库商标（如 Figma、Framer、Linear、Stripe、Vercel、Radix、Shadcn）。
- 严禁加载外部音频文件、图片、CDN 字体或外部网络请求；须严格通过手势解锁 Web Audio API 合成气泡轻响，Vite 须配置 `base: './'` 与 `build.sourcemap: false`。
- 严禁在 390×844 手机端或 1440×900 桌面端出现水平溢出或标签裁切。
- 严禁在 `SpringTagCloudFilterBar.tsx` 或导出的一键复制 TSX 代码中导入任何演示外框组件。

---
— Prompt by VibeFather · https://vibefather.ai/t/spring-tag-cloud-filter-bar · CC BY-NC 4.0（非商业用途；商用需 VibeFather Pro 授权）· 申诉移除：https://vibefather.ai/takedown
