> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 看板项目板应用

请严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为规划 [PROJECT] 的团队打造一款名为 [BOARD] 的单页项目看板。包含四列；支持在列间拖拽卡片（手写指针事件拖放）或通过键盘菜单移动；点击卡片可在详情弹窗中编辑全部字段；支持按搜索词、标签或逾期状态筛选；支持在列内直接新增卡片；所有状态持久化至 `localStorage`，并通过「重置看板」恢复示例数据。整站仅有一个页面 `index.html`，所有数据均不离开浏览器。

- 目标受众：3–5 人虚构小团队，以及任何希望一周事项一目了然的用户：看板必须在五秒内看懂全局，且绝不丢失卡片。
- 目标：让计划显得井然有序、尽在掌控。十秒内访客便能拖拽卡片感受顺滑物理手感；一分钟内打开卡片、勾选子任务并筛选出逾期事项。
- 语气风格：同事间轻松自然的口吻：卡片标题采用简短祈使句，空白列附带一句温和的小幽默。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `'motion/react'` 导入）(MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/bricolage-grotesque (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置说明：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目（如最新模板升级了主版本则锁定对应版本），只保留一个真实 HTML 页面：`index.html`（入口为 `src/main.tsx`）。
  - `vite.config.ts`：`base: './'`，`plugins: [react()]`，`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。切勿将 `src/` 复制到 `dist/` 中。
  - 通过 PostCSS 接入 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 的 `theme.extend.colors` 中以 kebab-case 键名注册「设计规范」中的全部颜色（`board`、`panel`、`card`、`line`、`ink`、`softink`、`spruce`、`spruce-deep`、`spruce-mist`、`clay`、`ochre`、`plum`、`moss`、`slateink`、`good`），配置 `fontFamily`：`display: ['Bricolage Grotesque Variable', 'system-ui', 'sans-serif']`、`sans: ['Inter Variable', 'system-ui', 'sans-serif']`。将 `borderRadius.DEFAULT` 设为 `12px`，并添加 `maxWidth: { shell: '1480px' }`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource-variable/bricolage-grotesque'` 和 `'@fontsource-variable/inter'`；在入口文件中引入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（看板标题、团队成员、标签集合、内置初始卡片与全部文案，完整类型定义——卡片结构：`{ id, title, desc, labels: string[], due: 'today'|'tomorrow'|'in 3 days'|'next week'|null, done?: boolean, assignees: string[], checks: { text, done }[] }`）、`src/lib/brand.ts`（`boardSlug` 为 `[BOARD]` 转小写并将连续非字母数字字符替换为 `'-'`，`storageKey = boardSlug + ':board'`）、`src/lib/storage.ts`（使用 `try/catch` 包裹的安全 `localStorage` 读写）、`src/lib/due.ts`（基于固定演示“今日”锚点计算的 `dueSort` 与逾期标识——看板内置各卡片是否逾期的静态参考状态，无需依赖系统实时时钟，每张卡片的逾期状态直接作为其数据属性存在）。
  - 状态管理：`src/store/board.ts` 是一个基于 `useSyncExternalStore` 的轻量外部 store，保存 `{ columns: { id: 'backlog'|'week'|'progress'|'done', cardIds: string[] }, cards: Record<id, Card>, filters: { q, labels: string[], overdueOnly } }`，并以 `storageKey` 持久化；提供动作：`moveCard`、`addCard`、`updateCard`、`deleteCard`（附带撤销数据载荷）、`toggleCheck`、`resetBoard`。
  - 拖放逻辑位于 `src/lib/dnd.ts` 与 `src/components/Board.tsx`：基于 Pointer Events 手写实现（在卡片拖拽手柄上触发 `pointerdown` → 调用 `setPointerCapture`，`pointermove` 更新固定定位的幽灵卡片，使用 `getBoundingClientRect` 对各列矩形区域进行碰撞命中检测，`pointerdrop` 提交 `moveCard`）。拖拽过程中：幽灵卡片倾斜 `2deg` 并浮现柔和阴影；悬停目标列铺上一层云杉雾色（Spruce Mist）且边缘微亮；原位置保留 1px 线框（Line）占位符。指针靠近边缘时横向自动滚动看板。触控模式下必须按住拖拽手柄才触发拖拽，以免与页面滚动冲突。在 `prefers-reduced-motion` 下幽灵卡片跟随移动但不倾斜、无阴影（放置时无动画）。按下 Escape 取消当前拖拽。
  - `src/components/` 中的组件：`Topbar.tsx`（`Wordmark`、`ResetButton`）、`FiltersBar.tsx`（`SearchInput`、`LabelChip`、`OverdueToggle`）、`Board.tsx`（`Column.tsx` 内含 `ColumnHeader.tsx`、`Composer.tsx`、`CardTile.tsx` 以及 `DueChip.tsx`、`LabelDot.tsx`、`AssigneeDots.tsx`、`CardMenu.tsx`）、`CardModal.tsx`（`TitleField.tsx`、`DescField.tsx`、`LabelPicker.tsx`、`DuePicker.tsx`、`CheckList.tsx`）、`Toasts.tsx`。由 `src/pages/BoardPage.tsx` 统一组合。
  - `CardTile`：卡片底色，14px Inter 500 标题（最多 2 行截断），一行标签圆点 `LabelDots`（8px 圆点带 `title` 提示），底部行包含 `DueChip`（等宽感 11px；逾期用陶土色 Clay，即将到期用赭黄色 Ochre，已完成用苔藓绿 Moss 加删除线）+ 子任务计数（如「2/5」）+ 负责人圆点 `AssigneeDots`（18px 首字母圆点，略微重叠，最多显示两个，超出显示 `+N`）。悬停上浮 2px；拖拽手柄（`GripVertical`）悬停显示，触控设备上常显。
  - `CardMenu`：卡片上的小型下拉菜单（`ChevronDown` 触发）：「打开卡片」、「左移一列」、「右移一列」、「删除」。所有操作均提供完整键盘路径。
  - `CardModal`：遮罩层上的 560px 居中面板；启用焦点陷阱；Escape 关闭；各字段失焦即时保存并显示柔和的已保存对勾；`CheckList` 勾选时呈现删除线动画；点击删除后弹出 3 秒撤销提示条（Toast），超时前可撤销。
  - `Composer`：每列底部的「+ 添加卡片」幽灵行，点击后行内展开标题输入框及「添加 / 取消」按钮（按 Enter 添加并保持输入框打开以便连续录入下一张卡片）。
  - 按「素材」要求创建 `public/favicon.svg`。`index.html`：设置 `lang="zh-CN"`（英文版 `lang="en"`），`<meta name='theme-color' content='#EFEAE0'>`，`<link rel='icon' href='./favicon.svg' type='image/svg+xml'>`，`<title>[BOARD] — 看板</title>`。
  - 按「素材」要求在项目根目录编写 `ASSETS.md`。
  - `dist/` 仅包含 `index.html`、带哈希的 JS/CSS、woff2 字体文件与 `favicon.svg`，总大小控制在 4 MB 以内。

## 变量
- [BOARD] — 看板名称（默认：「手冲壶上新」）。虚构的看板/项目名称，用于顶部字标、`title` 标签与 `localStorage` 键名。绝不使用真实产品或公司名。
- [PROJECT] — 规划事项（默认：「一场小而美的厨具新品发布」）。简短具体的项目短语，用于重写顶栏副标题、全部卡片标题与子任务，使整块看板贴合该主题。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/kanban-project-board-app（默认：保留；删除此行即可移除）

下方「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与画面内容——保持相近的篇幅、语气与结构。布局、配色、字体与动效保持原样不变。
将所有文案、图片路径与链接集中保存在一个内容文件（例如 `src/content.ts`）中并按区块索引，以便日后无需改动组件即可替换内容。

## 设计规范
### 配色
- 暖纸底色 `#EFEAE0` — 页面背景——温润纸张质感。
- 列面板底 `#FBF9F4` — 各列背景色。
- 卡片纯白 `#FFFFFF` — 卡片、详情弹窗与新增输入区。
- 细线灰米 `#E2DCCE` — 1px 极细线：列边框、分隔线、拖拽占位轮廓。
- 墨黑 `#22201B` — 标题、正文与图标。
- 柔墨灰 `#6B665B` — 计数、提示、空状态与占位符文字。
- 云杉绿 `#3E6B5A` — 唯一主强调色：按钮、列计数胶囊、焦点环、拖拽微光。
- 深云杉绿 `#2F5346` — 主按钮悬停与按下状态。
- 云杉雾 `#E3EBE6` — 拖拽悬停列的底色洗染、已选中标签胶囊。
- 陶土红 `#C0603A` — 标签 1 与逾期胶囊。
- 赭黄 `#C9931B` — 标签 2 与临期胶囊。
- 梅子紫 `#8B5CB8` — 标签 3。
- 苔藓绿 `#7B8F4A` — 标签 4 与已完成状态。
- 青灰墨 `#10201A` — 云杉绿填充上的深色文字。
- 翠绿 `#4E8D5B` — 成功提示条与已保存对勾。

### 字体排印
- 展示标题：顶栏字标、列标题、弹窗标题——温润而带一丝巧思的 Bricolage Grotesque：Bricolage Grotesque (OFL)，字重 400/600
- 正文与界面：卡片标题、正文、按钮、截止标签——Inter：Inter (OFL)，字重 400/500/600

### 布局与动效
- 间距：8px 基准单位。外框最大宽度 1480px，内边距 28px（视口小于 900px 时为 16px）。看板列最小宽度 300px，列间距 20px，超出时横向滚动；列头高 40px；卡片纵向间距 12px；卡片内边距 14px。字号层级：字标 20px Bricolage 600；列标题 15px Bricolage 600 配类等宽计数胶囊；卡片标题 14px Inter 500；提示文字 12.5px 柔墨灰；截止标签 11px 600 等宽数字。按钮高 36px，Inter 600 13px，主按钮为云杉绿底配纯白字，幽灵按钮为 1px 细线边框。输入框高 38px，纯白底、1px 细线边框，聚焦时云杉绿边框加 2px 外扩焦点环。全局焦点态：2px 云杉绿轮廓，偏移 3px。
- 圆角：看板列与弹窗 12px；卡片、新增框与按钮 10px；胶囊标签、圆点与提示条 999px。
- 动效：缓动曲线：卡片落位采用弹簧物理（stiffness 320, damping 28）；其余交互使用 `--ease-out: cubic-bezier(0.22, 0.61, 0.36, 1)`。整体手感如同纸片滑过毛毡——利落轻快，回弹过冲不超过 2%。
- 动效：拖拽过程：幽灵卡片在 120ms 内抬起（缩放 1.02、倾斜 2deg、柔和阴影）；悬停目标列在 120ms 内染上云杉雾底色；松手落位以弹簧曲线在 200ms 内安定；空出的原槽位占位框渐现。
- 动效：初次加载：各列以 60ms 间隔依次上浮 10px 显现；列内卡片以 25ms 错峰入场。
- 动效：卡片微交互：悬停 120ms 上浮 2px；拖拽手柄渐显；勾选子任务在 180ms 内划出删除线并轻弹更新计数。
- 动效：通过菜单移动：卡片以 260ms 弹簧布局动画平滑滑入新列——与拖拽落位共用同一提交路径。
- 动效：筛选过滤：不匹配的卡片在原地 160ms 内淡出至 22% 不透明度并下沉 2px——绝不重排消失；列计数保持诚实显示（例如「显示 3 / 7」）。
- 动效：详情弹窗：遮罩 160ms 淡入；面板以弹簧从 0.97 缩放至 1；按 Escape 反向收起。
- 动效：提示条（Toasts）：180ms 上浮 8px 出现，附带 3 秒自动消失进度条；点击撤销立即生效。
- 动效：`prefers-reduced-motion: reduce` 模式下：幽灵卡片取消倾斜与阴影，关闭布局滑行（卡片直接跳转），关闭错峰入场；筛选依然保留淡化提示；全部功能完整可用。在 `index.css` 中结合 CSS `@media` 与 Motion 的 `useReducedMotion` 实现。
- 图像风格：不使用实拍照片、真人头像或品牌标志：负责人以首字母圆点呈现，标签以彩色圆点呈现，所有图标均来自 lucide 或内联 SVG。图标仅使用 `lucide-react`，统一描边宽度 1.75。

## 页面与区块
### 看板（`index.html`）
1. **内容文件与文案规则** — 下方所有文案均基于默认值编写（`[BOARD]` = 手冲壶上新，`[PROJECT]` = 一场小而美的厨具新品发布）。将全部文案、成员、标签与卡片存入 `src/content.ts` 并由此渲染。若变量发生变化，请重写所有卡片标题、描述、子任务及顶栏简介，使其具体真实地贴合对应项目，同时保持相同结构与数量（4 列；共 11 张卡片——待办池 3 张、本周计划 3 张、进行中 3 张、已完成 2 张；4 个标签；4 位成员）。成员（首字母标识）：`AR` 艾琳·里奥斯；`JT` 乔纳·谭；`PV` 普莉娅·维尔马；`MB` 马库斯·布兰德。标签：「设计（design）」陶土红；「文案（copy）」赭黄；「研发（build）」梅子紫；「运营（ops）」苔藓绿。卡片明细——待办池（backlog）：「拍摄手冲套装产品图」（标签：设计、运营；截止：下周；负责人：AR；检查项：「借背景布」、「给灯光充电」0/2）；「撰写上新公告」（文案；无截止；JT；0/3：「起草」、「润色」、「校对」）；「选定包装插页卡纸」（设计；3 天后；AR；0/2）。本周计划（this-week）：「敲定组合套装定价」（运营；明天；MB；0/2）；「制作珐琅杯尺寸表」（设计；明天；PV；1/3）；「订购邮寄瓦楞箱（200 个）」（运营；3 天后；MB；0/1）。进行中（in-progress）：「搭建商品详情页」（研发；明天；JT+PV；2/5）；「剪辑 20 秒手冲壶短片」（研发；今天，标记为逾期示例；AR；1/4）；「走查结算提交流程」（研发；3 天后；JT；0/3）。已完成（done）：「敲定产品命名」（文案；已完成；AR+JT；3/3，下周）；「签署代工包装协议」（运营；已完成；MB；2/2，下周）。逾期状态内置于卡片数据中（刻意保留一张逾期卡片用于演示筛选功能），不依据系统实时时钟计算。
   布局：不适用
   动效：不适用
2. **顶栏** — 左侧：字标「[BOARD]」（Bricolage 600 20px 墨黑），下方为「正在规划：[PROJECT]」（12px 柔墨灰）。右侧：实时「逾期：1」胶囊（陶土红，仅在存在逾期卡片且未被筛选隐藏时显示）、幽灵样式的「重置看板」按钮（`RotateCcw` 图标）配确认气泡（「恢复示例看板？你当前的修改将被清除。」），以及已保存指示器：一颗翠绿圆点配「已保存至当前浏览器」。
   布局：顶部粘性定位，高 64px，暖纸底色 92% 不透明度加背景模糊，底部 1px 细线边框。
3. **筛选栏** — 顶栏下方单行排布：`SearchInput`（「搜索卡片…」高 38px）；四个 `LabelChip`（彩色圆点 + 名称；选中时填云杉雾底色加云杉绿边框）；`OverdueToggle` 开关（「仅看逾期」）；以及诚实的计数文本「当前显示 11 / 11 张」。筛选实时生效，计数同步更新为如「当前显示 2 / 11 张」。
   布局：Flex 横向排列，宽度小于 900px 时自动换行；位于看板滚动区上方，不随页面吸顶。
4. **看板与四列** — 四列并排展示（窄屏支持横向滚动）：「待办池（Backlog）」（柔墨灰圆点）、「本周计划（This week）」（赭黄圆点）、「进行中（In progress）」（陶土红圆点）、「已完成（Done）」（苔藓绿圆点）。`ColumnHeader` 包含列名称（Bricolage 600 15px）、计数胶囊（12px，细线边框），以及仅在「进行中」列显示的在制品上限提示「WIP 3/4」（达到 4 时转为陶土红）。卡片以 `CardTile` 纵向堆叠；每列末尾为 `Composer`（「+ 添加卡片」）。当筛选结果全部被淡化时，列结构仍保持原位。空列提示：「这里空空如也——趁现在好好享受片刻清闲吧。」
   布局：列最小宽度 300px，列面板底色，1px 细线边框，12px 圆角，14px 内边距；看板区域横向滚动，配淡雅的细线色滚动条。
5. **卡片弹窗与提示条** — `CardModal`：`TitleField`（Inter 600 17px，类 `contenteditable` 输入框）、`DescField`（3 行文本域）、`LabelPicker`（四个标签胶囊）、`DuePicker`（下拉选择五项示例值：`—` / 今天 / 明天 / 3 天后 / 下周）、`CheckList`（勾选行带删除线动画，支持行内「添加子项」）、负责人圆点（只读展示行），以及红色系幽灵「删除」按钮（触发撤销提示条）。提示条在底部居中堆叠：撤销提示（「已移除卡片 — 撤销」）、菜单移动确认（「已移至已完成」）以及重置确认（「已恢复示例看板」）。
   布局：弹窗居中，最大宽度 560px，纯白底色，20px 内边距；遮罩为 32% 不透明度墨黑；提示条最大宽度 420px。

## 素材
- 图像：无照片、无下载图片：彩色圆点、胶囊、卡片与网站图标全部由代码绘制。禁止抓取或外链任何资源。
- 图像：在项目根目录编写 `ASSETS.md`，列出所有代码绘制资源（标签圆点、首字母圆点、截止胶囊、favicon——注明「代码原创绘制」）以及 npm 依赖包：`@fontsource-variable/bricolage-grotesque` 与 `@fontsource-variable/inter`（OFL-1.1）和 `lucide-react`（ISC）。
- 图标：仅使用 `lucide-react`：`Check`、`ChevronDown`、`GripVertical`、`Plus`、`RotateCcw`、`Search`、`Trash2`、`X`。描边宽度 1.75，尺寸 14–20px，颜色继承上下文。`public/favicon.svg`：`viewBox="0 0 32 32"`，填充 `#3E6B5A` 的 32x32 圆角方块，内含三条高度错落的白色圆角竖条（看板徽标图形）。不使用任何品牌标志。
- 字体：安装 `@fontsource-variable/bricolage-grotesque` 与 `@fontsource-variable/inter`，并按「技术栈」配置在 `src/fonts.ts` 中导入。Vite 会将 woff2 字体文件直接打包进 `dist/`。

## 禁忌事项
- 无后端、无表单提交、无 API 请求：看板状态以看板专属键名持久化至 `localStorage`；「重置看板」用于恢复示例数据。
- 每个内部链接必须指向真实文件名或应用内操作（`./index.html`）——禁止裸目录链接；全站严格仅有一个页面。
- 禁止出现任何真实项目管理工具及其界面元素（如 Trello、Linear、Jira、Notion、Asana）：列、标签与卡片全部虚构，不含任何看板厂商标记。
- 禁止引入第三方拖拽库（如 dnd-kit、react-beautiful-dnd）：按规范手写 Pointer Events 拖拽，并配备菜单式键盘降级路径。
- 禁止读取系统实时时钟生成日期：截止标签均为固定示例文案，逾期状态随卡片数据内置，页面任何位置不输出当前日期或年份。
- 禁止照片、人物肖像与真实头像：负责人均以带标签底色的首字母圆点表示。
- 全部资源自托管：字体经由 Fontsource，图标使用 npm 包或内联 SVG。禁止任何 CDN `<script>` 或 `<link>` 标签、Google Fonts 或第三方统计脚本。
- 生产构建需压缩混淆，不含 source map，不将 `src/` 复制到 `dist/`，统一使用 `npm run build` 构建，输出目录 `dist/` 小于 4 MB。
- 除一行安静的页脚署名「Built with a VibeFather template」（链接至 https://vibefather.ai）外，站点内部绝不提及 VibeFather——并将其置于「重置看板」确认气泡的底部一行，保持克制。
- 遵循 `prefers-reduced-motion`：取消幽灵卡片倾斜/阴影与布局滑行动画，拖拽落位即时生效，筛选仍保持淡化状态。
- 应用需在 1440x900 桌面端与 390x844 移动端（移动端各列纵向堆叠并附带列切换器）完美运行且零控制台报错；拖拽、菜单移动、弹窗编辑、筛选与新增卡片均可纯键盘操作并呈现清晰焦点环。
- 无障碍访问：每张卡片均为带完整 `aria-label`（包含所在列、标签、截止状态）的按钮；拖拽移动通过 `aria-live` 播报；弹窗锁定键盘焦点；绝不单靠颜色传递信息（彩色圆点必须配文字名称）。

---
— 提示词由 VibeFather 提供 · https://vibefather.ai/t/kanban-project-board-app · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 许可） · 申请移除：https://vibefather.ai/takedown
