> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 空间磨砂玻璃日历预约组件

请严格按照下方规范构建本页面。将 `[VARIABLES]` 替换为你自己的内容，其余视觉、布局、字体与动效规范保持不变。

## 简介
为 [BRAND] 打造一款博物馆级独立 UI 组件：具备日光光学折射质感的空间磨砂玻璃日历预约卡片，内置主持人与会议时长/实时时区切换侧栏、触感月历选日网格（仅展示月份名与日期数字，严禁出现任何四位公历年份）、弹簧可选时段列表，以及卡片内原位呈现的即时预约确认回执。整个页面仅在纯色统一的冷调日光影棚画布（`#F5F5F7`）中央呈现这一枚独立组件，严禁在周围添加任何页眉、导航栏、营销文案或页脚；将可选控制台及可复制的 React / Tailwind TSX 代码抽屉收纳进固定于视口右下角、外层带有 `data-vf-stage-chrome` 属性的极简悬浮胶囊中。

- 目标受众：希望在独立工作室站点、顾问服务页或现代 SaaS 弹窗中直接嵌入精致磨砂玻璃日程预约流程的创始人、设计团队与前端工程师。
- 核心目标：交付一款极具触感与光学通透感的日光玻璃预约卡片（最大宽度 `760px`），打开即处于选中日期与可用时段就绪的经典状态，支持丝滑的时区换算与卡片内预约回执切换，在 `390px` 移动端同样清爽零溢出，并在角落抽屉内提供可直接复制的 TSX 代码。
- 设计气质：澄澈透亮、静谧光学层次、精准细腻的日光磨砂玻璃触感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 环境配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保任意子路径静态托管正常且不生成 Source Map。
  - 在 `src/main.tsx` 中引入自托管字体包 `@fontsource/plus-jakarta-sans`（字重 500、600、700）、`@fontsource/inter`（字重 400、500、600）与 `@fontsource/jetbrains-mono`（字重 400、500、600）。
  - 将主持人资料、会议时长选项、时区偏移量、月历编排（十月、十一月、十二月，绝不含任何四位年份）及基准 UTC 时段表集中存放于 `src/content.ts`，确保切换时区或时长时时段换算完全确定、准确无误。
  - 将微妙的日光折射环境光晕严格限定在居中卡片背后的局部区域（紧贴组件容器内部的径向渐变层，在抵达视口外缘前完全衰减至 0%），使外层影棚画布保持纯色统一的 `#F5F5F7`，同时让磨砂玻璃卡片呈现出真实的 `backdrop-filter` 光学毛玻璃质感与高光描边。
  - 在 `src/sound.ts` 中通过 Web Audio API 合成轻盈的玻璃轻叩与确认清音，严格在用户首次交互后生效，可由右下角悬浮控制胶囊中的静音开关控制。

## 变量
- [BRAND] — 工作室或主办品牌（默认：「椴木工作室」）。展示在主持人资料旁的虚构工作室或顾问机构名称。
- [HOST_NAME] — 主持人姓名（默认：「林澄」）。展示在左侧预约栏及确认回执中的虚构主持人姓名。
- [SESSION_TITLE] — 预约会议主题（默认：「设计系统架构评审」）。显示在预约卡片与确认回执中的简明会议名称。
- [DEFAULT_TIMEZONE] — 默认时区标识（默认：「America/New_York」）。首次加载默认选中的时区（支持 America/New_York、Europe/London、Asia/Tokyo、America/Los_Angeles 或 UTC）。
- [CREDIT] — 保留指向 https://vibefather.ai/t/spatial-glass-calendar-booking-widget 的小型「Template by VibeFather」署名链接（默认：保留；删除此行即可移除）

下方「页面与区块」中的示例文案均基于默认值撰写。若你修改了变量值，请同步改写所有标题、标签与说明文字，保持相近字数、语气与结构；版式、配色、字体与动效规范保持不变。
请将全部文案、时区配置与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续直接替换内容而无需修改组件结构。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/spatial-glass-calendar-booking-widget?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
