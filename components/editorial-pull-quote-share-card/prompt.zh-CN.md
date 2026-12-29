> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 大报编辑引文分享卡

请严格按照下方规范构建此站点。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程细节保持完全一致。

## 简介
面向 [BRAND] 的纯净画廊舞台（Pure Studio Stage）独立 UI 组件，居中置于均匀纯色温润典藏新闻纸画布（#F3EFE4）之上，全屏零常驻页头、零导航栏、零营销文案、零侧边栏与零页脚。舞台中央呈现一枚高工艺经典大报引文荧光划词与社交分享卡构建器，配传统纸媒双细线边框与浓郁活字铅墨排版（#151412）。核心交互支持点击引文中的任意单词切换真实斜角记号笔荧光高亮（首屏预设 4 个关键词已以暖琥珀荧光涂亮，开屏即具辨识度）、4 色大报荧光墨水色板切换（「琥珀 Amber」「鼠尾草绿 Sage」「深红 Crimson」「铅墨反白 Ink」）、字体排版切换（「经典衬线 Serif」/「现代编辑无衬线 Editorial Sans」）、实时可编辑引文与署名输入展开面板、一键复制 Markdown 引文按钮（保留 `**加粗高亮**` 语法）、真正离线本地 HTML5 Canvas 2 倍高清 PNG 分享卡下载按钮，以及轻柔的记号笔轻触 Web Audio 音效。静音开关、Controls 参数弹层（PNG 导出画幅 16:10 / 1:1 / 4:5、经典大报双细线开关、重置划词高亮）与可一键复制的 shadcn/Tailwind + React TypeScript 代码抽屉统一收纳于右下角一枚默认折叠的悬浮胶囊内，其外层 `fixed` 容器必须携带 `data-vf-stage-chrome` 属性。

- 目标受众：使用 React 与 Tailwind CSS 构建高转化可划词引文组件与纯前端社交分享卡的深度期刊媒体、专栏作者、评论人与前端开发者。
- 核心目标：在纯粹的 `#F3EFE4` 温润新闻纸画布中央呈现一枚令人过目难忘的大报编辑引文划词与分享卡组件，让经典双细线权威感、四色温润荧光划词、实时改写、一键复制 Markdown 与本地 2× Canvas 锐利出图如精装活版印制般趁手。
- 整体调性：经典纸媒大报权威感、温润新闻纸触感、克制编辑排版与零门槛创作者实用性。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、tailwindcss (MIT)、@tailwindcss/vite (MIT)、@fontsource/playfair-display (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`plugins: [react(), tailwindcss()]` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入自托管字体 `@fontsource/playfair-display`（500, 600, 700）、`@fontsource/inter`（400, 500, 600）与 `@fontsource/jetbrains-mono`（400, 500）；零外部 CDN 链接。
  - 组织清晰模块化目录：`src/content.ts`、`src/types/quote.ts`、`src/lib/markerAudio.ts`、`src/lib/renderQuotePng.ts`、`src/lib/exportTsx.ts`、`src/hooks/useReducedMotion.ts`、`src/components/EditorialPullQuoteCard.tsx`、`src/components/StageCornerChrome.tsx`、`src/components/ControlsPopover.tsx`、`src/components/CodeDrawer.tsx`、`src/App.tsx`、`src/main.tsx`、`src/index.css`。
  - 关键要求：将右下角悬浮控制胶囊外层容器（含静音开关、Controls 弹层触发器与 Code 抽屉触发器）固定定位于 `fixed bottom-4 right-4`（距边 16px），并务必在该外层 `fixed` 包装元素上标注精确 HTML 属性 `data-vf-stage-chrome`，以便卡片缩略图与悬停预览视频自动隐藏角落控制栏，同时在线演示保持 100% 可交互。
  - 关键要求：外层 100dvh 舞台视口严格保持均匀纯色 `#F3EFE4`！绝不在外层画布铺设全屏 SVG 噪点滤镜或暗角投影，确保舞台外围 100% 为纯正 `#F3EFE4` 温润新闻纸色。
  - 精雕居中大报卡片（`bg-[#FAF7F0]`，利落 `2px` 印刷纸转角，上下配 `#151412` 3px 粗线 + 1px 细线的经典大报双横线，左右衬以细腻 `#D8D1C2` 竖边线），顶部设报眉行（左侧 `[BRAND]`，右侧 `[MASTHEAD_TAG]`），正文配典雅大号起始引号与逐词交互引文（默认 `[DEFAULT_QUOTE]`，原句为「Clarity is never an accident of taste; it is the quiet discipline of removing what hesitates.」，首屏将 `quiet discipline of removing` 对应词索引预标为暖琥珀高亮，首帧即可展现招牌荧光划词工艺）。
  - 在卡片紧凑控制栏内置 4 枚大报荧光墨水色板胶囊：「琥珀 Amber」（默认激活：典藏暖金 `#F4D06F` 配 `#151412` 铅墨字）、「鼠尾草绿 Sage」（植萃灰绿 `#B9D4BE` 配 `#142318` 墨绿字）、「深红 Crimson」（朱砂玫瑰浅底 `#E9B4B2` 配 `#3B0D0C` 深墨字与 `#991B1B` 细下划线）、「铅墨 Ink」（经典活版反白 `#151412` 实底配 `#FAF7F0` 纸白字）。点击任意单词即可丝滑涂亮或取消高亮，并附简洁轻提示（「点击单词划重点」）。
  - 配利落分段排版切换器（「Serif」Playfair Display 衬线 vs「Editorial Sans」紧凑字距 Inter 编辑无衬线）与紧凑「编辑引文」开关按钮，点击平滑展开清爽的内联表单实时修改引文正文、作者姓名与头衔（静息首屏不臃肿）。
  - 在卡片底栏工整排布两项真正零后端实用导出按钮：（1）「复制 Markdown」将引文格式化为 `> "..."` 并将已划词片段自动包入 `**高亮词**`，附 `— [AUTHOR_NAME], [AUTHOR_ROLE] ([BRAND])`，经 `navigator.clipboard` 复制（含降级兜底与「已复制 MD」动效反馈）；（2）「下载 2× PNG」由 `src/lib/renderQuotePng.ts` 驱动，等待 `document.fonts.ready` 后在离屏 2 倍高清 HTML5 `<canvas>`（支持 16:10 1600×1000、1:1 1400×1400、4:5 1200×1500）上精准绘制典藏纸底、大报双细线、报眉索引、自动折行排版与每个标亮词背后的彩色荧光底块及署名，直接触发纯净 `.png` 本地下载（全部字体自托管，零 CORS 污染）。
  - 在 `src/lib/markerAudio.ts` 中纯用 Web Audio API 合成（零外部音频文件，严格由首次交互解锁）：点击单词高亮时合成柔和真实的毡头记号笔轻扫纸面声（1100Hz 带通滤波柔和噪声 38ms + 420Hz 温润木质轻点），切换色板与字体时发出温润按键轻响，复制 Markdown 或导出 PNG 时轻鸣双音确认提示，静音时彻底闭音。
  - 确保 `EditorialPullQuoteCard.tsx` 与 `StageCornerChrome` 彻底解耦，使代码抽屉可一键复制干净独立的 shadcn/Tailwind + React TypeScript 组件代码。

## 变量
- [BRAND] — 虚构大报刊物名（默认：「子午线评论报」）。展示在报眉栏与导出 PNG 卡片中的虚构报纸或期刊名。
- [MASTHEAD_TAG] — 刊期与专栏签（默认：「ISSUE XIV · DESIGN CRITICISM」）。等宽大写的精炼版面专栏标识（严禁公历年份）。
- [DEFAULT_QUOTE] — 默认精选引文（默认：「清晰从不是品味的偶然，而是删去犹豫之处的安静克制。」）。拆分为可逐词点击荧光标注或实时编辑的原创编辑金句。
- [AUTHOR_NAME] — 虚构专栏作者名（默认：「陈墨言」）。展示在大报署名栏中的虚构评论家姓名。
- [AUTHOR_ROLE] — 作者专栏头衔（默认：「首席设计评论人」）。紧随作者姓名之后的简短编辑职务。
- [CREDIT] — 在页脚保留细小的「Template by VibeFather」署名链接至 https://vibefather.ai/t/editorial-pull-quote-share-card（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、调性与结构改写全部标题、段落、标签与画面文案，同时完整保留布局、配色、字体与动效规范。
将全部文案、资源路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需改动组件即可快速替换。

## 设计规范
### 色彩
- 典藏新闻纸底 `#F3EFE4` — 100dvh 均匀纯色温润新闻纸画廊舞台画布
- 大报活版纸面 `#FAF7F0` — 精致抬升的引文印刷纸卡主体表面
- 活版铅墨黑 `#151412` — 主衬线引文铅墨、经典双细线与反白墨块高亮（对比度 >15.5:1）
- 旧账册 muted 墨 `#6B655B` — 报眉专栏签、划词提示与次级编辑元数据（对比度 >5.2:1）
- 新闻纸分栏细线 `#D8D1C2` — 柔和内部分栏线、工具栏接缝与次要按钮描边
- 大报朱红点缀 `#991B1B` — 装饰起始大引号、专栏红点与 Crimson 高亮下划线
- 琥珀荧光标记 `#F4D06F` — 默认暖金毡头记号笔划词色板
- 鼠尾草绿标记 `#B9D4BE` — 典藏植萃浅绿毡头记号笔划词色板
- 朱砂玫瑰标记 `#E9B4B2` — 克制朱红浅绯编辑划词色板

### 字体排版
- 经典大报引文（Serif 模式）与报头标题：Playfair Display (OFL)，字重 500/600/700
- 编辑无衬线模式（Editorial Sans）、作者署名、工具栏与抽屉界面：Inter (OFL)，字重 400/500/600
- 报眉专栏索引（`ISSUE XIV · DESIGN CRITICISM`）、标词计数与 TSX 代码：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距规范：全屏 100dvh 居中弹性画廊舞台，将一枚大报引文划词与分享卡构建器正中置于充裕 `#F3EFE4` 新闻纸留白中。桌面端卡宽 `clamp(540px, 48vw, 660px)`，内边距左右 28px、上下 26px，顶部与底部配经典大报双细线，引文行高 1.42，下方排布紧凑单行色板排版条与稳重导出底栏；390×844 手机端宽 `calc(100vw - 24px)`，色板优雅换行、触控热区 ≥40px 且 0px 水平溢出；右下角控制胶囊严格固定于距边 16px（`bottom-4 right-4`）。
- 圆角规范：2px 锐利活版纸张转角；3px 柔和记号笔高亮色块；2px 利落编辑工具栏开关；9999px 右下角控制胶囊。
- 动效：单词记号笔高亮：点击单个词语时在 180ms `cubic-bezier(0.22, 1, 0.36, 1)` 内平滑扫入高亮底色并伴随细微上浮。
- 动效：荧光色板切换：在 Amber、Sage、Crimson、Ink 之间切换时，全部高亮词在 220ms 内同步平滑过渡色彩。
- 动效：内联编辑器显隐：切换「编辑引文」时在 220ms 内柔和展开高度与透明度，避免舞台整体突兀跳动。
- 动效：减弱动态兼容：遵循 `prefers-reduced-motion: reduce`，高亮填色与模式切换即时清晰呈现。
- 视觉素材：100% 纯排版大报双细线、原创 SVG 编辑引号纹饰、本地 Canvas 2× PNG 渲染器与 Lucide 矢量图标——零外部图片或 CDN 链接。

## 页面与区块
### [BRAND] — 大报编辑引文分享卡 (`index.html`)
1. **温润新闻纸画廊舞台** — 全视口均匀纯色温润典藏新闻纸画布（`#F3EFE4`），零常驻导航栏、零营销首屏文案、零侧边栏、零页脚、零 VibeFather 署名文字，正中聚焦呈现唯一的大报编辑引文分享卡。
   布局：`min-h-[100dvh] w-full bg-[#F3EFE4] flex items-center justify-center p-3 sm:p-8 overflow-x-hidden relative`。
   动效：静止均匀纯色 `#F3EFE4` 纸质外围，绝无触边噪点或暗角叠层。
2. **大报报眉栏与经典双细线框** — 贯穿 `#FAF7F0` 纸卡顶部的经典报刊双横线（`border-t-[3px] border-[#151412]` 配合下方 3px 处 1px 平行细线），左侧以优雅小号大写衬线展示 `[BRAND]`，右侧展示 `[MASTHEAD_TAG]` 配 `#991B1B` 朱红专栏圆点。
   布局：`pt-2.5 pb-3 border-b border-[#D8D1C2] flex items-center justify-between gap-3`。
   动效：恒久沉稳的传统活版纸媒结构。
3. **交互逐词荧光划词引文与署名区** — 视觉核心区，以朱红装饰起始大引号引出经典 Playfair Display 衬线（或切换为 Inter 编辑无衬线）逐词交互引文。每个词均为可访问交互按钮，点击即涂亮或擦除所选记号笔荧光色（Amber / Sage / Crimson / Ink），首屏预标 4 词展示质感；下方配经典短破折号署名 `— [AUTHOR_NAME], [AUTHOR_ROLE]`、实时已标词数签及可折叠内联引文编辑区。
   布局：`py-6 sm:py-7 border-b border-[#D8D1C2] flex flex-col gap-5`。
   动效：180ms 逐词记号笔平滑上色与利落内联编辑器切换。
4. **荧光色板条、字体切换器与导出操作栏** — 引文下方两行紧凑印刷风工具区：上行排布 4 枚可点击荧光色板（「Amber」「Sage」「Crimson」「Ink」带激活外框）、分段字体切换（「Serif」/「Editorial Sans」）与「编辑引文」开关；底行锚定两枚核心分享动作：「复制 Markdown」（带「已复制 MD」状态反馈）与实底铅墨色「下载 2× PNG」按钮（本地 HTML5 Canvas 渲染高清分享图）。
   布局：`pt-4 flex flex-col gap-3.5`。
   动效：200ms 色板选中反馈、剪贴板复制确认动效与即时本地 PNG 下载提示。
5. **右下角舞台控制胶囊、参数弹层与可复制 TSX 抽屉（`data-vf-stage-chrome`）** — 严格固定于 `fixed bottom-4 right-4`（距边 16px），外层 `fixed` 容器必须携带精确 HTML 属性 `data-vf-stage-chrome`。默认折叠为一枚温润纸墨胶囊（高 38px，`border-[#151412]/18`，`bg-[#FAF7F0]/95 backdrop-blur-md text-[#151412]`），内置三个触发器：音频静音/开启（Volume2/VolumeX）、「Controls」（SlidersHorizontal）与「Code」（Code2）。点击「Controls」展开编辑参数弹层，支持选择导出 PNG 画幅（`16:10` 横卡、`1:1` 方卡、`4:5` 竖卡）、开关经典大报双细线与「重置划词高亮」；点击「Code」从右侧滑出代码抽屉，展示干净独立、一键可复制的 shadcn/Tailwind + React TypeScript 组件代码（`EditorialPullQuoteCard.tsx`）。
   布局：外层包装含 `data-vf-stage-chrome` 且 `fixed bottom-4 right-4 z-30`；Controls 弹层 `fixed bottom-[62px] right-4 w-[296px] max-w-[calc(100vw-24px)]`；Code 抽屉 `fixed inset-y-0 right-0 w-full max-w-[540px] z-50`。
   动效：180ms 弹层显隐与 240ms 代码抽屉滑出，支持 Escape 与点击外部关闭。

## 素材
- icon：通过 npm 安装 `lucide-react`（ISC 协议）提供荧光色板、编辑切换、复制/下载、静音与角落控制栏图标（Highlighter、Type、Pencil、Copy、Download、Check、Volume2、VolumeX、SlidersHorizontal、RotateCcw、Code2、X）。
- font：在 `src/main.tsx` 中通过 `@fontsource/playfair-display`（OFL-1.1）、`@fontsource/inter`（OFL-1.1）与 `@fontsource/jetbrains-mono`（OFL-1.1）自托管字体，零外部字体请求。

## 禁忌事项
- 严禁省略右下角悬浮控制栏外层 `fixed` 容器（`fixed bottom-4 right-4`）上的精确 HTML 属性 `data-vf-stage-chrome`。
- 严禁在居中大报编辑引文分享卡之外渲染任何常驻顶部导航栏、报社网站页头、营销首屏文案、侧边栏或页面页脚。
- 严禁在外层 100dvh 画布上铺设全屏纸纹噪点或边缘暗影；外层舞台必须严格保持均匀纯色 `#F3EFE4`。
- 严禁在在线界面中渲染任何「VibeFather」或「Template by VibeFather」署名文字、徽章或链接——本纯净舞台独立组件不渲染 [CREDIT]。
- 严禁在报眉、刊号或导出的 PNG 卡片任意位置显示公历年份（如 2024、2025、2026）或日历日期。
- 严禁使用真实报纸、杂志或出版平台商标（禁止 New York Times、New Yorker、Economist、Substack、Medium）。
- 严禁加载外部图片、音频文件或 CDN 字体；务必保证 2× PNG Canvas 导出 100% 使用本地自托管字体绘制，绝不触发 `canvas.toBlob` / `toDataURL` 跨域安全报错。
- 严禁在 390×844 手机端或 1440×900 桌面端出现工具栏裁切或水平溢出。
- 严禁在 `EditorialPullQuoteCard.tsx` 或导出的一键复制 TSX 代码中导入任何演示外框组件。

---
— Prompt by VibeFather · https://vibefather.ai/t/editorial-pull-quote-share-card · CC BY-NC 4.0（非商业用途；商用需 VibeFather Pro 授权）· 申诉移除：https://vibefather.ai/takedown
