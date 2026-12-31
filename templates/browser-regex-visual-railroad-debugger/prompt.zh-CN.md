> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 浏览器正则铁路图可视化调试器

严格按照以下规范构建本网站。将 `[VARIABLES]` 替换为你的自定义值，其余设计、结构与交互保持不变。

## 简介
面向 `[BRAND]` 打造的旗舰级零后端浏览器正则表达式铁路图语法可视化器、实时匹配与替换检查器、步数复杂度与 ReDoS 灾难性回溯风险分析器、12 套生产级正则配方库，以及一键 TypeScript / Python / Go / Rust 校验代码导出器。

- 目标受众：需要调试、讲解与加固正则表达式的软件工程师、安全审计员、平台开发者及计算机课程讲师。
- 核心目标：让开发者以清晰的交互式 SVG 铁路流程图直观检视复杂正则结构，实时验证匹配与替换结果，在上线前拦截灾难性回溯陷阱，并一键导出地道的多语言校验代码。
- 视觉与语气：精密光学仪器风格——利落、工程化、专注，在高信息密度下依然沉稳克制，杜绝营销空话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。零后端、无服务端代码、无外部 API 调用。
- 项目配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保所有静态资源在静态托管环境下通过相对路径正确解析且不产出 source map。
  - 在 `src/main.tsx` 中引入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600）与 `@fontsource/jetbrains-mono`（400、500、600、700）。
  - 在 `tailwind.config.ts` 中配置自定义色彩与 fontFamily 词元（display: Space Grotesk，sans: Inter，mono: JetBrains Mono）。
  - 将全部品牌元数据、界面文案、12 套生产级正则配方、测试语料、速查词条与导出模板元数据集中维护在单一文件 `src/content.ts` 中。
  - 在 `src/engine/` 下实现纯零依赖 TypeScript 引擎模块：递归下降正则 AST 解析器（`parser.ts`）、自底向上层级 SVG 铁路图布局器（`layout.ts`）、有界步数 NFA 执行轨迹模拟与 ReDoS 静动态分析器（`redos.ts`）、匹配/替换求值器（`matcher.ts`）以及多语言代码生成器（`exporter.ts`）。
  - 在 `src/engine/sound.ts` 中通过 Web Audio API 合成克制的可选机械微动点击音效，仅在首次用户手势后生效，并由顶部命令栏的静音/开启按钮显式控制。

## 变量
- `[BRAND]` — 工作台品牌名称（默认：“轨式正则工坊”）。显示在顶部命令栏、页面标题、导出代码注释及页脚。
- `[TAGLINE]` — 顶部提示与代码导出头部的简短副标题（默认：“零后端正则铁路图解析与 ReDoS 回溯审计台”）。控制在 68 个字符以内。
- `[DEFAULT_DOMAIN]` — 示例 URL、邮箱与日志测试语料中使用的虚构域名（默认：`api.kestrel-grid.example`）。始终使用 `.example` 或 `.invalid` 结尾的虚构域名，不得使用真实厂商域名。
- `[DEFAULT_NAMESPACE]` — 生成 TypeScript / Python / Go / Rust 校验代码时使用的标识符前缀（默认：`rail_validator`）。源自产品名的小写 snake_case 标识符。
- `[CREDIT]` — 在页脚保留指向 https://vibefather.ai/t/browser-regex-railroad-visual-debugger 的轻量 “Template by VibeFather” 链接（默认：是；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写全部标题、段落、标签与示例数据；布局、配色、字体与动效保持不变。
将全部文案、素材路径与链接集中在单一内容文件（例如 `src/content.ts`）并按区块键值组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/browser-regex-visual-railroad-debugger?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
