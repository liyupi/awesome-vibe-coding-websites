> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 首席产品设计师简历

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [FULL_NAME]（[ROLE_TITLE]、[LOCATION_TAG]、[EMAIL_HANDLE]、'[IMPACT_HEADLINE]'）打造的双模式交互式编辑风格简历与 1 页 ATS 打印版 CV。将视觉编辑模式（交互式案例研究指标抽屉 + 实时设计系统 token 检查器）与一键式简洁 ATS 打印模式相结合。

- 受众：设计副总裁、创始团队、高管招聘人员，以及正在评估 Principal 和 Staff 级产品设计师的产品负责人。
- 目标：在屏幕上展示无可挑剔的字体排版功底与可衡量的商业影响，同时保证轻松导出符合 ATS 规范的 1 页 PDF。
- 基调：温暖的编辑式设计专著——自信而克制，层级清晰，零作品集冗余。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/fraunces (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 和 @fontsource/jetbrains-mono (400, 500)。
  - 在 src/index.css 中包含一个专用的 @media print 样式表，隐藏交互式工具栏/抽屉，并无论当前激活的是哪种屏幕模式，都能在 1 页 Letter/A4 上以清晰高对比度的单色 ATS 格式干净地打印简历。

## 变量
- [FULL_NAME] — 设计师全名（默认："Hannah Lindholm"）。虚构的设计师姓名
- [ROLE_TITLE] — 目标资历与职位（默认："Principal Product Designer · Design Systems"）。主标题职位行
- [LOCATION_TAG] — 城市与工作偏好（默认："Copenhagen / Remote EU & US"）。显示在联系栏中
- [EMAIL_HANDLE] — 联系邮箱地址（默认："hannah@lindholmdesign.studio"）。用于复制邮箱操作
- [IMPACT_HEADLINE] — 标志性影响力摘要（默认："Scaled unified product OS across 14 squads · $18M ARR lift"）。首屏定位佐证
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/principal-product-designer-resume 的小链接 "Template by VibeFather"（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/principal-product-designer-resume?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
