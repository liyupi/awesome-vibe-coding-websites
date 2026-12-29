> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 无限画布团队协作白板 SaaS

请严格按照下方规范构建本网站。将 `[VARIABLES]` 替换为你自己的内容，其余设计、交互与工程约束保持原样。

## 简介
为 [BRAND] 打造的宁静模块化工作台风 SaaS 官网——面向协作式无限画布团队白板平台，首屏直接内嵌可真实交互的无限白板（支持平移缩放、拖拽便签、实时 SVG 贝塞尔连线、模拟协作者光标与 `localStorage` 本地持久化），并配有一键载入画布的工作坊模板库与透明的团队席位计价器。

- 目标受众：产品经理、软件架构师、设计负责人以及频繁开展远程工作坊、路线图规划与系统架构绘图的分布式工程团队。
- 核心目标：让访客在打开页面 3 秒内即可在首屏亲手体验多人协作绘图，一键将模板载入实时画布，并直观测算团队席位订阅费用。
- 语气风格：宁静、有序、留白舒展且富有触感的建筑模块化清晰感——克制聚焦、尊重团队心流。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 工程配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态资源在任意子目录下正确解析。
  - 在 `src/main.tsx` 中直接本地引入 `@fontsource/plus-jakarta-sans`（500、600、700、800）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500）。
  - 将品牌文案、预设白板图谱（节点、分组框与连线）、模板库配置、定价方案与 FAQ 集中存放在 `src/content.ts`，并绑定 [BRAND]、[BRAND_SLUG]、[HEADLINE]、[PRIMARY_CTA] 与 [CONTACT_EMAIL]。
  - 使用独立命名空间键将首屏白板节点、连线与当前预设持久化至 `localStorage`，提供稳健兜底逻辑与「重置画布」按钮。
  - 白板内所有指针交互均采用 Pointer Events 搭配 `setPointerCapture`，兼顾桌面鼠标与移动端触屏顺滑拖拽，且不影响画布外部的页面正常滚动。

## 变量
- [BRAND] — 工作台品牌名（默认："白墨板"）。虚构的协作白板平台名称。
- [BRAND_SLUG] — 工作台标识（默认："baimoboard"）。用于示例工作区链接与快捷键提示的小写标识符。
- [HEADLINE] — 首屏主标题（默认："在一块为专注团队而生的无限画布上，并肩思考。"）。紧邻实时白板上方的首屏主标题。
- [PRIMARY_CTA] — 主按钮文案（默认："免费创建画布"）。贯穿导航栏与定价区的钴蓝主按钮文字。
- [CONTACT_EMAIL] — 联系邮箱（默认："hello@marrowboard.example"）。页脚与企业咨询弹窗中展示的联系地址。
- [CREDIT] — 在页脚保留一行小字 "Template by VibeFather" 并链接至 https://vibefather.ai/t/infinite-canvas-team-whiteboard-saas（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案按默认值编写。若你修改了变量值，请同步重写所有标题、段落、标签与图示内容，保持相近篇幅、语气与信息结构；版式、色彩、排版与动效规则严格按规范保留。
请将全部文案、素材路径与链接集中维护在单一内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需改动组件即可快速替换。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/infinite-canvas-team-whiteboard-saas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
