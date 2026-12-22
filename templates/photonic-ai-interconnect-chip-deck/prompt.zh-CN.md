> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 光子 AI 互连芯片路演 Deck

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的内容；其余设计、布局与交互规范保持不变。

## 简介
为正在打造 [CHIP_CODE]（「[ROUND_BADGE]」、「[HERO_SPEC]」）的 [BRAND] 设计的 10 页 16:9 光学半导体 B 轮融资路演演示文稿。将高密度的硅光物理原理、GPU 集群功耗节约与共封装光芯片（CPO）裸片版图转化为直观可交互的投资人可视化图表。

- 目标受众：半导体风险投资机构、超大规模云厂商基础设施架构师、晶圆代工合作伙伴及主权硬科技基金。
- 核心目标：以不可辩驳的物理级功耗与传输距离优势，证明其相对传统铜缆 SerDes 互连在十万卡级 AI 集群中的代际领先。
- 语调风格：洁净室光学工程专著——精密晶圆几何美学、犀利遥测指标，零概念炒作。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中始终设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 加载相对路径 ./assets/... 脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 在 src/index.css 中编写专用 @media print 样式表，隐藏交互式 HUD、弹窗与演讲者备注，并以标准 16:9 横向比例与 break-after: page 逐页输出全部 10 页幻灯片。

## 变量
- [BRAND] — 光子芯片公司名称（默认：「光核硅通」）。原创硅光子芯片品牌
- [BRAND_SLUG] — 小写域名标识（默认：「guanghesi」）。用于投资人联络邮箱
- [CHIP_CODE] — 旗舰光芯粒型号（默认：「LD-64T 硅光子芯粒」）。原创硅裸片型号代码
- [ROUND_BADGE] — 融资轮次眉标（默认：「B 轮融资 · $88M 硅光互连」）。机密演示文稿轮次徽标
- [HERO_SPEC] — 核心能耗与带宽指标（默认：「2.1 pJ/bit · 10 倍于铜缆传输距离」）。封面工程硬指标背书
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/photonic-ai-interconnect-chip-deck（默认：保留；删除此行即可移除）

「页面与区块」中的文案均基于上述默认值撰写。如果你的变量值不同，请按同等字数、语调与结构改写所有标题、段落、标签与画面说明；布局、配色、字体与动效规范保持不变。
请将所有文案、图片路径与链接集中在同一个内容文件（例如 `src/content.ts`）中并按区块分键管理，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/photonic-ai-interconnect-chip-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
