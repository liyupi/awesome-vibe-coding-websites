> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 开源 DevTool 增长路演 Deck

严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND] 打造一套 10 页 16:9 交互式 A 轮投资人路演 Deck（`[CLI_CMD]`、「[HERO_METRIC]」）。融合利落的浅色瑞士终端排版清晰度与三大实时交互模块（Open-Core PLG 转化漏斗模拟器、可点击的开源核心与商业云边界架构图、开发者席位扩张 ARR 模型），并配备完整的键盘快捷键与打印导出 PDF 体验。

- 目标受众：开发者工具领域风险投资合伙人、开源种子/A 轮投资人及工程背景创始人。
- 核心目标：通过实时交互式 PLG 建模，直观论证自下而上的开发者采用如何可预测地转化为高 NDR 的企业云扩张。
- 风格基调：工程级透明度——瑞士杂志排版清晰度、等宽字体精确感、零空洞商业黑话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构要求：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 始终输出相对路径 `./assets/...`
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600）
  - 将全部 10 页幻灯片、PLG 漏斗公式、开源核心与商业云分层、席位扩张 ARR 默认值及演讲备注集中存放在 `src/content.ts`，并围绕 [BRAND]、[BRAND_SLUG]、[CLI_CMD]、[ROUND_LABEL] 与 [HERO_METRIC] 参数化
  - 在 `src/index.css` 中编写专用 `@media print` 样式表，打印时隐藏交互工具栏/弹窗/备注，并以精确 16:9 横向尺寸输出全部 10 页幻灯片且每页使用 `break-after: page`

## 变量
- [BRAND] — 开源核心 DevTool 名称（默认值：「铸核工具」）。虚构的开发者工具品牌
- [BRAND_SLUG] — 小写 CLI 与域名标识（默认值：「forgekit」）。用于联系邮箱与安装命令
- [CLI_CMD] — 标志性 CLI 命令片段（默认值：「forgekit dev --cache」）。展示在封面终端卡片上
- [ROUND_LABEL] — 融资阶段眉题（默认值：「A 轮 · 开源核心开发者平台」）。机密路演徽标
- [HERO_METRIC] — 封面采用率与留存亮点（默认值：「34k Stars · 152% 净美元留存率」）。封面页核心增长背书
- [CREDIT] — 在页脚保留一个小号「Template by VibeFather」链接指向 https://vibefather.ai/t/open-source-devtool-growth-pitch-deck（默认值：yes；删除此行可移除）

「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相同篇幅、基调与结构重写所有标题、段落、标签与画面内容；布局、配色、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后在不改动组件代码的前提下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/open-source-devtool-growth-pitch-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
