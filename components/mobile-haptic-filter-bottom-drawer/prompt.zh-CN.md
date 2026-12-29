> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端触感多维筛选底部抽屉

请严格按照下方规范构建该页面。用你自己的业务内容替换所有 [VARIABLES] 变量，其余视觉、布局与动效细节保持不变。

## 简介
这是一个零外围装饰的独立 UI 组件展示舞台，在柔和磨砂日光画布（#F5F6F8）正中呈现 [BRAND] 移动端触感多维筛选底部抽屉。在利落中性的磨砂白移动端底部抽屉内，依次排布弹性拖拽抓手条、带已选筛选计数徽标的 [DRAWER_TITLE] 顶栏、配双滑块价格区间滑杆（[CURRENCY_SYMBOL]）的 24 柱实时价格分布直方图、带鲜明品牌翡翠绿（#10B981）激活态与分组计数的类目/评分/配送可选标签芯片、滑动指示器排序分段控件、「清空全部」重置按钮，以及由本地虚构 [CATALOG_LABEL] 商品目录驱动的实时刷新「查看 N 条结果」主按钮，并附带轻柔 Web Audio 触感刻度音效。全部预设筛选场景、强调色板、音效开关、可复制 TSX 代码与可选署名链接均严格收纳于右下角带有 `data-vf-stage-chrome` 属性的紧凑悬浮 Controls & Code 胶囊内。

- 目标受众：打造高完成度多维筛选抽屉与触感区间滑杆的移动电商工程师、交易平台产品设计师与前端开发者。
- 目标：交付一款博物馆级、即开即可交互的日光态移动端筛选抽屉原语，兼具实时直方图价格区间过滤、清晰的分组芯片计数、弹簧分段排序、动态结果总数刷新与可复制 React + Tailwind TSX 源码。
- 语气与气质：克制日光精度、触感中性表面、鲜明翡翠聚焦层次与轻松顺手的拇指区人体工学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource-variable/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 项目配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态构建产物在任意相对路径下稳定运行且不生成 Source Map。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/plus-jakarta-sans` 与 `@fontsource/jetbrains-mono`；在 Tailwind 中配置 `sans` 与 `mono` 字体栈，并对所有价格读数、直方图区间、活跃筛选计数及「查看 N 条结果」主按钮启用 `font-variant-numeric: tabular-nums`。
  - 将 [BRAND]、[DRAWER_TITLE]、[CATALOG_LABEL]、[CURRENCY_SYMBOL]、[ACCENT_HEX]、筛选维度配置（6 大类目、4 档评分门槛、4 项配送标签、4 种排序方式）、确定性 160 件虚构商品目录生成器、筛选场景预设、强调色板及动态 TSX 代码生成器统一存放在 `src/content.ts` 中。
  - 在 `src/lib/audio.ts` 中实现程序化 Web Audio 触感音效合成器（仅在首次指针或键盘手势后延迟解锁 `AudioContext`），当双滑块掠过价格刻度时触发清脆的 14ms 阻尼机械轻哒，点选芯片与分段排序时发出柔和触感轻点，点击「清空全部」时播放轻盈清扫滑音，点击「查看 N 条结果」时奏响利落的双音确认提示音。
  - 将文档 `<title>` 设为 `[BRAND] — 移动端触感多维筛选底部抽屉`，并在 `index.html` 中内置极简几何磨砂翡翠滑块手柄内联 SVG 图标。

## 变量
- [BRAND] — 电商门店或买手平台名称（默认：「林登器物」）。用于页面标题、无障碍标签及生成 TSX 代码中的虚构设计好物商店名。
- [DRAWER_TITLE] — 筛选抽屉主标题（默认：「筛选与排序」）。显示于抽屉顶栏已选数量徽标旁的精炼短标题。
- [CATALOG_LABEL] — 商品目录品类副标（默认：「家居器物」）。描述当前筛选所对应虚构商品合集的简短品类说明。
- [CURRENCY_SYMBOL] — 价格区间货币符号（默认：「¥」）。展示于双滑块最低/最高价格读数及预设标签前的单一货币前缀。
- [ACCENT_HEX] — 选中芯片与主按钮强调色 HEX 值（默认：`#10B981`）。驱动区间内直方图柱体、滑杆高亮轨道、已选标签芯片与主 CTA 按钮的鲜明品牌主色。
- [CREDIT] — 在页脚/控件抽屉底部保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-haptic-filter-bottom-drawer（默认：保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。当你替换变量值时，请按相同长度、语气与结构同步重写每一条标题、段落、标签与图示说明，同时保持布局、配色、字体与动效不变。
请将全部文案、素材路径与链接集中存放在单一内容文件（如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-haptic-filter-bottom-drawer?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
