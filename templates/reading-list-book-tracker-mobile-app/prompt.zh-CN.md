> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 阅读清单书籍追踪移动应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款温暖、响应式的零边框阅读清单与阅读进度追踪 PWA，名为 [BRAND]，专为 [READER_NAME] 量身打造。将自定义 SVG 字体风格的书脊与精装书艺术，与轻松的页数记录、交互式阅读目标圆环（[YEARLY_GOAL] 本书目标）、已保存段落/引文卡片、书架筛选（包括 [FAVORITE_SHELF]）以及即时离线 localStorage 持久化相结合。

- 受众：日常读者、非虚构学习者，以及寻求平静、无干扰个人图书馆追踪器的读书会成员。
- 目标：让记录页数、捕捉喜爱的段落以及挑选下一本书，感觉就像把布质书签滑入精装书卷一样令人满足。
- 基调：文学性、温暖、平静且富有触感——没有嘈杂的社交指标或算法杂乱内容。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/newsreader（OFL-1.1）、@fontsource/plus-jakarta-sans（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 始终输出相对的 ./assets/... 路径
  - 在 src/main.tsx 中导入 @fontsource/newsreader（400、500、600、700、italic）、@fontsource/plus-jakarta-sans（400、500、600、700）和 @fontsource/jetbrains-mono（400、500）
  - 将预填充的虚构图书目录、已保存的引文、阅读会话和书架预设存储在 src/content.ts 中，并将 localStorage 持久化封装在 src/storage.ts 中
  - 绝不要绘制假的手机边框或设备框架——渲染全出血响应式 PWA 布局，在 <768px 移动端使用固定底部标签栏，在 >=768px 桌面端使用清晰的 240px 左侧书布导航栏 + 多列工作区

## 变量
- [BRAND] — 阅读记录应用名称（默认："FolioShelf"）。虚构的个人图书应用名称
- [READER_NAME] — 读者名字（默认："Clara"）。个性化问候语中的名字
- [YEARLY_GOAL] — 年度阅读目标数量（默认："24"）。阅读目标圆环显示的数字目标
- [FAVORITE_SHELF] — 精选自定义书架标签（默认："Essays & Craft"）。自定义标签/收藏书架
- [DAILY_TARGET] — 每日阅读节奏目标（默认："25 min / day"）。显示在连续阅读小部件上
- [CREDIT] — 在页脚保留一个小号 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/reading-list-book-tracker-mobile-app（默认：是；删除此行即可移除）

页面与区块（Pages & Sections）下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色
- 暖亚麻色（Warm Linen）`#F6F1E7` — 主全出血阅读画布背景
- 奶油纸色（Cream Paper）`#FFFDF8` — 悬浮书籍卡片、引文页和模态抽屉
- 深森林布色（Deep Forest Cloth）`#1B4332` — 主品牌强调色、活动导航栏胶囊、主按钮和目标环填充
- 书脊朱红色（Spine Vermilion）`#C84B31` — 次级触感书签强调色、连续阅读火焰徽章和当前页滑块拇指
- 芥末书签色（Mustard Bookmark）`#D4A017` — 星级评分、引文高亮条和里程碑强调色
- 炭墨色（Charcoal Ink）`#1E2421` — 主衬线标题和清晰正文排版
- 石灰色（Stone Muted）`#5C645E` — 作者姓名、页数和阅读速度标签
- 装订线色（Bookbinder Rule）`#E3DAC9` — 细线边框和书架分隔线

### 排版
- 书名、保存的引文和欢迎展示：Newsreader（OFL），字重 400/500/600/700
- UI 控件、书架和会话日志：Plus Jakarta Sans（OFL），字重 400/500/600/700
- 页数、百分比和连续阅读计数器：JetBrains Mono（OFL），字重 400/500

### 布局与动效
- 间距：响应式 3 断点 PWA 外壳：<768px 全出血移动应用，带粘性头部、触控友好的 64px 底部标签栏（>=44px 点击目标）和上滑抽屉；>=768px 240px 左侧边栏栏 + 宽敞的主阅读桌和实时书籍检查器。
- 圆角：10px 清晰精装卡片、4px 书封圆角带微妙书脊凹槽阴影，以及 999px 筛选芯片。
- 动效：记录新页数时平滑的 SVG 圆形进度环动画（在 prefers-reduced-motion 下即时）
- 动效：悬停时 SVG 布面书封的触感抬升，以及记录页数或添加新书名时清晰的上滑抽屉
- 图像：为每本虚构书籍精心定制的 SVG 编辑精装书封（独特的布色、箔式几何图案、书脊折痕和衬线标题排版）——零外部封面 URL 或损坏的库存图片。

## 页面与区块
### [BRAND] — 阅读清单与图书追踪器（`index.html`）
1. **自适应 PWA 导航（移动端底部标签栏 / 桌面端左侧导航栏）** — 4 个清晰的目的地：1) 正在阅读（当前书桌 + 快速页码记录器），2) 书库（所有书架：正在阅读、接下来读、已读完、[FAVORITE_SHELF]），3) 摘录（收藏的段落与页边笔记），4) 统计（阅读目标圆环、每周页数图表、类型分布）。常驻的“+ 添加图书”操作按钮会打开一个简洁的创建抽屉，可直接将新书添加到 localStorage。
   布局：在 <768px 移动端为固定的 4 标签底部栏；在 >=768px 桌面端为常驻的 240px 深森林布（Deep Forest Cloth）点缀侧边栏，无任何虚假设备边框。
2. **视图 1 — 阅读书桌与实时页码进度记录器** — 以紧凑的顶部遥测条（Telemetry Strip）欢迎 [READER_NAME]：年度目标圆环（例如，已完成 14 / [YEARLY_GOAL] 本书）、12 天阅读连续记录徽章（[DAILY_TARGET]），以及本月记录的总页数。下方是精选的“正在阅读”卡片组（3 本完全虚构的写实书籍，配有自定义 SVG 布面封面、当前页 / 总页数进度条，以及直接的“+15 页”快速递增按钮，外加一个“记录会话”模态滑块，可更新页数、自动将已完成的书籍提升为“已读完”并弹出低调的庆祝提示，同时记录阅读分钟数）。
   布局：桌面端顶部为 3 卡片紧凑 KPI 条，下方是丰富的“正在阅读”主视觉卡片堆叠 + 右侧快速会话记录 / 接下来读预览。
3. **视图 2 — 完整书库与书架筛选网格** — 预置 12 本完全原创的虚构书籍，涵盖文学小说、建筑与工艺、科学随笔和传记。包含实时搜索输入框、书架状态标签（“全部”、“阅读中”、“接下来读”、“已读完”、“[FAVORITE_SHELF]”），以及“网格 / 书脊书架”视觉视图切换器（书脊书架会将书籍像触感木制书架一样直立并排显示！）。点击任意书籍会打开其图书详情面板，用户可在其中更新状态、设置 1–5 芥末黄书签（Mustard Bookmark）星级评分、调整页码进度，或删除/编辑笔记。
   布局：筛选工具栏 + 响应式 3–4 列书籍封面网格（或水平木制书脊书架视图），并带有交互式详情检查器。
4. **视图 3 — 已保存摘录与页边笔记** — 6 条预存书籍段落的编辑式画廊，样式如奶油色索引卡，带有芥末黄书签（Mustard Bookmark）左侧竖线、Newsreader 斜体排版、书名、页码引用和主题标签。包含一个“+ 保存段落”表单抽屉，可关联书库中的任意书籍，以及一键“复制摘录”按钮。
   布局：桌面端为 2 列瀑布流式索引卡网格，移动端为单列阅读流。
5. **视图 4 — 个人阅读分析与目标编辑器** — 通过自定义 SVG 图表纯离线可视化阅读节奏：1) 可调整的年度目标圆环（用户可实时增减其 [YEARLY_GOAL]），2) 14 天每日页数垂直条形图，采用深森林布（Deep Forest Cloth）与书脊朱红（Spine Vermilion），3) 类型分布水平堆叠条形图，4) 阅读速度摘要（平均页数/天、完成当前书籍的预计天数、导出书库 JSON 备份按钮）。
   布局：2x2 宽敞的编辑式分析便当网格。

## 资产
- 字体：通过 @fontsource/newsreader、@fontsource/plus-jakarta-sans 和 @fontsource/jetbrains-mono 自托管
- 图标：lucide-react（ISC 许可证），用于书架标签页、书签、星标、计时器和抽屉控件
- 图像：定制专属 SVG 布面精装书封面和木质书脊书架插画，完全以代码渲染，零外部 URL

## 不要做
- 始终在 vite.config.ts 中设置 base: './'，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不要使用绝对路径 /assets/...）。
- 绝不要在 PWA 周围绘制假的手机边框或设备外框——浏览器视口本身就是应用。
- 不要后端、外部书籍封面 API（不要 OpenLibrary/Google Books 热链）、CDN 脚本或 Google Fonts 链接——将所有书籍、进度更新、引文和目标持久化在 localStorage 中。
- 生产构建中不要 source map（build.sourcemap: false），并将 dist/ 保持在 20 MB 以下。
- 绝不要引用真实的书籍追踪品牌或受版权保护的书籍标题（不要 Goodreads、StoryGraph、Kindle、Libby、Audible 或真实畅销书——虚构 12 本令人难忘的虚构书籍和作者）。
- 绝不要在阅读目标、日志或页脚中显示具体的日历年（使用 'This Year Goal'、'This Month'、'Last 14 Days'）。
- 绝不要加载到空书库；始终附带丰富逼真的预填充书籍、进度和引文，在 390x844 移动端零水平溢出，零控制台错误。

---
— Prompt by VibeFather · https://vibefather.ai/t/reading-list-book-tracker-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
