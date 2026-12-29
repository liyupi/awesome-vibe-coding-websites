> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 峰会嘉宾聚焦卡片工作室

请严格按照下方规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余结构、视觉与交互保持不变。

## 简介
[BRAND] 是一款纯前端离线运行的会议嘉宾聚焦卡片与议程排期图生成工作室，整体采用瑞士平面印刷工作室风格。它将实时批量嘉宾名录、6 套原创编辑版式、5 种富有触感的油墨与纸张主题、内置定制几何 SVG 嘉宾肖像与本地照片上传及几何遮罩裁切、4 种主流社交媒体比例预设（1:1、16:9、4:5、9:16）、全景名录接触印样视图，以及真正的 2x / 3x 高清 PNG 与矢量 SVG 离线导出整合在零后端的单页工作台中。

- 目标受众：大会策展人、峰会市场负责人、开发者关系团队、活动视觉设计师与技术社区主办方，需要在方形、宽屏、竖版与长图信息流渠道快速产出风格统一的嘉宾海报卡片。
- 核心目标：让使用者从预置的大会嘉宾名录中选取成员（或自由新增嘉宾），实时切换版式、油墨主题、画幅比例与几何肖像框，并一键离线下载清晰的 2x PNG、3x PNG 或独立矢量 SVG 成品。
- 语气与质感：瑞士印务级别的克制与精准——醒目的排版层级、清晰的制图操控手感，彻底摒弃千篇一律的科技紫渐变与空洞营销辞藻。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/` 可在任意静态子路径下独立运行且不输出 source map。
  - 在 `src/main.tsx` 中引入本地自托管字体 `@fontsource/space-grotesk`（字重 500、600、700）、`@fontsource/inter`（字重 400、500、600、700）与 `@fontsource/ibm-plex-mono`（字重 400、500、600）。
  - 在 `tailwind.config.js` 中配置 `fontFamily` 令牌：`display`（`'Space Grotesk', sans-serif`）、`sans`（`'Inter', sans-serif`）与 `mono`（`'IBM Plex Mono', monospace`）。
  - 将默认工作室信息、大会文案、6 位示例嘉宾、6 套版式定义与 5 套油墨主题集中维护在 `src/content.ts` 中，替换变量时可一键同步全部文案。
  - 编写统一的纯 SVG 卡片渲染组件 `src/components/SpeakerCardSvg.tsx`，按比例使用固定像素 `viewBox`（1:1 为 1080x1080、16:9 为 1280x720、4:5 为 1080x1350、9:16 为 1080x1920），确保中央舞台预览与离线 SVG / 2x / 3x PNG 导出完全像素一致。
  - 在 `src/lib/exportCard.ts` 中实现离线导出引擎：导出 `.svg` 时序列化当前卡片 SVG 并内联字体声明与本地 data-URI 照片（绝不使用外链）；导出 PNG 时先等待 `document.fonts.ready`，再通过离屏 `HTMLCanvasElement` 按 2x 或 3x 倍率光栅化输出，确保零跨域画布污染且文字锐利。
  - 在 `src/index.css` 中编写专用 `@media print` 打印样式表，打印时自动隐藏顶栏、名录栏与右侧检查器，将当前单卡或 6 人名录接触印样整洁排版至打印纸张并附带精致四角裁切线。

## 变量
- [BRAND] — 工作室品牌名（默认：「格印工坊」）。简洁虚构的卡片生成工具名称
- [EVENT_NAME] — 峰会/活动名称（默认：「构网系统峰会」）。印制在每张嘉宾卡片上的大会标题
- [EVENT_EDITION] — 季别与场馆行（默认：「秋季专场 · 苏黎世展厅」）。不含公历年份的场次与场馆信息
- [EVENT_URL] — 活动域名或账号（默认：「monogrid.conf」）。印于卡片页脚的短域名或社媒标识
- [PRIMARY_TRACK] — 主题专场标签（默认：「系统架构专场」）。首位默认嘉宾卡片展示的核心分论坛徽章
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/event-speaker-spotlight-card-studio（默认开启；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若替换了变量，请按相同字数、语气与信息结构同步改写全部标题、段落、标签与示例数据；布局、配色、字体与动效保持不变。
请将全部文案、素材路径与配置集中存放在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可直接替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/event-speaker-spotlight-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
