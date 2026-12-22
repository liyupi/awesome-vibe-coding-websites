> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 交互式产品导览页

请严格按照以下说明构建本网站。将 `[VARIABLES]` 替换为你自己的值；其余内容保持不变。

## 简介
为面向 [AUDIENCE] 的 [PRODUCT]——[BRAND]——打造一款原创单页交互式产品导览页。页面以「演示即说服」为核心：首屏即呈现一座大尺寸、纯代码绘制的真实感产品界面，引导访客步步体验三大工作流章节与九个具体步骤。每个章节结尾均提供清晰的阶段小结，并衔接 [PRIMARY_CTA] 转化操作。

- 受众：需要向潜在客户阐明多步骤工作流、筛选意向客户并在注册或商务沟通前让产品一目了然的 SaaS 创始人、产品市场人员及独立软件团队。
- 目标：让访客可以按自己的节奏或借助可选自动播放走完一套清晰流畅的交互导览，直观理解产品核心工作流，并在不离开当前页面的前提下响应贴合情境的行动号召。
- 语气：笃定、务实且自带克制的编辑质感。使用简短凝练的句子、精准的产品语言和真实可信的示例细节；避免浮夸营销、虚构客户证言、套话式 AI 腔调以及插科打诨。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS 4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/newsreader (OFL)、@fontsource-variable/manrope (OFL)、@fontsource/ibm-plex-mono (OFL)
- 构建：`npm run build` → 在 `dist/` 目录生成静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 `vite.config.ts` 中配置 `base: './'`、`build.sourcemap: false` 以及 Tailwind CSS Vite 插件；生产构建产物仅为 `dist/` 下的静态文件。
  - 通过本地 Fontsource 包导入 Newsreader Variable、Manrope Variable 与 IBM Plex Mono；禁止引入任何外链字体样式表 URL。
  - 将所有面向访客的文案、变量值、导航标签、章节、提示气泡、示例项目、FAQ、弹窗文案与链接集中维护于 `src/content.ts` 中；同时在该文件内定义强类型的导览步骤配置，包括 `targetId` 与提示气泡方位（`tooltip placement`）。
  - 在 `src/components/ProductTour.tsx` 中以单一显式状态机实现导览逻辑，包含 `activeChapter`、`activeStep`、`chapterComplete` 与 `playbackState ('idle' | 'playing' | 'paused')`。在 `src/components/AppCanvas.tsx` 中渲染原创应用界面场景，并通过 `refs` 或 `data-tour-target` 属性定位热点目标。
  - 在 `src/index.css` 与 Tailwind 主题中精确定义色彩、字体、间距、圆角、阴影与关键帧令牌。使用 Motion 实现步骤、面板、弹窗与区块过渡；使用常规 React state 驱动应用演示内部的状态变化。
  - 使用原生 `<dialog>` 元素实现纯客户端转化弹窗，包含带关联标签的表单字段、按 Escape 关闭、关闭后焦点归还，以及本地成功提示态。绝不向外发送或持久化任何表单输入。
  - 在 `package.json` 中提供开发、构建与预览脚本。固定默认构建命令为 `npm run build`；不得引入服务端、路由库、状态管理库或额外组件库。

## 变量
- [BRAND] — 虚构产品品牌名（默认："隅线"）。简短的虚构品牌名，用于文字标志、页面标题、产品文案、弹窗与页脚。
- [PRODUCT] — 产品品类（默认："客户审稿协同工作台"）。概括产品定位的简短描述；据此重写工作流、界面标签与示例数据。
- [AUDIENCE] — 核心目标客户（默认："独立创意工作室"）。直白清晰的受众描述，用于首屏及辅助说明文案。
- [PRIMARY_CTA] — 主行动号召（默认："免费开启工作台"）。在页眉、章节完成面板与页尾最终 CTA 中保持一致，点击均打开本地演示弹窗。
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/interactive-product-tour-page（默认：保留；删除此行即可移除）

「页面与区块」中的文案基于默认值编写。若你的变量值不同，请按相同字数、语气与结构重写每一处标题、段落、标签及配图说明；布局、色彩、字体与动效保持不变。
将全部文案、图片路径与链接集中存放在同一内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/interactive-product-tour-page?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
