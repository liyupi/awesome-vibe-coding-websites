> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 首席产品设计师简历

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余部分保持不变。

## 简介
一份专为 [FULL_NAME]（[ROLE_TITLE]、[LOCATION_TAG]、[EMAIL_HANDLE]，「[IMPACT_HEADLINE]」）打造的双模式交互式编辑风简历与单页 ATS 打印履历。无缝融合「视觉编辑模式」（内置可交互案例指标抽屉与实时设计系统 Token 检查器）与一键切换的「纯净 ATS 打印模式」。

- 受众：正在评估首席（Principal）与资深专家（Staff）级产品设计师的设计副总裁、创始团队、高管猎头及产品负责人。
- 目标：在屏幕上展现无可挑剔的字体排版功底与可量化商业影响力，同时确保一键导出排版利落、ATS 友好解析的单页 PDF 简历。
- 调性：温润编辑风设计专著——笃定克制、层级分明，拒绝冗赘的作品集堆砌。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中导入 `@fontsource/fraunces`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500）。
  - 在 `src/index.css` 中编写专用 `@media print` 样式表：无论当前屏幕处于哪种模式，打印时均隐藏交互工具栏与抽屉，并精准输出高对比度单色 ATS 排版的单页 Letter/A4 简历。

## 变量
- [FULL_NAME] — 设计师姓名（默认：「林舒言」）。虚构的设计师姓名
- [ROLE_TITLE] — 目标职级与岗位（默认：「首席产品设计师 · 设计系统」）。主标题职位行
- [LOCATION_TAG] — 所在城市与办公偏好（默认：「上海 / 支持远程协作」）。展示于联系信息栏
- [EMAIL_HANDLE] — 联系电子邮箱（默认：「shuyan@linshuyan.studio」）。用于一键复制邮箱功能
- [IMPACT_HEADLINE] — 标志性业务影响摘要（默认：「主导统一产品设计体系落地 14 个研发小组 · 带动 1800 万美元 ARR 增长」）。首屏定位实证
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/principal-product-designer-resume（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步重写所有标题、段落、标签与配图，保持相同的篇幅、语气与结构。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单个内容文件中（例如 `src/content.ts`），按区块键名索引，方便日后直接替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/principal-product-designer-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
