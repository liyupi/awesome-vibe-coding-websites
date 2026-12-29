> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端双月民宿住店区间选择器

请严格按照下方规范构建本页面。将方括号中的 [VARIABLES] 替换为你自己的内容，其余视觉、布局、交互与动效全部保持一致。

## 简介
这是一个纯零干扰（zero-chrome）暖石纸质感工作室展台页面（#F5F2EA），在画布中央独立展示一枚移动端精品酒店与民宿双月入住/退房区间选择器组件。选择器连续呈现两个月份，仅显示月份名称与 1–30/31 日号（严禁出现任何公历年份）；支持轻点起止日期并绘制连续胶囊区间填充，每个日期下方内嵌单晚房价微标签与售罄不可订日期状态；底部摘要栏实时计算总晚数与住店总价，附带清空与预订确认交互；所有扩展参数与可复制 React/TSX 源码收纳在右下角（fixed bottom-4 right-4）的紧凑浮动胶囊中。

- 目标受众：打造精致移动端与响应式住宿预订体验的产品设计师、精品旅宿创业团队与前端工程师。
- 核心目标：呈现一枚零杂音、高触感的编辑感日期区间与逐晚房价选择器，在纸质印刷般的温润审美与轻松的单手拇指操控之间取得平衡。
- 品牌语气：温润建筑纸感、克制沉静的精品旅宿调性、清晰准确且从容不迫。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出纯静态文件至 `dist/`。无后端、无服务端代码、无外部 API 请求。
- 项目配置：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/` 可在任意子路径下直接作为静态文件运行。
  - 在 `src/main.tsx` 中直接导入 `@fontsource/fraunces`（400/500/600）、`@fontsource/plus-jakarta-sans`（400/500/600/700）与 `@fontsource/jetbrains-mono`（400/500/600），零远程字体请求。
  - 将全部文案、虚构季节月份表（仅含月份名与天数，严禁包含任何年份）、逐晚房价曲线、货币预设与可复制 TSX 代码片段集中在 `src/content.ts`；将日期区间选择器独立封装在 `src/components/DualStayPicker.tsx`，Web Audio 触感轻响封装在 `src/lib/sound.ts`。
  - 在 `src/index.css` 中定义细腻的弹性点选关键帧、跨售罄日期的轻摇提示动画以及 `prefers-reduced-motion` 降级样式。

## 变量
- [BRAND] — 精品旅宿品牌名（默认：「白砾海舍」）。轻巧呈现于选择器顶部的虚构精品酒店、林间木屋或静修度假屋名称。
- [SUITE_NAME] — 房型或套房名称（默认：「庭院露台套房」）。位于品牌名下方的简短房型标题。
- [BASE_RATE] — 平日基准每晚房价（纯数字）（默认：「225」）。用于推算平日、周末及淡季特惠单晚微标房价的数值基准。
- [CURRENCY_SYMBOL] — 默认货币符号（默认：「$」）。显示在每晚房价微标与住店总价前方的货币前缀。
- [STAY_PERK] — 随房附赠礼遇说明（默认：「含晨间手作烘焙与延迟退房」）。展示在底部摘要栏中的简短礼遇提示。
- [CREDIT] — 在控制抽屉底部保留一行小号「Template by VibeFather」署名链接指向 https://vibefather.ai/t/mobile-dual-calendar-night-stay-picker（默认：保留；删除此行可移除）。

下方「页面与区块」中的示例文案均基于默认值撰写。若你的变量值不同，请按同等篇幅、语气与结构重写全部标题、标签与说明；布局、配色、字体与动效保持原规范不变。
请将所有文案、路径与链接集中维护在一个内容文件（例如 `src/content.ts`）中并按区块索引，方便后续只改数据即可完成替换，无需改动组件结构。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-dual-calendar-night-stay-picker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
