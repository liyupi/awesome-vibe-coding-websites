> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# Bento 里程碑指标卡片工作室

严格按照以下说明构建该网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 打造一款模块化 Bento 里程碑指标卡片工作室，开箱预加载「[DEFAULT_PRODUCT]」达成「[DEFAULT_METRIC]」的亮眼里程碑展示（[EXPORT_BADGE]）。创始人可自由切换配色主题、指标预设、画面宽高比、磁贴显隐以及自定义文案与数字，并完全离线导出锐利的 2x HTML5 Canvas PNG 图片。

- 目标受众：独立 SaaS 创始人、开源项目维护者、产品营销人员与专栏创作者。
- 核心目标：无需打开笨重的设计软件，数秒内将原始营收、仓库星标或用户增长里程碑转化为吸睛可分享的 Bento 视觉卡片。
- 语气风格：现代编辑级设计工具——明快考究的色彩工艺、锐利的等宽数字排版、毫不费力的细腻触感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/bricolage-grotesque (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 务必在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/bricolage-grotesque（600、700、800）、@fontsource/plus-jakarta-sans（400、500、600、700）与 @fontsource/jetbrains-mono（400、500、600）。
  - 构建真正的高分辨率 HTML5 Canvas 2x PNG 离线导出引擎，精准绘制当前生效的 Bento 布局、所选主题配色、圆角磁贴、主视觉指标、面积趋势折线图、目标进度环、引语磁贴及细腻背景颗粒，并导出真实可下载的 .png 文件。

## 变量
- [BRAND] — 工作室工具名称（默认：「格绘 BentoProof」）。虚构的视觉卡片工作室品牌
- [BRAND_SLUG] — 导出文件名前缀（默认：「bentoproof」）。用于导出的 PNG 文件名
- [DEFAULT_METRIC] — 预加载主里程碑指标（默认：「¥112,800 MRR」）。初始首屏里程碑核心数值
- [DEFAULT_PRODUCT] — 卡片预加载创业产品名（默认：「接力台 RelayDesk」）。卡片上展示的虚构 SaaS 产品名
- [EXPORT_BADGE] — 顶栏能力徽章（默认：「2x 高清 PNG · 零水印」）。顶栏品质胶囊
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/bento-milestone-metric-card-studio（默认：开启；删除本行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与视觉内容。布局、配色、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/bento-milestone-metric-card-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
