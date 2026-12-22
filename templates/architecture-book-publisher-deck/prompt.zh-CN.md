> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 建筑书籍出版社演示文稿

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
面向独立建筑图书出版社 [BRAND]（“[SEASON_LIST]”、“[PRINT_CRAFT]”、“[DIST_BADGE]”）打造的 10 页 16:9 温润美术馆亚麻纸风格书目与编辑部路演演示文稿。内置交互式瑞士裸脊平摊装帧与纸张克重书脊厚度可视化 SVG、精选建筑专著聚焦卡片，以及实时胶印印数与读者预售利润率测算模型。

- 受众：美术馆书店买手、委托出版专著的建筑事务所、艺术图书发行商以及精装印本赞助读者。
- 目标：以苏黎世建筑出版社书目般的克制触感，呈现实体印制工艺细节与透明的图书出版单位经济模型。
- 调性：美术馆专著般的沉静质感——温润无涂布纯棉纸、利落的衬线书刊排印、朱红布脊强调色，以及坦诚的实体装帧工艺美感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中始终设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 脚本与样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 @fontsource/cormorant-garamond (500, 600, 700)、@fontsource/plus-jakarta-sans (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在 1440x900 桌面端严格锁定为零溢出 16:9 演示舞台，支持 Left / Right / Space / Home / End 翻页键、幻灯片总览网格（`G`）、演讲者备注（`N`），并在 390x844 移动端切换为响应式纵向书目卡片流。

## 变量
- [BRAND] — 建筑书籍出版社名称（默认：“四开书脊社”）。虚构的独立建筑图书出版品牌
- [BRAND_SLUG] — 小写域名标识（默认：“quartospine”）。用于书业发行联系邮箱
- [SEASON_LIST] — 当季书目标题（默认：“秋季刊 · 建筑专题著作”）。不含公历年份的季节书目标签
- [PRINT_CRAFT] — 核心书籍印制工艺规格（默认：“三色调胶印 · 裸脊亚麻装帧 · 150 gsm”）。封面工艺副标题
- [DIST_BADGE] — 书店发行渠道背书（默认：“58 家美术馆书店 · 限量印制 2,500 册”）。不含公历年份的渠道徽章
- [CREDIT] — 在页脚保留一个低调的“Template by VibeFather”链接指向 https://vibefather.ai/t/architecture-book-publisher-deck（默认：保留；删除本行即可移除）

“页面与区块”下的文案均按默认值编写。如果你的变量值不同，请围绕你的设定重写每一处标题、段落、标签与配图——保持相近篇幅、语气与结构。布局、配色、字体与动效保持如下规范。
请将所有文案、图片路径与链接集中存放在同一个内容文件中（例如 `src/content.ts`），按区块键名索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/architecture-book-publisher-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
