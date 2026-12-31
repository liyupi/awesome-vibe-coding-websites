> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 品牌重塑与视觉识别规范演示文稿

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余全部保持不变。

## 简介
一套由 [STUDIO_NAME] 为 [BRAND] 编制的 12 页 16:9 瑞士编辑风全球品牌识别与重塑规范演示文稿（[EDITION_TAG]）。它将暖色档案纸极简美学与国际朱红、建筑钴蓝的强排版纪律融为一体，支持覆盖全部 12 页的全局浅色/深色品牌极性实时切换、完整 Keynote 交互控制（方向键、总览网格、带实时计时器的演讲者备注抽屉、全屏模式、12 页 16:9 一页一帧打印导出 PDF），并在幻灯片内直接嵌入四大交互式设计系统沙盒（标志留白与制图网格检查器、可实时编辑样文的模数字阶测试器、WCAG 对比度色卡测试器与动效缓动曲线签名预览器）。

- 目标受众：审阅并审批完整企业视觉识别系统的品牌委员会高管、CMO、创意总监、产品设计负责人与全球市场团队。
- 核心目标：将品牌规范提案从静态 PDF 转化为可触达、可实时验证的浏览器 Keynote，让决策者现场检验标志几何结构、动态测试字阶与对比度、预览动效签名、跨应用样机切换明暗极性，并一键导出整洁的 12 页 PDF 手册。
- 整体语气：编辑感、建筑感、权威、沉静且结构严密——以瑞士排版清晰度与扎实设计参数说话，零营销空话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保相对资源在任意子路径下干净加载且零 source maps
  - 在 `src/main.tsx` 中直接引入 `@fontsource/fraunces`（400、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/ibm-plex-mono`（400、500、600）——严禁引用任何外部字体 CDN
  - 配置 Tailwind 主题 `fontFamily` 令牌：`serif`（'Fraunces'）、`sans`（'Plus Jakarta Sans'）、`mono`（'IBM Plex Mono'），并在根节点/主题容器上定义 CSS 自定义属性，使全局浅色（暖色档案纸）与深色（碳黑铸造厂）品牌极性切换在全部 12 页间流畅过渡
  - 将全部幻灯片标题、审计指标、品牌原则、标志几何规则、色板参数、模数字阶默认值、动效曲线、落地阶段与演讲者备注集中在单个强类型 `src/content.ts` 模块中
  - 将当前激活页码与哈希路由（`#/slide/1` 至 `#/slide/12`）保持同步，无哈希或页码越界时默认展示第 1 页
  - 添加专用 `@media print` 样式表，采用 `@page { size: 16in 9in; margin: 0; }` 隐藏全部演示控制栏、抽屉、弹窗与署名提示，按顺序将全部 12 页挂载于完整 16:9 打印容器内并启用 `break-after: page` 与 `print-color-adjust: exact`

## 变量
- [BRAND] — 品牌重塑客户名称（默认值：「巨石铸造」）。正在推进视觉识别焕新的虚构品牌名，展示于标志样张、应用样机与页眉中。
- [TAGLINE] — 品牌提案封面标题（默认值：「面向现代全球系统的建筑级视觉秩序」）。展示在第 1 页封面的编辑风核心主张。
- [EDITION_TAG] — 文档版本徽标（默认值：「品牌识别系统提案 · 第四版」）。展示在封面胶囊与幻灯片微页眉中的版本标识，不含公历年份。
- [STUDIO_NAME] — 承制设计事务所名称（默认值：「隼翼设计事务所」）。编制该品牌手册的虚构识别设计工作室。
- [CONTACT_EMAIL] — 品牌管理台联系邮箱（默认值：「brand@monolithfoundry.example」）。展示在第 12 页的品牌治理邮箱，支持一键复制确认。
- [CREDIT] — 在页脚保留一个低调的 "Template by VibeFather" 署名链接，指向 https://vibefather.ai/t/brand-rebrand-identity-guideline-deck（默认：是；删除此行即可移除）。

以下「页面与区块」中的示例文案均按默认值编写。如果你的变量值不同，请按新值重写所有标题、段落、标签与样张文案——保持相同篇幅、语气与结构；布局、配色、字体与动效规范严格保持不变。
请将全部文案、资源路径与链接统一存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，确保后续替换内容时无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/brand-rebrand-identity-guideline-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
