> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 弹簧展开式 FAQ 手风琴

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色暖调典藏纸张画布（#F6F3EC）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚精致的编排风 SaaS FAQ 手风琴卡片：内置 5 个扎实具体的产品常见问题（初始加载默认展开第 01 项）、丝滑弹簧高度插值动画（基于真实阻尼物理测量或弹性缓动展开，零内容跳变）、利落旋转的几何加减号细线指示器、展开项左侧动态浮现的陶土红强调竖线，以及收纳于卡片顶栏内的紧凑实时关键词筛选框（带清空按钮）与双向联动「全部展开 / 全部收起」切换键，并配以轻柔的手势解锁 Web Audio 纸张微点击声效。静音开关、Controls 参数弹层（单开/多开模式、弹簧手感预设、重置）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：为定价页与产品落地页添置沉静、高转化编排风弹性 FAQ 手风琴的产品设计师、SaaS 创始人与前端工程师。
- 核心目标：在纯粹的 `#F6F3EC` 暖纸舞台中央交付一枚美术馆级暖调典藏 SaaS FAQ 手风琴，使首项默认展开的瞬间即呈现克制编排气质、丝滑弹簧高度插值、清脆几何加减号旋转、陶土红左侧强调线、行内即时筛选与轻柔纸响。
- 整体调性：暖调典藏纸张、克制瑞士编排字体、内敛书卷工艺感与清晰弹簧触感。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/fraunces (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/fraunces`（400, 500, 600）、`@fontsource/inter`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/faq.ts`、`src/lib/paperAudio.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/SpringHeight.tsx`、`src/components/PlusMinusGlyph.tsx`、`src/components/SpringFaqAccordion.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 外层 100dvh 舞台画布严格保持纯均匀实色 `#F6F3EC`，严禁出现覆盖视口边缘的大面积径向渐变、触边纸张噪点边框或暗角阴影！
  - 在 `src/content.ts` 中为 [BRAND] 编写 5 条扎实具体的 SaaS FAQ 问答（编号 01 至 05，每条含 `id`、`indexLabel`、`categoryTag`、`question`、`answer` 与 `keywords`）：01 席位与弹性用量计费且无隐性超额扣费、02 精细化工作区角色与 SSO 单点登录交接、03 零停机全量数据导出与无锁定迁移、04 预发环境自定义域名与多版本发布控制、05 SLA 可用性保障与工程师直连支持（引用 [SUPPORT_EMAIL]）。全程严禁出现任何公历年份（不得出现 2024/2025/2026）。
  - 初始加载严格默认展开第 01 项（`openIds = ['faq-1']`），默认处于多开模式，方便用户同时点开多条或顺畅点击「全部展开 / 全部收起」（并可在 Controls 中切换为单开模式）。
  - 在 `src/components/SpringHeight.tsx` 中采用真实 `requestAnimationFrame` 阻尼谐振弹簧物理引擎（按预设驱动刚度与阻尼：默认「丝滑」k=240/d=26、「利落」k=380/d=32、「编排」k=150/d=22），配合 `ResizeObserver` 实时测量内容高度，使展开与收起丝滑过渡且带细腻物理落位、零文字裁切，并在 `prefers-reduced-motion` 下即时切换。
  - 在 `src/components/PlusMinusGlyph.tsx` 中绘制清脆的 20px 几何双线 SVG 加减号：水平横线稳固不动，垂直竖线平滑旋转 90deg 并收缩融合至水平横线（利落加号变减号形变，1.5px 描边，展开时染为陶土红）。
  - 在每条手风琴行左侧渲染一条展开强调竖线（3px 圆角竖条，暖陶土红 `#B84A27`），展开时沿左边缘由 `scaleY(0)` 平滑舒展至 `scaleY(1)`，同步铺上柔和的 `#F8F5EE` 暖纸底色。
  - 在哑光象牙卡片顶部内置精致紧凑的卡片头工具栏：上方左侧为 Fraunces 衬线主标题「[CARD_TITLE]」与副标题「[CARD_SUBTITLE]」，右侧配实时状态计数胶囊（如「已展开 1 / 5」）；紧接下方排布单行紧凑工具条，左侧为行内实时筛选输入框（占位符「[FILTER_PLACEHOLDER]」，配放大镜图标、实时匹配标题/正文/标签，有输入时显示 X 清空按钮），右侧为清脆的「全部展开」/「全部收起」切换按钮。
  - 当筛选词未命中任何问题时，卡片内呈现优雅的行内空态提示，附一键「清空筛选」按钮恢复全部 5 条问答。
  - 在 `src/lib/paperAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由用户首次点击/按键手势解锁）：展开时触发极轻柔的典藏纸张微点击声（18ms 2.4kHz 带通滤波细微白/粉噪脉冲 + 轻盈 520Hz 阻尼微叩），收起时转为更温润的 390Hz 柔和落位声，点击全部展开/收起时发出克制清脆的双页轻拂声。
  - 确保 `SpringFaqAccordion.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉一键导出干净独立的 shadcn/Tailwind + React TypeScript 组件代码，并完整支持键盘无障碍操作（`Enter`/`Space`/`ArrowUp`/`ArrowDown`/`Home`/`End`）。

## 变量
- [BRAND] — 虚构 SaaS 产品名（默认：「云笺协作」）。用于页面标题、FAQ 正文答复与导出 TSX 文件头的虚构编排 SaaS 平台名。
- [CARD_TITLE] — 手风琴卡片主标题（默认：「常见问题解答」）。展示在居中 FAQ 卡片左上角的衬线主标题。
- [CARD_SUBTITLE] — 卡片副标题（默认：「计费透明度、工作区权限与数据可迁移性」）。紧贴主标题下方的简明副标题。
- [FILTER_PLACEHOLDER] — 行内筛选框占位符（默认：「筛选常见问题…」）。紧凑行内 FAQ 搜索输入框内的占位提示文案。
- [SUPPORT_EMAIL] — 虚构支持邮箱（默认：「hello@vellumcloud.example」）。在末条 FAQ 答复中提及的虚构工程支持邮箱。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/spring-expandable-faq-accordion（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

## 设计规范
### 色彩
- 暖调典藏纸 `#F6F3EC` — 默认 100dvh 均匀纯色画廊舞台画布
- 哑光象牙页 `#FCFBF8` — 居中编排风 FAQ 手风琴卡片表面与角落控制胶囊
- 柔暖亚麻晕 `#F7F3EA` — 展开行柔和底色渲染、行内筛选输入凹槽与切换按钮悬停填充
- 暖石灰细线 `#E4DDD0` — 1px 卡片外框、行间细分割线与筛选框边线
- 意式浓缩墨 `#1E1B18` — Fraunces 卡片主标题、问题标题与激活态控件文字（对比度 >14:1）
- 柔褐副墨色 `#5E574E` — 展开答复正文、卡片副标题与次级辅助信息（对比度 >6.2:1）
- 焦赭陶土红 `#B84A27` — 展开行左侧强调竖线、展开态几何加减号、焦点环与命中关键词高亮
- 暖陶淡釉底 `#F3E4DC` — 展开行分类标签柔暖底色与搜索命中词底纹
- 典藏石编号 `#8B8276` — 等宽 01–05 行序号、折叠态几何符号描边与搜索图标
- 鼠尾草确认绿 `#2E6F56` — TSX 复制成功确认态与音频激活指示圆点

### 字体排版
- 卡片标题与表现力编排序号：Fraunces (OFL)，字重 400/500/600
- FAQ 问题标题、答复正文、筛选输入框与 Controls 界面：Inter (OFL)，字重 400/500/600
- 01–05 行序号、展开计数读数、分类标签与 TSX 代码：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距规范：全屏 100dvh 居中弹性画廊舞台，将一枚编排风 FAQ 卡片正中置于充裕的 `#F6F3EC` 暖纸留白之中。桌面端卡片宽 `clamp(540px, 46vw, 660px)`，顶栏内边距 28px，行内水平 20px / 垂直 18px 内边距，行内筛选框与展开按钮间距 12px，每条手风琴触发器、清空按钮与批量开关触控热区均 ≥44px；390×844 手机端宽 `calc(100vw - 24px)`、卡片内边距 18px、工具栏按需优雅堆叠、0px 水平溢出；右下角控制胶囊严格固定于距边 16px（`bottom-4 right-4`）。
- 圆角规范：哑光象牙外壳 20px 圆角配 1px 暖石灰细线与温润柔和环境投影；行内筛选框与全部展开按钮 12px 圆角；分类标签 6px 圆角；左侧强调竖线端帽、展开计数胶囊与右下角控制胶囊均为 9999px 全圆角。
- 动效：弹簧高度插值：`requestAnimationFrame` 阻尼谐振弹簧（默认「丝滑」k=240, d=26）丝滑展开与收起每条答复面板，同步透明度与微位移落位（8px 至 0px），零子元素裁切。
- 动效：旋转几何加减号：260ms `cubic-bezier(0.22, 1, 0.36, 1)` 垂直竖线旋转 90deg 并收缩融入水平横线，颜色由 `#8B8276` 平滑过渡为 `#B84A27`。
- 动效：左侧激活强调竖线：240ms `cubic-bezier(0.22, 1, 0.36, 1)` 以行中点为基准 `scaleY(0 -> 1)` 展开，同步 200ms 柔暖亚麻行底色过渡。
- 动效：批量全部展开 / 全部收起错峰波浪：每行错开 35ms 依次触发弹簧展开，如典藏书页舒展而非机械突跳。
- 动效：减弱动态兼容：遵循 `prefers-reduced-motion: reduce`，高度、强调竖线与加减号即时落位并保持干净透明度切换。
- 视觉素材：100% 纯代码编排字体、清脆几何 SVG 加减号细线图形、暖调典藏 CSS 层次深度与 Lucide 矢量图标——零位图图片、外部字体或远程网络 URL。

## 页面与区块
### [BRAND] — 弹簧展开式 FAQ 手风琴 (`index.html`)
1. **暖调典藏纸舞台** — 全视口均匀纯色暖调典藏纸画布（`#F6F3EC`），零常驻导航栏、零营销首屏文案、零侧边栏、零页脚、零 VibeFather 署名文字，正中聚焦呈现唯一的弹簧展开式 FAQ 手风琴卡片并保留充裕画廊留白。
   布局：`min-h-[100dvh] w-full bg-[#F6F3EC] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative`。
   动效：静止均匀纯色 `#F6F3EC` 画廊舞台，边缘零大范围渐变或暗角。
2. **编排风卡片顶栏、行内筛选与批量开关** — 居中 `#FCFBF8` 哑光象牙卡片顶部内区。上行左侧排布 Fraunces 衬线标题「[CARD_TITLE]」与柔褐副标题「[CARD_SUBTITLE]」，右侧配等宽状态胶囊（「已展开 1 / 5」）；紧接下方为紧凑单行工具条，组合行内实时筛选输入框（占位符「[FILTER_PLACEHOLDER]」，含搜索图标与清空 X 键）与触感「全部展开 / 全部收起」切换按钮，当可见项全部展开时自动反转文案。
   布局：`px-5 pt-6 pb-4 sm:px-7 sm:pt-7 sm:pb-5 border-b border-[#E4DDD0]`；工具条 `mt-4 flex flex-col sm:flex-row items-stretch sm:items-center gap-2.5`。
   动效：筛选框聚焦环（`#B84A27/30`）平滑显现，批量按钮按压呈现 `scale(0.98)` 触感反馈。
3. **5 项弹簧手风琴列表与左侧激活强调线** — 五条以 `#E4DDD0` 细线分隔的编排风 SaaS FAQ 行，初始加载默认展开第 01 项：（01）「按席位计费如何应对团队季节性人员增减？」、（02）「是否支持强制 SSO 登录与按角色划分的审核审批？」、（03）「若未来迁移工作区，全量数据导出有多彻底？」、（04）「预发布环境是否支持访问密码保护与绑定自定义域名？」以及（05）「我们能获得怎样的 SLA 可用性保障与工程师直连支持？」（引用 `[SUPPORT_EMAIL]`）。每行展示 JetBrains Mono 序号（01–05）、利落问题标题、轻量主题标签与右侧旋转几何加减号指示器；展开行显示 3px 焦赭陶土红（`#B84A27`）左侧强调竖线、柔暖 `#F7F3EA` 底色渲染与丝滑弹簧插值正文。
   布局：`divide-y divide-[#E4DDD0]`；每行 `relative pl-5 pr-5 sm:pl-7 sm:pr-7 transition-colors`，左侧 3px 竖向强调条 `inset-y-3 left-0 rounded-r-full`。
   动效：`requestAnimationFrame` 阻尼谐振弹簧高度插值、260ms 旋转几何加减号形变、240ms 左侧强调竖线 `scaleY` 显现与轻柔手势解锁 Web Audio 纸张微点击音效。
4. **右下角舞台控制胶囊、参数弹层与可复制 TSX 抽屉（`data-vf-stage-chrome`）** — 严格固定于 `fixed bottom-4 right-4`（距边 16px），外层 `fixed` 容器必须携带精确 HTML 属性 `data-vf-stage-chrome`。默认折叠为一枚极简哑光象牙胶囊（高 38px，边框 `#E4DDD0`，`bg-[#FCFBF8]/95 backdrop-blur-md`），包含三个触发器：纸张点击音静音/开启（Volume2/VolumeX）、「Controls」（SlidersHorizontal）与「Code」（Code2）。点击「Controls」展开紧凑典藏参数弹层，支持切换展开模式（「多开」与「单开」）、弹簧手感（「丝滑」「利落」「编排」）以及「重置默认」；点击「Code」从右侧滑出代码抽屉，展示干净独立、一键可复制的 shadcn/Tailwind + React TypeScript 组件代码（`SpringFaqAccordion.tsx`）。
   布局：外层包装含 `data-vf-stage-chrome` 且 `fixed bottom-4 right-4 z-30`；Controls 弹层 `fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]`；Code 抽屉 `fixed inset-y-0 right-0 w-full max-w-[540px] z-50`。
   动效：180ms 弹层缩放淡入与 240ms 右侧代码抽屉滑入，支持 Escape 与点击外部关闭。

## 素材
- icon：通过 npm 安装 `lucide-react`（ISC 协议）提供筛选搜索、清空、全部展开/收起与角落控制栏图标（Search、X、ChevronsUpDown、ChevronsDownUp、SlidersHorizontal、Volume2、VolumeX、Code2、Copy、Check、RotateCcw）。
- font：在 `src/main.tsx` 中通过 `@fontsource/fraunces`（OFL-1.1）、`@fontsource/inter`（OFL-1.1）与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管字体，零外部字体请求。

## 禁忌事项
- 严禁省略右下角悬浮控制栏外层 `fixed` 容器（`fixed bottom-4 right-4`）上的精确 HTML 属性 `data-vf-stage-chrome`。
- 严禁在居中 FAQ 手风琴卡片之外渲染任何常驻顶部导航栏、营销首屏文案、侧边栏或页面页脚。
- 严禁在 `#F6F3EC` 暖调典藏纸舞台边缘绘制全屏径向渐变、触边噪点边缘或暗色暗角；视口外围必须严格保持均匀纯色 `#F6F3EC`。
- 严禁在在线界面中渲染任何「VibeFather」或「Template by VibeFather」署名文字、徽章或链接——本纯净舞台独立组件不渲染 [CREDIT]。
- 严禁在界面文案或 FAQ 答复中显示任何公历年份（如 2024、2025、2026）或绝对日历日期。
- 严禁使用真实 SaaS 品牌名、第三方商标或抄袭既有 FAQ 文案。
- 严禁加载外部音频文件、CDN 字体或外部网络请求；纸张微点击音效须纯由手势解锁的 Web Audio API 合成，字体本地打包，Vite 须配置 `base: './'` 与 `build.sourcemap: false`。
- 严禁出现展开正文裁切、生硬高度跳变，或 390×844 手机端及 1440×900 桌面端水平溢出。
- 严禁在 `SpringFaqAccordion.tsx` 或导出的一键复制 TSX 代码中导入任何演示外框组件。

---
— Prompt by VibeFather · https://vibefather.ai/t/spring-expandable-faq-accordion · CC BY-NC 4.0（非商业用途；商用需 VibeFather Pro 授权）· 申诉移除：https://vibefather.ai/takedown
