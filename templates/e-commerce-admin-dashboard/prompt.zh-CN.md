> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 电商后台仪表盘

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为经营 [NICHE] 的小型网店 [SHOP] 打造一个单页后台管理应用。侧边栏包含四个视图：总览（核心指标 KPI、近 30 天营收曲线图、热销商品、近期订单）、订单（支持搜索与状态筛选的表格及订单详情抽屉）、商品（商品列表 + 编辑抽屉表单）、库存（低库存预警与快捷补货）。数据为虚构示例内容，首次加载时一次性写入 localStorage，并提供「重置演示数据」按钮一键还原。全站仅一个 index.html 页面，一切都在浏览器本地运行。

- 目标受众：在打包发货间隙用笔记本看一眼经营数据的独立店主。他们希望一眼看清今日盘面，并在一次点击内完成每天最常做的两件事——补库存、改商品。
- 核心目标：让一家小店显得井井有条。十秒内看清营收、订单与最紧急的一条提醒；一分钟内就能打开一笔订单、完成补货并编辑商品。
- 语气风格：沉着冷静的后台气质：数字精准、标签简短、绝无鸡汤标语。只在空状态行藏一句克制的冷幽默。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion (motion.dev，从 'motion/react' 导入) (MIT)、lucide-react (ISC)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/instrument-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 使用 npm create vite@latest 搭配 react-ts 模板初始化项目（如最新模板指向更新的主版本请固定版本），根目录仅保留一个真实 HTML 页面：index.html（入口 src/main.tsx）。
  - vite.config.ts：设置 base './'，plugins [react()]，build { outDir 'dist', sourcemap false, assetsInlineLimit 0 }。切勿将 src/ 复制到 dist/ 中。
  - 通过 PostCSS 接入 Tailwind 3.4，content 设为 ['./index.html', './src/**/*.{ts,tsx}']。在 tailwind.config.ts 的 theme.extend.colors 中以短横线命名加入设计规范中的所有色彩（ground、panel、panel-2、line、ink、softink、indigo、indigo-deep、indigo-mist、mint、amber、ruby、slateink、good），并配置 fontFamily：sans ['Instrument Sans Variable', 'system-ui', 'sans-serif']、mono ['JetBrains Mono', 'ui-monospace', 'monospace']。将 borderRadius DEFAULT 设为 10px，并添加 maxWidth { shell: '1480px' }。
  - 在 src/fonts.ts 中导入 '@fontsource-variable/instrument-sans' 与 '@fontsource/jetbrains-mono/400.css'、'500.css'、'600.css'；在入口文件中导入 src/fonts.ts 与 src/index.css。
  - 文件结构：src/content.ts（强类型的店铺信息、商品清单、订单清单、初始营收序列与所有界面文案）、src/lib/brand.ts（shopSlug = [SHOP] 转小写并将连续非字母数字字符替换为 '-'，emailDomain = 去除连字符的 shopSlug + '.com'，storageKey = shopSlug + ':admin'）、src/lib/storage.ts（带 try/catch 保护的 localStorage 读写工具）、src/lib/seed.ts（首次运行或重置后根据 content.ts 构建数据集 { products, orders, series }；products 含 { id, name, sku, price, stock, status, 不含 emoji 的字母徽标 monogram }，orders 含 { id, customer, items: [{ productId, qty }], status, total, placed: 相对时间标签 }，series 为 30 个营收点）、src/lib/money.ts（money(n) 货币格式化：KPI 省略小数，订单保留两位小数）。
  - 状态管理：src/store/shop.ts 是一个轻量外部 store（useSyncExternalStore），保存数据集及 { view, orderQuery, statusFilter, editingId, toasts }；每次变更（编辑商品、补货、推进订单状态、重置）均同步写入 storageKey 对应的 localStorage 并触发更新。
  - src/components/ 下的组件：Shell.tsx（Sidebar.tsx 含 ViewButton.tsx，Topbar.tsx 含 SearchHint、ResetButton.tsx）、Toasts.tsx（ToastRow.tsx）、KpiCard.tsx（Delta.tsx）、RevenueChart.tsx（内联 SVG：带渐变填充的面积路径、6 个等宽日期标签的 X 轴、悬停十字准星与数值浮泡）、TopProducts.tsx（BarRow.tsx）、RecentOrders.tsx；OrdersView.tsx（OrdersTable.tsx、StatusChip.tsx、OrderDrawer.tsx 含 LineItem.tsx 与 Timeline.tsx）、ProductsView.tsx（ProductRow.tsx、ProductEditor.tsx 含 Field.tsx、MonogramTile.tsx）、InventoryView.tsx（AlertRow.tsx 含 RestockStepper.tsx）。由 src/pages/App.tsx 组合。
  - RevenueChart：viewBox 640x220，根据序列生成平滑曲线路径（catmull-rom 转 bezier），indigo 渐变填充 18% 不透明度；桌面端十字准星与数值浮泡跟随 pointermove 移动；图表属于装饰性信息展示而非强交互核心，在减少动态效果模式下保持静态最终态。
  - OrderDrawer：从右侧滑出（宽 420px，320ms --ease-io），锁定焦点，按 Escape 关闭；内含带字母徽标砖的商品明细行、点亮当前节点的四步状态时间线，以及状态推进按钮（已付款 → 已打包 → 已发货），操作后弹出 toast。
  - ProductEditor：沿用右侧抽屉模式；字段含名称、SKU（等宽字体，新增时自动生成但可编辑）、单价、库存、状态下拉；字段下方以 Ruby 红字行内提示校验错误；保存后弹出 toast 并即时更新列表；「新增商品」以空白表单与自动生成的 SKU 启动。
  - 重置数据：顶栏按钮打开确认小气泡（「重置演示数据？你的所有修改将被清空。」）——点击确认后重新播种并弹出「已重置演示数据」toast。
  - 按「素材」要求编写 public/favicon.svg。index.html 设置 lang en、<meta name='theme-color' content='#F4F5F7'>、<link rel='icon' href='./favicon.svg' type='image/svg+xml'>、<title>[SHOP] — 店铺管理后台</title>。
  - 按「素材」要求在项目根目录编写 ASSETS.md。
  - dist/ 仅包含 index.html、带哈希的 JS/CSS、woff2 字体与 favicon.svg。总大小控制在 4 MB 以内。

## 变量
- [SHOP] — 店铺名称（默认：「山径补给所」）。虚构网店名称。用于字标、页面标题、页脚、邮箱（orders@ + 去除连字符的 shopSlug + '.com'）及 localStorage 键名。切勿使用真实零售商。
- [NICHE] — 主营品类（默认：「户外徒步装备与轻量化野营配件」）。一句具体精炼的品类描述。会联动改写商品名、SKU、总览文案和订单明细以贴合该店铺。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」链接至 https://vibefather.ai/t/e-commerce-admin-dashboard（默认：是；删除此行即可移除）

「页面与区块」中的文案按默认值编写。如果你的变量值不同，请按相同长度、语气和结构重写每一处标题、段落、标签和图片描述。布局、色彩、字体与动效保持不变。
请将所有文案、图片路径和链接集中保存在同一个内容文件中（例如 `src/content.ts`），按区块组织键名，便于日后不改动组件即可替换内容。

## 设计规范
### 色彩
- 画布灰 Ground `#F4F5F7` — 应用整体背景色。
- 面板白 Panel `#FFFFFF` — 卡片、表格、抽屉、侧边栏底色。
- 浅灰面 Panel 2 `#F7F8FA` — 表头行、悬停底色、侧边栏底部。
- 细线灰 Line `#E3E5EA` — 1px 细线：边框、表格行线、分隔线。
- 主墨色 Ink `#171A20` — 标题、正文、图标。
- 次墨灰 Soft Ink `#5F6570` — 辅助文字、图注、坐标轴标签。
- 靛蓝 Indigo `#4F46E5` — 全站唯一主点缀色：激活导航、链接、主按钮、图表曲线、焦点环、选中行。
- 深靛蓝 Indigo Deep `#3B34B8` — 主按钮悬停与按压态。
- 雾靛蓝 Indigo Mist `#EEEDFC` — 选中填充、标签芯片底色、图表渐变基底。
- 薄荷绿 Mint `#2F9E6E` — 正向涨幅、已付款/已打包/已发货状态芯片、成功 toast。
- 琥珀黄 Amber `#C77E1D` — 待处理芯片、低库存补货提醒。
- 宝石红 Ruby `#C24141` — 已退款芯片、表单校验错误、缺货/逾期告警。
- 岩板深墨 Slate Ink `#12131A` — 浅靛蓝填充上的深色文字。
- 成功绿 Good `#2F9E6E` — 保留用于成功语义的别名色。

### 排版
- 正文与展示：标题、标签、表格文字 — Instrument Sans，务实干练的无衬线体：Instrument Sans (OFL)，字重 400/500/600
- 等宽字体：金额、SKU、订单号、坐标轴标签 — 全站等宽数字（tabular）：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：8px 基础单位。应用壳层：左侧固定侧边栏 232px（可点击按钮收折为 64px 图标窄栏，状态记住在 localStorage），主内容区最大宽 1480px，内边距 32px（宽度低于 900px 时为 20px）。面板：内边距 20px、10px 圆角、1px Line 边框。视图标题行高 48px。表格行高 52px、单元格内边距 12px、等宽数字右对齐。字阶：视图标题 24px 600；KPI 数字 JetBrains 600 28px 等宽；表格与正文 14px / 1.5；说明文字 12.5px Soft Ink；侧边栏菜单项 14px 500、行高 36px。按钮：高 38px，Instrument 600 13.5px；主按钮 Indigo 填充白字，次按钮 1px Line 描边。输入框：高 38px，Panel 底、1px Line 边框，聚焦态 Indigo 边框加 2px 外偏环。全站焦点环：2px Indigo 轮廓，外偏 3px。
- 圆角：面板与抽屉 10px；按钮、输入框、普通芯片 8px；状态芯片与 toast 为 999px。
- 动效：缓动曲线：抽屉使用 --ease-io cubic-bezier(0.65, 0, 0.35, 1)；其余使用 --ease-out cubic-bezier(0.22, 0.61, 0.36, 1)。办公效率节奏：常规动效均不超过 320ms。
- 动效：视图切换：面板在 240ms 内淡入并上移 6px；侧边栏激活项的 2px Indigo 竖条即时切换。
- 动效：KPI 涨跌幅：箭头与正负色即时呈现；首次进入总览页时指标数字在 500ms 内计数递增到位。
- 动效：RevenueChart：面积路径在入屏时绘制一次（clip-path 展开 700ms）；十字准星浮泡无缓动延迟直接跟随指针。
- 动效：订单表：筛选变更时表格行在 140ms 内淡入重排（不做 layout 动画）；当前选中行保持 Indigo Mist 底色。
- 动效：OrderDrawer / 编辑面板：以 320ms --ease-io 滑入，左带 Line 边框与柔和阴影；遮罩层为 24% Ink。
- 动效：Toast 提示：在 180ms 内淡入上浮 8px，带细进度条 2.8s 后自动消失，退出淡出 160ms。
- 动效：补货步进器：数量变更时数字轻弹 1→1.15→1（120ms）；库存单元格闪烁一次 Mint 绿。
- 动效：prefers-reduced-motion: reduce — 关闭数字滚动、关闭图表展开动画（直接呈最终态）、关闭行淡入；抽屉作为导航容器仍可滑动（上限 150ms）或按浏览器偏好改为淡入。同时在 index.css 中使用 CSS @media 并在组件中配合 Motion 的 useReducedMotion。
- 图像风格：无照片、无商标、无头像：商品以 MonogramTile（Indigo Mist 底配 Ink 双字母徽标砖）呈现，订单配客户首字母圆点，所有图表均为内联 SVG。图标仅用 lucide-react，线宽 1.75。favicon 为纯代码 SVG。

## 页面与区块
### 店铺管理后台（`index.html`）
1. **内容文件与文案规范** — 以下全部文案按默认值编写（[SHOP] = 山径补给所，[NICHE] = 户外徒步装备与轻量化野营配件）。请将每一条文案、商品、订单、曲线数据点与标签统一写入 src/content.ts 并从中渲染。若变量值变化，请完整重写店铺简介、全部商品名称/SKU、订单明细及总览文案，使其贴合新店铺且真实可信，同时保持结构与数量一致（8 款商品、12 笔订单、4 个视图）。8 款示例商品（名称 · SKU · 单价 · 库存 · 状态）：「山脊 28L 轻量化日包」th-101 $138 14 在售；「暴风硬壳冲锋套头衫」th-205 $189 6 低库存；「美利奴徒步袜（三双装）」th-310 $24 52 在售；「钛合金手冲咖啡套装」th-412 $76 3 低库存；「卷云轻羽绒中间层」th-208 $249 9 在售；「口袋防水山野笔记本」th-501 $12 120 在售；「暖光 400 流明头灯」th-330 $42 0 缺货；「轻量化折叠露营椅」th-610 $58 7 低库存。订单：12 笔虚构订单（客户名如「陈明」、「林若」或首字母缩写，表格中紧凑展示），状态覆盖已付款/已打包/已发货/已退款，订单金额由商品明细汇总得出，下单时间为静态相对文案（「2 小时前」、「1 天前」……「9 天前」）。曲线序列：30 个介于 $310 至 $1,840 之间、呈现合理周波动的日营收数据点。总览文案：四个 KPI 依次为「近 30 天营收」/「订单数」/「客单价」/「售出件数」；热销榜标题「近期走量」；最近订单标题「最新动态」；库存视图在存在三条预警时欢迎语为「有三件事需要你处理」，否则动态展示预警计数。
   布局：无
   动效：无
2. **侧边导航栏** — 顶部字标块：「[SHOP]」（Instrument 600 17px）下方小字「STORE ADMIN」（10px 大写 Soft Ink）。四个带 lucide 图标的视图按钮：总览（LayoutDashboard）、订单（Receipt）、商品（Package）、库存（AlertTriangle）。底部区块：显示 'orders@' + emailDomain 及收折态提示浮泡；底部放置收折开关（PanelIcon），展开/收折状态持久化。
   布局：固定左侧，全高，Panel 底、右侧 Line 边框；展开宽 232px / 收折宽 64px 并隐藏文字标签。
3. **顶部栏** — 左侧：当前视图名称（600 16px）与一行店铺简介「小店日常 · [NICHE]」（13px Soft Ink）。右侧：「重置演示数据」幽灵按钮（配 RotateCcw 图标及确认小气泡），以及带 Good 状态圆点的「已本地同步」（悬停提示「演示数据保存在当前浏览器」）。搜索框仅出现在订单视图中。
   布局：主内容区内吸顶，高 64px，Panel 底配底部 Line 边框，左右内边距 32px。
4. **总览视图** — 四张 KpiCard（近 30 天营收 $28,412 +12.4% / 订单数 412 +6.1% / 客单价 $68.96 −1.8% / 售出件数 638 +9.3% —— 来自序列的示例数据）：标签（12.5px Soft Ink）、数字（JetBrains 600 28px）、带箭头的涨跌幅芯片（Mint 涨 / Ruby 跌）。下方为 2:1 网格：左侧 RevenueChart（标题「近 30 天营收」、SVG 面积折线图、每 5 个点一个等宽轴标签、图注「示例序列——重置可恢复初始周期」），右侧 TopProducts（五条 BarRow：商品名、销量、按最大值缩放的进度条、单价）。底部 RecentOrders：紧凑 5 行表格（等宽订单号、客户首字母圆点、件数、状态芯片、总额），点击直接跳入订单视图并打开对应抽屉。
   布局：KPI 4 列 20px 间距（宽低于 1100px 变 2 列，低于 640px 变 1 列）；图表与热销榜 2:1（低于 1100px 堆叠）；近期订单全宽 Panel。
5. **订单视图** — 工具栏：搜索输入框（高 38px，「搜索订单号或客户」）、带计数的状态筛选胶囊标签（全部 / 已付款 / 已打包 / 已发货 / 已退款），以及实时计数（「显示 12 / 12 笔」）。OrdersTable 列结构：订单（等宽号）、客户（首字母圆点 + 姓名）、商品（件数 + 首件商品名）、状态（StatusChip）、总额（等宽右对齐）。点击任意行打开 OrderDrawer：头部（订单号、客户、下单时间标签）、带 MonogramTile + 数量 + 小计的商品明细行、小计/运费/实付合计行、状态时间线（已下单 → 已付款 → 已打包 → 已发货，当前节点高亮），以及主状态推进按钮（如「标记为已打包」；已退款订单显示「退款已记录」且无推进按钮）。空状态文案：「一条也没搜到——连电子表格都替你尴尬了。」
   布局：全宽 Panel；工具栏位于表格上方；抽屉覆盖在半透明遮罩之上。
6. **商品视图** — 左侧：商品列表行（MonogramTile、商品名、等宽 SKU、单价、库存及低库存/缺货标签芯片、状态）。点击行或「编辑」打开右侧 ProductEditor 抽屉；「新增商品」主按钮打开空白编辑器。编辑器字段：名称、SKU（等宽，新增时预填 th-7xx）、单价（数字校验）、库存（数字）、状态下拉（在售/已下架）；失焦时行内校验；点击保存同步写入并弹出 toast「已保存——[name] 已更新」（或「已新增」），列表即时刷新。缺货商品带 Ruby 红色芯片且仍可编辑。
   布局：列表最大宽度 880px；编辑器以 420px 右侧抽屉呈现。
7. **库存视图** — 标题行：「低库存预警」附预警计数。列出所有库存 ≤ 7 的 AlertRow：MonogramTile、商品名、SKU、当前库存（为 0 时标 Ruby 红，其余标 Amber 黄）、RestockStepper（+1/+5/×2 快捷加减芯片与数字输入框），以及「确认补货」按钮——点击后库存单元格闪一次 Mint 绿，弹出 toast「已为 [name] 补货 +N」，库存 > 7 时该行移出预警列表。底部一行轻声提示：「补货仅作本地演示——未向任何供应商下单。」
   布局：Panel 列表容器，最大宽度 880px；标题行高 48px。

## 素材
- image：无任何照片或外部下载图片：MonogramTiles、首字母圆点、营收图表与 favicon 均由代码绘制。不得抓取或外链任何图片。
- image：在项目根目录编写 ASSETS.md，列出所有代码绘制素材（字母徽标砖、客户首字母圆点、营收图表、favicon——标注「drawn in code, original」）及 npm 依赖包：@fontsource-variable/instrument-sans 与 @fontsource/jetbrains-mono (OFL-1.1) 和 lucide-react (ISC)。
- icon：仅使用 lucide-react：AlertTriangle、ArrowDownRight、ArrowUpRight、ChevronRight、LayoutDashboard、Package、Receipt、RotateCcw、Search、X。线宽 1.75，尺寸 16–20px，颜色继承。public/favicon.svg：viewBox 0 0 32 32，32x32 圆角矩形填充 #4F46E5，内含三条宽度递减的白色横条（克制的条形图图标）。不使用任何品牌 Logo。
- font：安装 @fontsource-variable/instrument-sans 与 @fontsource/jetbrains-mono，并按「技术栈」在 src/fonts.ts 中导入，由 Vite 将 woff2 字体打包进 dist/。

## 禁忌事项
- 无后端、无表单提交、无 API fetch 请求：所有改动均仅写入该店键名下的 localStorage，并在关键处诚实标注「演示」；点击重置恢复初始示例数据。
- 所有站内链接均指向明确文件名或应用内视图（./index.html 及四个侧边栏视图），绝不指向裸目录；全站严格保持单页。
- 不使用真实商店、电商平台、统计或支付品牌（Shopify、Stripe、Meta、GA）；店铺、商品、订单与客户均为虚构示例数据。
- 不引入第三方图表库或表格库：营收曲线图由纯手工 SVG 绘制，表格使用原生语义化 `<table>`。
- 不根据真实系统时钟渲染日期：下单时间为静态示例文本（「2 小时前」），图表 X 轴为示例日期标签，页面绝不输出当天日期或年份。
- 不使用任何照片、人像或真实头像；仅使用首字母圆点与字母徽标砖。
- 全部资源自托管：字体通过 Fontsource，图标通过 npm 包或内联 SVG。严禁 CDN `<script>` 或 `<link>` 标签、Google Fonts 或统计脚本。
- 生产构建：代码压缩、无 source map、不得将 src/ 复制进 dist/、单一命令 npm run build，dist/ 总大小控制在 4 MB 以内。
- 除侧边栏底部保留一行指向 https://vibefather.ai 的署名链接「Built with a VibeFather template」外，站内其他任何地方不得提及 VibeFather。
- 尊重 prefers-reduced-motion：关闭数字递增、图表展开动画与行淡入；抽屉保持可用。
- 应用须在 1440x900 桌面端与 390x844 移动端（宽度低于 900px 时侧边栏转为底部图标栏）零控制台报错运行；表格、抽屉、步进器与表单均支持纯键盘操作并具备清晰焦点环。
- 无障碍要求：抽屉锁定焦点且支持 Escape 关闭；状态芯片须含文字说明（绝不仅靠颜色区分）；表格使用规范 th scope；toast 设置 aria-live polite。

---
— Prompt by VibeFather · https://vibefather.ai/t/e-commerce-admin-dashboard · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
