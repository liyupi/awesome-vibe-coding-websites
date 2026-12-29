> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端可展开撕线票根通行证

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的独立零装饰（zero-chrome）移动端齿孔撕线演出与交通电子票根通行证组件，居中陈列于温润雪花石膏画布（#F7F4EE）。遵循瑞士网格排印与温润棉纸质感、绝无虚假手机边框与外层页面装饰，带双侧半圆齿孔与虚线撕口线的票根卡片可在紧凑座位摘要存根与完整可扫码矢量 QR 检票通行证间丝滑折叠展开，内置检票亮度增强聚光开关、弹性加入卡包弹簧勾选以及可选手势解锁的 Web Audio 折纸/提示音效——全组件严禁出现任何公历年份或日期。

- 目标受众：打造电子门票、登乘票根与触感移动卡包卡片的移动端产品设计师、票务与交通前端工程师及设计系统团队。
- 核心目标：在纯净 #F7F4EE 雪花石膏舞台居中呈现单一博物馆级瑞士暖纸移动端可展开撕线票根通行证组件，默认即以标志性展开 QR 检票通行证状态亮相，兼具半圆齿孔撕线折叠动效、亮度增强开关、加入卡包弹簧勾选与一键 TSX/CSS 代码导出。
- 语气风格：温润典藏棉纸质感、利落瑞士网格排印、美术馆门票级编辑工艺，克制而富于纸张触感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource/instrument-serif (OFL-1.1)、@fontsource-variable/inter (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 以及 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource/instrument-serif`、`@fontsource-variable/inter` 与 `@fontsource-variable/jetbrains-mono`。
  - 将全部可配置默认值（[BRAND]、[EVENT_TITLE]、[VENUE_LINE]、[HOLDER_NAME]、[ACCENT_HEX]）、三套真实无日期票证预设（默认「室内乐演出季」、「城际快线列车」、「美术馆特展翼」，各自包含闸口、区域/车厢、排号/席区、座号/铺位、入场等级、检票状态与确定性票号）、瑞士油墨色板预设以及可直接复制的 TSX/CSS 代码片段集中维护在 `src/content.ts`。
  - 将程序化 Web Audio API 合成音效（展开/收起撕线票根时的轻脆折纸微响、切换亮度增强的柔和轻触声以及加入卡包的双音柔美提示音）封装在 `src/lib/sound.ts`，严格在用户手势后初始化且默认静音。
  - 按清晰模块拆分组件：`src/components/TicketStubPass.tsx`（温润典藏纸张齿孔卡片、与舞台底色完美吻合的左右半圆缺口、瑞士四列座位网格、撕线交互折叠控制、平滑弹簧展开的下半区 QR 检票通行证、亮度增强按钮与弹性加入卡包弹簧勾选按钮）、`src/components/QrMatrixSvg.tsx`（确定性清晰 25x25 建筑级内联 SVG QR 矩阵与经典定位回字块、静区及细微光学防伪扫光——零外部 API），以及 `src/components/StageControls.tsx`（严格固定于 `fixed bottom-4 right-4` 且带强制 `data-vf-stage-chrome` 属性的悬浮 Controls & Code 胶囊）。

## 变量
- [BRAND] — 虚构场馆或交通发行方名称（默认：「暮声音乐厅」）。印于票根顶眉的虚构建筑音乐厅、文化场馆或轨道交通品牌名。
- [EVENT_TITLE] — 演出项目或线路名称（默认：「室内声学独奏季」）。简洁 2–4 词的文化节目或城际快线名称（严禁包含公历日期或年份）。
- [VENUE_LINE] — 厅堂与检票口位置行（默认：「北翼穹顶厅 · 04 号检票口」）。简短场馆分区与入口闸口或站台标识（零日期、零时钟时刻）。
- [HOLDER_NAME] — 虚构持票人姓名（默认：「林予澄」）。印于瑞士座位信息行的虚构观众或乘客姓名。
- [ACCENT_HEX] — 瑞士主油墨强调色 HEX（默认：「#D9381E」）。用于顶眉定位色条、优先闸口微标与撕线强调色的瑞士朱砂红油墨色。
- [CREDIT] — 在页脚（Controls 抽屉底部）保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-expandable-ticket-stub-pass（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-expandable-ticket-stub-pass?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
