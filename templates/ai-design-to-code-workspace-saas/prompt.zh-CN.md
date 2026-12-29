> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AI 可视化设计转代码 SaaS 工作台官网

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND]（虚构品牌「织框 AI / LoomFrame AI」，研发总部位于 [CITY]）打造的高转化精密深色玻璃质感开发者 SaaS 产品官网，聚焦 AI 可视化画布直出生产级 React 代码工作台。首屏内置交互式分屏工作台，支持访客在线框蓝图（Wireframe Layout）、精雕毛玻璃界面（Polished Glass UI）与纯净 TSX/Tailwind 代码输出之间实时切换，并配备即时设计令牌切换器、多框架导出标签页、可交互组件树 AST 管线检视器以及带实时席位估算器的透明团队定价。

- 目标受众：评估可视化画布直出代码工作流的前端工程师、设计工程师、产品设计师与开发者工具创业团队。
- 核心目标：借助首屏真正可交互的设计转代码分屏工作台，在五秒内向开发者证明零冗余代码质量与零漂移令牌保真度，并辅以多框架标签页、工程编译遥测、团队定价计算器与静态试用弹窗，在 1440x900 桌面端与 390x844 移动端均流畅可用。
- 语气风格：精密深色工程仪器质感、通透毛玻璃层次深度、锋利 1px 光学细描边、清晰语法高亮排印与克制专业的技术权威感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build.sourcemap: false`，确保相对静态路径解析稳定且不输出 source maps。
  - 在 `src/main.tsx` 中本地引入 `@fontsource/space-grotesk`（字重 500、600、700）、`@fontsource/inter`（字重 400、500、600）与 `@fontsource/jetbrains-mono`（字重 400、500、600）。
  - 在 `src/content.ts` 中集中维护所有品牌变量（[BRAND]、[HEADLINE]、[TAGLINE]、[PRIMARY_CTA]、[CITY]、[ACCENT_COLOR]）、工作台组件预设、设计令牌色板、多框架代码模板、Bento 指标、定价套餐与 FAQ 条目。
  - 在 `src/lib/codeGen.ts` 中实现确定性实时代码合成器，根据当前首屏工作台状态（选中组件预设、强调色令牌、圆角阶梯、间距密度与表面模式）动态输出格式工整、语法高亮的 React TSX + Tailwind、Vue 3 SFC、Svelte 5 与 CSS Design Tokens 代码。
  - 在 `src/lib/sound.ts` 中通过 Web Audio API 合成克制清脆的机械开关轻点声与复制确认轻音，默认静音且严格在用户首次交互后解锁，并在顶部导航栏提供清晰的静音切换开关。

## 变量
- [BRAND] — AI 设计转代码平台品牌名（默认：「织框 AI」）。展示在导航栏、工作台顶栏与页脚的虚构开发者 SaaS 品牌名称。
- [HEADLINE] — 首屏核心主标题（默认：「画布所见即所得，一键直出整洁 React。」）。置于交互式分屏工作台上方的 6–14 字高冲击力开发者主标题。
- [TAGLINE] — 首屏技术副标题（默认：「在线框蓝图、毛玻璃实景 UI 与严格类型 TSX + Tailwind 代码间瞬时切换，设计令牌零漂移。」）。一句凝练具体的技术说明，点明可视化画布到代码的编译引擎价值。
- [PRIMARY_CTA] — 主行动按钮文案（默认：「免费打开画布」）。用于顶部导航栏、首屏主按钮与定价卡片的主转化按钮文案。
- [CITY] — 虚构研发总部城市（默认：「旧金山 · 加州」）。克制呈现在页脚元信息栏中的所在城市。
- [ACCENT_COLOR] — 默认光学强调色 HEX（默认：「#6366F1」）。用于工作台激活态、视觉焦点高亮与主按钮的电光靛紫主强调色。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/ai-design-to-code-workspace-saas（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ai-design-to-code-workspace-saas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
