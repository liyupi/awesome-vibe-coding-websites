> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# AI 短视频智能切片 SaaS 官网

请严格按照以下规范构建此网站。仅将 `[VARIABLES]` 替换为你自己的内容，其余设计、结构与交互保持不变。

## 简介
为聚焦 [PRODUCT_FOCUS] 的 AI 长视频转短视频切片与动态字幕工作室 [BRAND] 打造高转化精密暗黑 SaaS 商业官网。首屏以完全可交互的浏览器切片工作台为核心：访客可在 3 档示例长节目之间自由切换（或模拟拖入本地录屏），实时观看 AI 高光峰值在 HTML5 Canvas 音频波形上点亮，在 3 条生成的短视频之间切换预览实时动态蹦字字幕与多说话人智能构图，实时切换画幅比例（9:16、1:1、16:9）与字幕风格，并查看四维传播潜能评分拆解。页面下方衔接 4 卡交互式能力 Bento 网格、实时省时与降本 ROI 计算器、6 张创作者与制片团队真实感评价墙、支持月付/年付切换的三档定价表（Creator Pro 月付 [PRO_PRICE_MONTHLY]/月、年付 [PRO_PRICE_ANNUAL]/月）、精炼技术 FAQ 以及本地即时试用工作区创建弹窗。

- 目标受众：播客制作人、独立视频教育者、内容代理机构、B2B 市场内容团队，以及正在评估自动化短视频分发与动态字幕流水线的 SaaS 创始人。
- 核心目标：在首屏直接通过可上手的切片模拟器验证工具速度与字幕水准，在 ROI 计算器中量化每周节省的工时与预算，并引导高意向访客进入 Creator Pro 或 Studio Team 试用弹窗。
- 语气风格：利落、工程化、高响应、扎实可信——像一支为日更制片团队打造的精密视频工程工具，杜绝浮夸营销空话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化与工程配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`，保证静态资源在任意嵌套路径下稳定解析且不输出 source map。
  - 在 `src/main.tsx` 中引入自托管 Fontsource 字体：`@fontsource/space-grotesk/500.css`、`600.css`、`700.css`，`@fontsource/inter/400.css`、`500.css`、`600.css`、`700.css`，以及 `@fontsource/jetbrains-mono/400.css`、`500.css`、`600.css`。
  - 在 `tailwind.config.js` 中配置自定义设计令牌，映射展示字体（`Space Grotesk`）、界面正文（`Inter`）、等宽字体（`JetBrains Mono`），以及黑曜石暗幕（`#07080C`）、精密深岩灰（`#0E1118`）、1px 玻璃细线（`#242B3D`）、电光紫脉（`#7C5CFF`）、流光青（`#22D3EE`）、传播薄荷绿（`#34D399`）与峰值琥珀（`#F59E0B`）。
  - 将全部品牌变量、3 档示例节目（每档含 3 条切片、时间戳逐词数组、四维传播分与波形包络）、能力模块、客户评价、定价方案与 FAQ 集中管理在强类型单文件 `src/content.ts` 中。
  - 编写轻量级 `src/lib/sound.ts` Web Audio 合成模块，提供柔和界面刻度音、AI 扫描光束脉冲音、切片切换咔嗒音与工作区开通和弦；严格在用户点击后初始化并服从顶栏 SFX 开关。
  - 根布局启用 `overflow-x-clip` 并结合 `ResizeObserver` 自适应 Canvas 尺寸，确保 1440x900 桌面端与 390x844 移动端均零横向溢出。

## 变量
- [BRAND] — SaaS 产品名称（默认：「切脉智剪 CutPulse」）。虚构 AI 视频智能切片与动态字幕 SaaS 品牌名。
- [PRODUCT_FOCUS] — 核心源内容类型（默认：「播客、深度访谈与长视频节目」）。该工具重点处理的长视频题材。
- [PRO_PRICE_MONTHLY] — Creator Pro 月付价格（默认：「$29」）。主推 Pro 方案按月订阅价格。
- [PRO_PRICE_ANNUAL] — Creator Pro 年付折算月价（默认：「$19」）。按年计费时的折算月均价格。
- [PRIMARY_CTA] — 主转化按钮文案（默认：「免费开启试用」）。用于顶栏、首屏与底部横幅的高转化主按钮文字。
- [CREDIT] — 在页脚保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/ai-short-clip-repurposing-saas-landing（默认：yes；删除本行即可移除）。

以下「页面与区块」中的示例文案按默认值撰写。若你修改了变量值，请同步改写每一处标题、段落、标签与画面语义，保持相同的篇幅、语气与结构，布局、色彩、排版与动效保持不变。
将全部文案、素材路径与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续只改内容不动组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ai-short-clip-repurposing-saas-landing?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
