> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 浏览器 Open Graph 社交封面批量工作台

严格按以下规范构建此网站。将文中的 [VARIABLES] 替换为你自己的内容，其余设计、布局与交互保持不变。

## 简介
一款零后端、纯前端运行的 Open Graph 与多平台社交封面卡片批量设计工作台（[BRAND]），内置 8 套确定性 Canvas 2D 杂志编辑与极客技术风版式引擎、1200x630 / 1600x900 / 1080x1080 三规格同屏实时预览、CSV/标题清单批量联系表渲染与 2x 高清 PNG 及本地 ZIP 打包导出，并集成实时 HTML 元数据片段生成与链接卡片展开模拟。

- 目标受众：开发者、SaaS 发布团队、技术博主、电子报编辑、播客制作人，以及需要为文章、更新日志和版本发布制作封面图的独立创作者。
- 核心目标：让访问者实时编辑社交封面文案、并排对比三大核心画幅比例、几秒内将数十条 CSV 标题批量渲染成图，并在浏览器中完全离线导出清晰 2x PNG 图片与可直接复制的 `<meta>` 标签代码。
- 整体气质：精密深色杂志玻璃工作台：利落的瑞士网格排版层级、富有触感的硬件级工作室控件、明亮的暖琥珀与电光钴蓝点缀，零营销废话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/instrument-serif (OFL-1.1), @fontsource/plus-jakarta-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保所有打包资源与自托管字体均以相对路径解析且不输出 Source Map。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/instrument-serif/400.css`、`@fontsource/instrument-serif/400-italic.css`、`@fontsource/plus-jakarta-sans/400.css`、`500.css`、`600.css`、`700.css`、`800.css`，以及 `@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`、`700.css`。
  - 在 `tailwind.config.js` 中配置 `fontFamily` 令牌：`serif` → `'Instrument Serif'`、`sans` → `'Plus Jakarta Sans'`、`mono` → `'JetBrains Mono'`。
  - 将全部品牌文案、默认卡片状态、4 组快捷场景预设、6 套工作室配色方案、8 套版式引擎说明及 6 条默认 CSV 批量示例集中保存在单一 `src/content.ts` 文件中，修改变量即可整站换牌。
  - 在 `src/canvas/renderCard.ts` 中实现纯确定性 HTML5 Canvas 2D 渲染器，支持精确逻辑尺寸（1200x630、1600x900、1080x1080）与可配置缩放倍率（缩略图 1x，导出 2x 高清 PNG 为 2400x1260 / 3200x1800 / 2160x2160），绘制前必须等待 `document.fonts.ready`。
  - 在 `src/utils/zip.ts` 中实现零依赖的纯 TypeScript 无压缩 ZIP 归档写入器（CRC-32 + 标准本地/中央目录头），让批量 2x PNG 导出完全离线打包为单个 `.zip` 文件下载，同时保留单卡独立 PNG 下载按钮。
  - 在 `src/utils/sound.ts` 中基于 Web Audio API 实现克制的机械触感点击音效合成器，仅在首次用户手势后激活，并严格受顶栏可见的静音/开启开关控制。
  - 将当前卡片编辑内容、所选主题与 CSV 批量文本持久化至 `localStorage`，并提供干净的「重置工作台」操作。

## 变量
- [BRAND] — 工作台产品名称（默认值：「帧界 OG」）。展示在顶栏与页脚的虚构浏览器 Open Graph 卡片工作台品牌名。
- [DOMAIN] — 卡片与元数据标签中的默认域名（默认值：`metaframe.studio`）。印制在卡片页脚与生成的 HTML 元数据链接中的虚构域名。
- [DEFAULT_EYEBROW] — 默认卡片眉标 / 分类标签（默认值：「架构发布」）。显示在主标题上方的简短分类或发布标识。
- [DEFAULT_HEADLINE] — 默认主推卡片标题（默认值：「零冷启动构建毫秒级边缘计算节点」）。首次打开工作台时展示的凝练核心标题。
- [DEFAULT_AUTHOR] — 卡片默认作者或主播姓名（默认值：「林知秋」）。虚构创作者或作者名称，并据此派生对应账号句柄。
- [CREDIT] — 在页脚保留一枚克制的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/browser-open-graph-card-batch-studio（默认：保留；删除此行即可移除）

下文「页面与区块」中的示例文案均基于默认值编写。当你替换变量值时，请同步改写所有标题、段落、标签与画面文案，保持相近长度、语气与信息结构；版式、配色、字体与动效规范保持不变。
请将全部页面文案、素材路径与链接集中维护在单一内容文件中（例如 `src/content.ts`），按区块键名组织，方便后续无需修改组件代码即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/browser-og-social-card-batch-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
