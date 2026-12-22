> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 销售 CRM 仪表盘

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余内容保持不变。

## 简介
为 [BRAND] 打造的单页销售 CRM 应用，供主营 [FOCUS] 的精干团队 [TEAM] 使用，全站金额以 [CURRENCY] 计价。它必须是一款真正可用的软件，而非静态概念稿：包含支持指针拖拽与键盘替代操作的五阶段销售管道看板、支持排序/搜索/筛选的客户联系人表格、具备行内编辑字段、备注与动态时间线的商机抽屉、采用纯手写 SVG 图表的经营洞察视图，以及约 40 条持久化保存于 `localStorage` 且支持一键重置的虚构种子商机。单页 `index.html` 采用 Hash 路由驱动（`#/pipeline`、`#/contacts`、`#/insights`；`#/deal/<id>` 打开对应商机抽屉）。全部逻辑在浏览器本地运行，不向任何后端提交数据。

- 目标受众：贴近销售一线的产品构建者——正在思考现代 CRM 理想形态的独立创始人与小团队负责人，以及需要高密度数据界面应用外壳模板的开发者。
- 核心目标：传递纯粹软件质感，而非营销落地页。访客在一分钟内即可拖拽商机卡片、打开抽屉修改金额、刷新页面后发现所有改动原封不动保留在原地。
- 语调风格：干脆利落的产品界面文案：动词化按钮、单行空状态提示，应用内绝不出现营销口吻。示例数据须具备可信的 B2B 业务质感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、motion（motion.dev，从 `'motion/react'` 导入）(MIT)、lucide-react (MIT)、tailwindcss (MIT)、postcss (MIT)、autoprefixer (MIT)、vite (MIT)、@vitejs/plugin-react (MIT)、typescript (Apache-2.0)、@fontsource-variable/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 环境搭建：
  - 使用 `npm create vite@latest` 的 `react-ts` 模板初始化项目。项目根目录仅设一个 HTML 页面：`index.html`（入口为 `src/main.tsx`）——基于 Hash 路由的单页应用（监听 `hashchange`；解析 `'#/pipeline'`、`'#/contacts'`、`'#/insights'`、`'#/deal/<id>'`；任何未知路由均回落至 `#/pipeline`，绝不显示报错页）。
  - `vite.config.ts`：配置 `base: './'`、`plugins: [react()]`、`build: { outDir: 'dist', sourcemap: false, assetsInlineLimit: 0 }`。切勿将 `src/` 复制到 `dist/`。
  - 通过 PostCSS 接入 Tailwind 3.4，`content: ['./index.html', './src/**/*.{ts,tsx}']`。在 `tailwind.config.ts` 中将「设计规范」下的全部色彩以短横线命名加入 `theme.extend.colors`（`canvas`、`panel`、`chrome`、`hairline`、`ink`、`ink-soft`、`indigo`、`indigo-deep`、`indigo-mist`、`good`、`warn`、`danger`），并设置 `fontFamily`：`sans: ['Inter Variable', 'system-ui', 'sans-serif']`，`mono: ['JetBrains Mono', 'ui-monospace', 'monospace']`。将 `borderRadius.DEFAULT` 设为 `8px`。
  - 在 `src/fonts.ts` 中导入 `'@fontsource-variable/inter'` 与 `'@fontsource/jetbrains-mono/400.css'`、`'@fontsource/jetbrains-mono/500.css'`；从入口文件导入 `src/fonts.ts` 与 `src/index.css`。
  - 文件结构：`src/content.ts`（带完整类型定义的阶段列表、负责人、带确定性种子生成器的初始公司/商机/动态数据、图表标签与全部界面文案）、`src/lib/brand.ts`（`brandSlug` 为 `[BRAND]` 转小写并将连续非字母数字字符替换为 `'-'`）、`src/lib/storage.ts`（安全的 `localStorage` 读写，键名为 `brandSlug + ':crm'`）、`src/lib/format.ts`（按 `[CURRENCY]` 执行本地化金额格式化的 `money(cents, [CURRENCY])`、`initials(name)` 与基于种子偏移的 `ageInDays(fromSeed)`）、`src/lib/router.ts`（Hash 路由解析与订阅）。
  - 状态管理：`src/store/crm.ts` 为轻量外部状态仓库（`useSyncExternalStore`），保存完整数据集 `{ deals, contacts, activities }`，首次加载时从 `localStorage` 读取或初始化种子数据。提供动作：`moveDeal(id, stage, index)`、`updateDeal(id, patch)`、`addNote(id, text)`、`toggleWon(id)`（切换至「赢单」阶段）、`resetData()`。每次操作立即持久化。商机抽屉路由（`#/deal/<id>`）按 `id` 读取当前商机——若 `id` 不存在则平滑关闭抽屉返回上一视图，绝不报错。
  - 纯手写拖拽交互：卡片上触发 `pointerdown` 启动拖拽（带 `6px` 移动阈值），`pointermove` 抬起卡片（生成固定定位克隆体，原位保留 40% 不透明虚影），依据列边界矩形（bounding rect）实时命中检测目标阶段列，`pointerup` 完成落位；拖拽中途按 `Escape` 取消。键盘操作：卡片本身为按钮，`Enter` 打开抽屉，`Alt+ArrowLeft/Right` 将当前聚焦商机左右移动一个阶段（并通过 `aria-live` 区域播报）。严禁引入第三方拖拽库。
  - 纯手写 SVG 图表：`BarChart`（按月赢单营收，12 根柱状条、坐标轴刻度、悬停浮层）、`StageBar`（横向堆叠阶段分布条）、`Sparkline`（每位负责人的迷你走势折线）。严禁引入第三方图表库。
  - `src/components/` 中的组件：`AppShell.tsx`（`Sidebar.tsx`、`TopBar.tsx` 含 `SearchInput`、`FilterMenu`、`NewDealButton`）、`kanban/`（`Pipeline.tsx`、`StageColumn.tsx`、`DealCard.tsx`、`DragLayer.tsx`）、`contacts/`（`ContactsTable.tsx`、`ContactRow.tsx`、移动端 `ContactCard.tsx`）、`drawer/`（`DealDrawer.tsx`、`TimelineList.tsx`、`EditableValue.tsx`、`NoteBox.tsx`）、`insights/`（`Insights.tsx`、`BarChart.tsx`、`StageBar.tsx`、`TopDeals.tsx`、`Sparkline.tsx`）、`common/`（首字母头像 `Avatar.tsx`、`Badge.tsx`、`EmptyState.tsx`、`Toast.tsx`）。由 `src/pages/App.tsx` 按路由组合渲染。
  - 按「素材」说明创建 `public/favicon.svg`。`index.html`：设置 `lang="zh-CN"`、`<meta name="theme-color" content="#F7F8FA">`、`<link rel="icon" href="./favicon.svg" type="image/svg+xml">`、`<title>[BRAND] — 销售 CRM</title>`。
  - 按「素材」说明在项目根目录编写 `ASSETS.md`。
  - `dist/` 内仅包含 `index.html`、带哈希的 JS/CSS、woff2 字体与 `favicon.svg`，无任何位图文件，总大小控制在 5 MB 以内。

## 变量
- [BRAND] — 应用名称（默认：「商机栈」）。虚构的 CRM 产品名称，用于页面标题、顶栏/侧栏、页脚说明与 `localStorage` 键名前缀。严禁使用真实产品名。
- [TEAM] — 团队名称（默认：「北磨供应」）。正在使用该 CRM 的虚构公司名称，驱动侧栏团队标签、种子商机客户语境（均面向 `[TEAM]` 所在市场）与欢迎语。
- [FOCUS] — 主营产品（默认：「工业传感器硬件」）。团队所售产品形态——驱动种子客户名称与商机标题（如「42 台传感器部署项目」），保持具体可信的 B2B 业务感。
- [CURRENCY] — 计价货币（默认：「USD」）。三位字母货币代码（如 USD、EUR、GBP、CNY），驱动全站 `money()` 对所有商机金额、阶段汇总与图表刻度的格式化展示。
- [CREDIT] — 在页脚保留一枚小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/sales-crm-dashboard（默认：yes；删除此行即可移除）。

「页面与区块」下的文案按默认值编写。如果你的变量值不同，请按相同长度、语调与结构重写每一句标题、段落、标签与配图描述。布局、色彩、字体与动效严格按规范保持不变。
请将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中，并按区块键值组织，便于日后无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/sales-crm-dashboard?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
