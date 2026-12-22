> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# OpenGraph 社交预览横幅工作室

请严格按照以下说明构建此网站。用你的内容替换 [VARIABLES]，其余部分保持不变。

## 简介
面向 [BRAND] 的纯离线 2x PNG/SVG 1200x630 OpenGraph 社交预览横幅工作室，初始预加载「[DEFAULT_TITLE]」（“[DEFAULT_EYEBROW]”、“[DEFAULT_HANDLE]”）。支持实时渲染锐利矢量卡片、真实模拟 X / Slack / LinkedIn / iMessage 链接展开预览效果，并在本地直接下载生产级 PNG 与 SVG 文件。

- 受众：独立 SaaS 创业者、开源项目维护者、开发者关系撰稿人、专栏与技术博客作者以及发布新功能的产品营销人员。
- 目标：让任何人都能在 30 秒内制作出专业设计水准的 1200x630 OpenGraph 预览图，精准检查各社交平台裁切效果，并纯离线导出高清 2x PNG 与完整 meta 标签。
- 调性：日光瑞士创意精密感——整洁的工作室制图台、清晰视觉层级与零延迟所见即所得响应。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/instrument-serif (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中始终设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/instrument-serif（400）、@fontsource/inter（400、500、600、700）与 @fontsource/jetbrains-mono（400、500、600）。
  - 通过确定性的纯 Canvas + 纯 SVG 双引擎渲染主 1200x630 横幅，确保离线导出的 2x PNG（2400x1260）、1x PNG（1200x630）与独立 SVG 与实时工作室画布保持逐像素一致。

## 变量
- [BRAND] — OpenGraph 工作室名称（默认值：「卡铸 OG 工坊」）。虚构的设计工具名称
- [DEFAULT_TITLE] — 初始卡片默认主标题（默认值：「在边缘节点实现 10ms 以内的 SQLite 同步」）。起始 OpenGraph 卡片主标题
- [DEFAULT_EYEBROW] — 初始卡片默认眉标（默认值：「版本 v2.4 发布 · 工程技术博客」）。起始卡片徽章文案
- [DEFAULT_HANDLE] — 默认域名/作者标识（默认值：「journal.cardforge.dev」）。显示在卡片底部及社交预览中的域名
- [CREDIT] — 在页脚保留一个轻巧的「Template by VibeFather」链接指向 https://vibefather.ai/t/opengraph-social-preview-banner-studio（默认值：yes；删除此行即可移除）

「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相同的篇幅、语气与结构重写每一条标题、段落、标签和配图说明；布局、色彩、字体和动效保持不变。
将所有文案、图片路径和链接统一存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/opengraph-social-preview-banner-studio?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
