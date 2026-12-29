> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端可展开菜单分类胶囊条

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的独立无装饰（zero-chrome）移动端横向分类胶囊条与可展开磨砂全分类网格组件，居中陈列于干净温润的暖白雪花石膏（#F7F3EC）陈列舞台。包含可顺滑横向滚动的 7 大品类胶囊条与弹簧驱动的滑动激活胶囊/下划线指示器、右侧固定可旋转箭头切换按钮、默认展开呈现的磨砂玻璃全分类网格（含实时联动商品计数与筛选芯片）、底层紧凑模糊菜单预览托盘、可选手势解锁的 Web Audio 触感轻响，以及右下角紧凑悬浮 Controls & Code 工具胶囊。

- 目标受众：打造单手拇指友好型吸顶分类筛选栏与可展开全品类抽屉的移动产品设计师、前端工程师与零售电商 UI 团队。
- 核心目标：以舒展陈列尺寸呈现单一可复用、博物馆级精度的移动端菜单分类胶囊组件，打开即呈现标志性的展开磨砂全分类网格态，同时在桌面端与 390px 移动端保持流畅交互。
- 语气风格：温暖人文、触感纸韵、极简编排、干脆利落且响应丝滑。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource-variable/newsreader (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 以及 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/plus-jakarta-sans`、`@fontsource-variable/newsreader` 与 `@fontsource-variable/jetbrains-mono`。
  - 将全部可配置默认值（[BRAND]、[MENU_TITLE]、[DEFAULT_CATEGORY]、[FILTER_HIGHLIGHT]、[CURRENCY_SYMBOL]）、7 个分类及其菜单商品清单、库存筛选标记、画布主题预设及可直接复制的 TSX/CSS 代码片段集中维护在 `src/content.ts`。
  - 将纯 Web Audio API 轻柔纸质微触点击与磨砂展开轻音合成逻辑独立封装在 `src/lib/sound.ts`，仅在用户首次手势后初始化并保证静音安全。
  - 在 `src/components/CategoryPillStrip.tsx` 中构建带弹簧滑动指示器与自动居中滚动的横向分类胶囊轨道，在 `src/components/ExpandableCategoryBar.tsx` 中构建可展开磨砂全分类网格及底层紧凑菜单预览托盘，在 `src/components/StageControls.tsx` 中构建右下角悬浮 Controls/Code 工具胶囊。

## 变量
- [BRAND] — 虚构门店或烘焙坊品牌名（默认：「芋炉烘焙」）。精炼展示于组件顶部微型眉标的虚构烘焙坊、咖啡馆或精品零售店名。
- [MENU_TITLE] — 菜单或目录标题（默认：「晨间手作单」）。与紧凑顶栏中的实时匹配商品总计数并排呈现的简洁标题。
- [DEFAULT_CATEGORY] — 初始激活分类名（默认：「当季限定」）。加载时在横向胶囊条与展开分类网格中同步高亮的主分类名称。
- [FILTER_HIGHLIGHT] — 精选快捷筛选芯片文案（默认：「主厨推荐」）。展开磨砂浮层网格内的精选筛选芯片标签。
- [CURRENCY_SYMBOL] — 菜单商品价格货币符号（默认：「¥」）。用于磨砂浮层下方紧凑菜单预览行中的商品价格符号。
- [CREDIT] — 在页脚（Controls 抽屉底部）保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-expandable-menu-category-pill（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-expandable-menu-category-pill?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
