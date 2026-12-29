> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端吸顶智能搜索与筛选标签栏

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的独立无装饰（zero-chrome）移动端吸顶搜索栏与多维筛选标签托盘 UI 组件，居中陈列于清亮磨砂日光陈列画布（#F5F7FA）。在无虚假手机边框与无外层页面装饰的利落移动端卡片容器内，集成聚焦形变搜索框与一键清空胶囊、带弹簧动画的分类/价格/评分筛选标签、实时生效筛选计数徽章与一键重置按钮、滚动时自动抬升的吸顶磨砂顶栏，以及带定制几何 SVG 缩略图与可选手势解锁 Web Audio 轻触音效的实时筛选结果列表。

- 目标受众：打造高转化移动端搜索栏、筛选托盘与目录发现卡片的移动端产品设计师、前端工程师及设计系统团队。
- 核心目标：在纯净 #F5F7FA 舞台居中呈现单一博物馆级磨砂日光移动端吸顶搜索与多维筛选标签栏组件，页面加载即处于精选激活筛选态，兼具实时交互搜索、弹簧标签、活跃计数徽章与一键 TSX/CSS 代码导出。
- 语气风格：磨砂日光质感、沉静极简工作空间工艺、利落建筑级可读性，触感轻盈而克制。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 以及 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/plus-jakarta-sans`、`@fontsource-variable/inter` 与 `@fontsource-variable/jetbrains-mono`。
  - 将全部可配置默认值（[BRAND]、[SEARCH_PLACEHOLDER]、[CATALOG_LABEL]、[ACCENT_HEX]、[CURRENCY_SYMBOL]）、10 件虚构器物目录（每项含 `id`、`name`、`category`、`materialNote`、`price`、`rating`、`reviewCount`、`deliveryBadge` 与 `iconKind`）、分类/价格/评分标签定义、强调色预设、状态预设以及可直接复制的 TSX/CSS 代码片段集中维护在 `src/content.ts`。
  - 将细腻的程序化 Web Audio API 触感微响与轻柔标签弹落音效封装在 `src/lib/sound.ts`，仅在用户手势后初始化且默认静音。
  - 按清晰模块拆分组件：`src/components/SmartSearchFilterCard.tsx`（吸顶磨砂顶栏、聚焦形变搜索输入、弹簧筛选标签托盘、生效计数徽章、一键重置按钮与实时动效筛选结果列表）、`src/components/CatalogGlyph.tsx`（按品类定制的精致几何 SVG 缩略图作品），以及 `src/components/StageControls.tsx`（严格固定于 `fixed bottom-4 right-4` 且带强制 `data-vf-stage-chrome` 属性的悬浮 Controls & Code 胶囊）。

## 变量
- [BRAND] — 虚构器物目录品牌名（默认：「木语陈列」）。精炼展示于卡片顶部微标行的虚构极简工作空间器物品牌名。
- [SEARCH_PLACEHOLDER] — 搜索栏占位提示文案（默认：「搜索台灯、陶器、声学器物…」）。聚焦形变移动端搜索框内的凝练占位文案。
- [CATALOG_LABEL] — 目录分区微标签（默认：「工作室器物」）。显示在实时匹配数量旁的简短品类标签。
- [ACCENT_HEX] — 核心激活标签强调色 HEX（默认：「#2563EB」）。磨砂日光风格下的选中筛选标签填充色、聚焦光环色与计数徽章强调色。
- [CURRENCY_SYMBOL] — 货币前缀符号（默认：「¥」）。用于价格筛选标签与实时筛选结果行价格显示的货币符号。
- [CREDIT] — 在页脚（Controls 抽屉底部）保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-smart-search-filter-chips-bar（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-smart-search-filter-chips-bar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
