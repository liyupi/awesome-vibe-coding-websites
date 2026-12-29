> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 移动端金属箔刮刮卡中奖揭晓

请严格按照下方规范构建本页面，用你自己的业务内容替换 [VARIABLES] 中的变量值，其余布局、色彩、字体与交互细节保持不变。

## 简介
构建一个独立的零外框移动端真实 HTML5 Canvas 金属拉丝金箔刮刮乐奖券 UI 组件，居中展示于纯净的暖象牙色画布（#F6F3EC）上。指针与触控滑动可细腻刮除程序化绘制的拉丝金箔涂层，伴随金属碎屑粒子飞落与可选 Web Audio 刮擦质感音效，逐步揭开下方编辑风凸版印刷折扣礼遇；刮除比例达到 55% 时自动平滑消融剩余涂层并绽放彩带粒子，解锁一键「复制兑换码」与「换一张新卡」发牌重置功能，并在右下角固定带有 data-vf-stage-chrome 属性的紧凑 Controls / Code 悬浮胶囊。

- 目标受众：需要在 React 移动电商、会员体系或互动营销活动中引入高质感触感刮奖机制的前端工程师、增长设计师与独立开发者。
- 核心目标：交付一套 Pro 级别、拥有真实程序化金属箔质感、顺滑移动端触控物理反馈且附带可复制 TSX 集成代码的展陈级刮刮卡组件。
- 语气风格：温暖、富有纸感、编辑精致且具仪式感——仿佛一张厚实棉质凸版印艺配烫金覆膜的实体礼遇券。

## 技术栈
- 框架：Vite 6 + React 19 + TypeScript
- 样式：Tailwind CSS v4
- 依赖库：motion (MIT), lucide-react (ISC), @fontsource-variable/fraunces (OFL-1.1), @fontsource-variable/dm-sans (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 Vite 中配置 base: './' 与 build.sourcemap: false，确保静态构建可在任意子路径下直接运行且不输出 source map。
  - 在 src/main.tsx 中直接引入 @fontsource-variable/fraunces、@fontsource-variable/dm-sans 与 @fontsource/jetbrains-mono，零外部 CDN 字体请求。
  - 将全部文案、4 套可轮换奖券内容、3 种金属箔配色（拉丝金、纯银、玫瑰铜）及可复制 TSX 代码集中管理在 src/content.ts 中。
  - 在 src/lib/sound.ts 中通过 Web Audio API 合成随滑动速度变化的金属刮箔微摩擦声、轻脆按键音与温润钟琴揭晓和弦，严格在首次用户交互后解锁。
  - 将可复用的 Canvas 刮擦引擎与彩带层封装在 src/components/FoilScratchCard.tsx 中，并提供与 Code 抽屉一致的规范 TypeScript Props。

## 变量
- [BRAND] — 票面顶部的虚构门店或品牌名（默认值：「隼羽咖啡工坊」）。以编辑衬线体印于棉纸票面上方。
- [CARD_SUBTITLE] — 引导用户刮开涂层的简短提示语（默认值：「轻刮拉丝金箔，揭晓你的工坊专属礼遇。」）。位于品牌标题下方的精炼引导语。
- [PRIZE_HEADLINE] — 刮开金属箔后展现的核心优惠标题（默认值：「全场 75 折」）。涂层下方的大号展示型奖品主视觉文案。
- [PRIZE_DETAIL] — 说明礼遇适用范围的精炼附注（默认值：「任选单一产地烘焙豆或手冲陶瓷礼盒」）。不含日期的简短说明。
- [REWARD_CODE] — 默认等宽优惠兑换码（默认值：「KESTREL25」）。揭晓后在齿孔撕票区解锁并支持一键复制。
- [CREDIT] — 保留指向 https://vibefather.ai/t/mobile-scratch-card-prize-reveal 的低调「Template by VibeFather」署名链接（默认：保留，仅置于 Controls 抽屉底部而非开放画布；删除此行即可移除）

下方「页面与区块」中的文案以默认变量值编写。如果你的变量值不同，请按同等篇幅、语气与结构改写全部标题、提示语与说明；布局、配色、字体与动效保持不变。
请将全部文案、奖品配置与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块索引，方便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/components/mobile-scratch-card-prize-reveal?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
