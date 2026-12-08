> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 海底光缆网络演示文稿

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个锁定视口的 16:9 交互式海底光缆联盟推介演示文稿（[BRAND]，走廊 '[CORRIDOR]'，设计容量 '[CAPACITY]'，跨度 '[ROUTE_KM]'，标称 RTT '[RTT_MS]'）。融合深海海道测量式的瑞士美学、交互式 SVG 路由遥测、实时光学延迟/IRU 计算器，以及可点击的铠装光缆分层示意图。

- 受众：基础设施私募股权投资者、超大规模网络架构师、电信联盟合作伙伴，以及主权数字部委。
- 目标：在交互式浏览器演示文稿中，以无可置疑的技术权威性呈现一个复杂的、价值数亿美元的海底光缆工程与商业 IRU 论点。
- 基调：海道测量式的瑞士工程专著风格——深邃深海石板色画布搭配清晰的图表白分析幻灯片、海洋青色光线，以及朱红色中继器标记。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 加载相对路径的 ./assets/... 脚本和样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500、600）。
  - 构建一个真正的 16:9 宽屏幻灯片引擎，在桌面端（1440x900）零垂直溢出，在移动端（390x844）优雅地堆叠卡片呈现，支持 ArrowLeft/ArrowRight、Space、G（9 张幻灯片概览网格模态框）、N（演讲者备注抽屉）、F（全屏）以及可点击的进度点。
  - 用确定性精确 SVG 制作所有可视化：水深等深线剖面 + 交互式跨洋登陆站地图、可点击的同心海底电缆铠装横截面、交互式 Fiber-Pair / Wavelength / IRU Term 收入与延迟模拟器，以及资本支出瀑布图。

## Variables
- [BRAND] — 海底光缆联盟名称（默认："PelagicNet"）。虚构的海底电信基础设施品牌
- [CORRIDOR] — 主要跨洋路由走廊（默认："Lisbon — Azores — Halifax — Dublin"）。海底主干沿线的登陆站
- [CAPACITY] — 光缆总设计容量（默认："480 Tbps"）。头条光学吞吐量指标
- [ROUTE_KM] — 海底路由总长度（默认："7,640 km"）。主干加分支单元的公里数
- [RTT_MS] — 快速低延迟往返时间（默认："52.4 ms"）。头条光学传播 RTT
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/subsea-fiber-cable-network-deck（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/subsea-fiber-cable-network-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
