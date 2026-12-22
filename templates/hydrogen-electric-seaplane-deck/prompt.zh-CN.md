> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 氢电水上飞机演示文稿

请严格按照以下说明构建此网站。用你的内容替换 [VARIABLES]，其余部分保持不变。

## 简介
面向 [BRAND]（“[AIRCRAFT_SPEC]”、“[RAISE_BADGE]”、“[DOCK_METRIC]”）的 10 页 16:9 包豪斯航空风格氢电支线水上飞机融资路演演示文稿。核心亮点包括交互式群岛跳岛航线与航程 SVG 探索器、正交双浮筒推进系统原理图，以及实时座公里直接运营成本测算器。

- 受众：气候航空风险投资机构、区域海岛通勤航司、滨海度假酒店机队以及港口基础设施基金。
- 目标：清晰论证无需跑道的氢电水上飞机为何能以比渡轮快 5 倍的速度联通拥堵群岛，同时将直接运营成本压低至老旧 Jet-A 涡桨机型的 56%（降低 44%）。
- 调性：包豪斯航空工程精密感——纯净机身雪花石白、警示安全橘点缀、蔚蓝航海图线条与严谨技术比例。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中始终设置 base: './' 与 build.sourcemap: false，确保 dist/index.html 通过相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/inter（400、500、600、700）与 @fontsource/jetbrains-mono（400、500、600）。
  - 在桌面端 1440x900 视口下严密锁定无溢出 16:9 演示舞台，支持 Left/Right/Space/Home/End 快捷键、幻灯片总览网格（'G'）、演讲者备注（'N'），并在移动端 390x844 下自适应切换为清爽的纵向幻灯片堆叠布局。

## 变量
- [BRAND] — 水上飞机企业名称（默认值：「北海氢翼航空」）。虚构的支线零排放水上飞机品牌
- [BRAND_SLUG] — 小写域名标识（默认值：「skagerrakaero」）。用于航空合作伙伴联系邮箱
- [AIRCRAFT_SPEC] — 座位数、航程与排放遥测指标（默认值：「19 座氢电动力 · 720 km 航程 · 仅排放水蒸气」）。封面机型规格行
- [RAISE_BADGE] — 融资轮次徽章（默认值：「A 轮出行融资路演 · 3800 万美元」）。不含年份的页眉徽章
- [DOCK_METRIC] — 港口周转与噪声优势（默认值：「10 分钟浮式码头周转 · 62 dBA 起飞噪音」）。核心运营优势
- [CREDIT] — 在页脚保留一个轻巧的「Template by VibeFather」链接指向 https://vibefather.ai/t/hydrogen-electric-seaplane-deck（默认值：yes；删除此行即可移除）

「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相同的篇幅、语气与结构重写每一条标题、段落、标签和配图说明；布局、色彩、字体和动效保持不变。
将所有文案、图片路径和链接统一存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/hydrogen-electric-seaplane-deck?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
