> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 实时协作电子表格与 BI 建模 SaaS

严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的值；其余设计、布局与交互保持不变。

## 简介
为总部位于 [CITY] 的实时多人协作电子表格与自动化财务建模工作台 [BRAND] 打造的商业 B2B SaaS 落地页。首屏直接内嵌真正可编辑的实时财务网格，支持真实公式联动计算、行内 SVG 迷你趋势图（Sparklines）、情景预设切换与模拟协作者在线光标，随后依次呈现可筛选的模型模板库、交互式单元格血缘依赖图以及透明的按席位定价计算器。

- 目标受众：希望用实时多人财务模型替代脆弱传统表格的财务负责人、RevOps 分析师、创业公司创始人及运营团队。
- 核心目标：让访客在 5 秒内直接在首屏表格中编辑真实数值、体验公式秒级联动与预设业务模型，进而开启免费工作区试用。
- 视觉与文案语气：沉静、澄澈、理性分析且值得信赖——通透日光办公软件质感融合瑞士精密财务排版，零营销噪音。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出纯静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 环境配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保静态子路径部署时路径无误且不生成 source maps。
  - 在 `src/main.tsx` 中引入 `@fontsource/plus-jakarta-sans` (500, 600, 700)、`@fontsource/inter` (400, 500, 600) 与 `@fontsource/jetbrains-mono` (400, 500, 600)。
  - 将全部品牌文案、初始工作簿模型、模板库配置、血缘依赖图、定价方案与 FAQ 条目集中存放在 `src/content.ts`，修改变量即可整站同步更新。
  - 纯 TypeScript 与 React 实现实时表格计算引擎、情景预设、行内 SVG 迷你趋势图与单元格血缘 SVG 依赖图，零外部图表 CDN 或后端 API。

## 变量
- [BRAND] — 产品品牌名（默认：「格脉云表」）。虚构的多人协作电子表格与 BI 工作台名称。
- [TAGLINE] — 首屏核心价值主张标题（默认：「让整个团队实时共编的动态财务模型」）。展示在交互式电子表格上方的精炼主标题。
- [CITY] — 公司总部城市（默认：「上海 · 张江」）。显示在克制编辑风页脚中的城市地点。
- [PRIMARY_CTA] — 主注册按钮文案（默认：「免费开启工作区」）。顶部导航、首屏与定价卡片中的主行动按钮文字。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/realtime-collaborative-spreadsheet-saas（默认：保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认值编写。当你的变量值不同时，请同步改写所有标题、段落、标签与配图描述——保持同等篇幅、语气与结构。布局、配色、字体与动效严格维持规范。
将全部文案、素材路径与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续只改内容而不必触碰组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/realtime-collaborative-spreadsheet-saas?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
