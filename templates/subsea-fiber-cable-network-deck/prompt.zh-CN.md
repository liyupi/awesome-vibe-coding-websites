> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 海底光缆网络演示文稿

请严格按照以下规范构建此网站。将其中的 [VARIABLES] 替换为你自己的内容；其余部分请保持不变。

## 简介
一套锁定视口 16:9 比例的交互式海底光缆财团路演演示文稿（[BRAND]，核心走廊「[CORRIDOR]」，设计容量「[CAPACITY]」，总路由跨度「[ROUTE_KM]」，旗舰往返时延「[RTT_MS]」）。融合深海水文测绘瑞士网格美学与交互式 SVG 路由遥测、实时光传输时延/IRU 收益计算器，以及可点击剖析的铠装海缆多层截面图。

- 目标受众：基础设施私募股权投资机构、超大规模网络架构师、国际电信财团伙伴及国家数字基建主管部门。
- 核心目标：在交互式浏览器演示文稿中，以极具说服力的工程权威感清晰呈现数亿美元级海底光缆项目的工程架构与商业 IRU 投资逻辑。
- 视觉与语气：水文测绘瑞士工程专著风——深渊板岩海军蓝画布与清爽海图白分析页交替排布，点缀海洋青色光脉冲束与朱红中继器标记。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中始终设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中本地引入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500, 600)。
  - 构建真正的 16:9 宽屏幻灯片引擎：桌面端（1440x900）零垂直溢出，移动端（390x844）优雅降级为纵向卡片堆叠；支持 ArrowLeft/ArrowRight 翻页、Space 推进、G（9 页总览网格弹窗）、N（演讲者备注抽屉）、F（全屏切换）以及可点击的进度圆点。
  - 所有可视化图表均以确定性高精度 SVG 绘制：水深等深线剖面图 + 交互式跨洋登陆站海图、可点击同心圆海底铠装光缆横截面、交互式纤对/波长/IRU 租期收益与时延模拟器，以及资本开支瀑布图。

## 变量
- [BRAND] — 海底光缆财团名称（默认：「深海光网」）。虚构海底通信基础设施品牌
- [CORRIDOR] — 主跨洋路由走廊（默认：「里斯本 — 亚速尔 — 哈利法克斯 — 都柏林」）。海底干线沿途登陆站
- [CAPACITY] — 光缆总设计容量（默认：「480 Tbps」）。核心光传输吞吐量指标
- [ROUTE_KM] — 海底总路由长度（默认：「7,640 km」）。主干线加分支单元总公里数
- [RTT_MS] — 直达低时延往返时间（默认：「52.4 ms」）。旗舰光信号传播往返时延
- [CREDIT] — 在页脚保留一行小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/subsea-fiber-cable-network-deck（默认：yes；删除本行即可移除）

「页面与区块」中的文案均围绕默认值撰写。如果你的变量值不同，请按相同的篇幅、语气和结构重写每一处标题、段落、标签与画面文案。布局、配色、字体与动效须严格保持不变。
请将所有文案、图片路径与链接集中存放在同一份内容文件中（例如 `src/content.ts`），按区块键名组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/subsea-fiber-cable-network-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
