> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端交互式迷你选座矩阵

请严格按照以下规范构建本网站。将其中的 [VARIABLES] 替换为你自己的值，其余布局、样式与交互保持不变。

## 简介
面向 [BRAND] 打造的独立无装饰（zero-chrome）暗黑移动端影院与列车座位矩阵选择组件，居中陈列于曜石黑画布舞台（`#090A0E`）。具备发光弧形 SVG 银幕投影线、支持弹簧轻弹与 Web Audio 触感音效的普通座/VIP 尊享座/已售座交互矩阵、带一键取消的动态已选座位编号胶囊、带确认态形变的实时总价行动栏，以及右下角悬浮的 Controls & Code 工具胶囊。

- 目标受众：寻求精炼可复用暗黑模式选座原语的产品设计师、票务前端工程师与移动 Web 开发者。
- 核心目标：以真实移动端比例呈现单一高质感选座组件，带来直观的状态识别、细腻的弹簧反馈与一键代码复制。
- 语气风格：建筑感、利落、富有触感、极简克制、高度聚焦。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：motion (MIT)、lucide-react (ISC)、@fontsource-variable/inter (OFL-1.1)、@fontsource-variable/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 以及 `build: { sourcemap: false, target: 'es2020' }`。
  - 在 `src/main.tsx` 中直接引入 `@fontsource-variable/inter` 与 `@fontsource-variable/jetbrains-mono`。
  - 将全部可编辑默认值、场馆座位布局定义（影厅 6x8 与列车 6x4）、分档定价与界面文案集中维护在 `src/content.ts`。
  - 将纯 Web Audio API 选座轻响、VIP 清脆提示音、取消轻点音与已售低沉反馈合成逻辑独立封装在 `src/lib/sound.ts`，且仅在用户首次手势后解锁。
  - 将可复用选座器清晰封装在 `src/components/SeatMiniSelector.tsx`，并在 `src/components/StageControls.tsx` 中提供对应的干净可复制 TSX/CSS 代码片段。

## 变量
- [BRAND] — 场馆或轨道品牌名（默认：「光屿影厅」）。简洁展示于组件顶部的虚构影院、音乐厅或轨道交通品牌名。
- [EVENT_TITLE] — 场次或车次名称（默认：「70mm 夜曲映厅」）。虚构放映片目、演出名称或列车线路名（不含任何日历日期）。
- [SESSION_TAG] — 场次时间与厅号徽标（默认：「19:45 · 04 厅」）。仅包含当日时刻与厅号/车厢号，严禁包含公历日期或年份。
- [STANDARD_PRICE] — 普通座单价（美元）（默认：「16」）。每个普通座的整数价格。
- [VIP_PRICE] — VIP 尊享座单价（美元）（默认：「22」）。每个 VIP 尊享座的整数价格。
- [CREDIT] — 在 Controls 抽屉底部保留小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/mobile-interactive-seat-mini-selector（默认：保留；删除此行可移除）

以下「页面与区块」中的示例文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图示；布局、配色、字体与动效严格保持不变。
请将全部文案、素材路径与链接集中存放在单个内容文件（如 `src/content.ts`）并按区块键名组织，便于后续替换内容而无需修改组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-interactive-seat-mini-selector?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
