> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 昼夜节律断食窗口追踪器

严格按照以下说明构建此网站。请将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
一款静谧的无边框日光石灰岩与鼠尾草绿风格移动端 PWA 昼夜节律断食追踪应用（[BRAND]，默认方案「[DEFAULT_PROTOCOL]」、「[HYDRATION_GOAL]」、「[STREAK_BADGE]」）。实时追踪已断食时长与 4 个清晰的代谢阶段里程碑，一键记录饮水与电解质杯数，并在 `localStorage` 中以整洁图表呈现 14 天断食窗口坚持记录，绝不使用虚假手机外壳边框。

- 目标受众：间歇性断食实践者、昼夜节律健康爱好者、注重日间思绪清明的创业者，以及消费级移动端 PWA 构建者。
- 核心目标：提供一个沉静可信、远离喧嚣推销与虚假机壳装饰的断食陪伴工具——打开应用，一瞥当前代谢阶段，轻点记一杯水，随即安心继续生活。
- 视觉基调：温暖的地中海日光疗愈美学——温润石灰岩亚麻纸感、沉静深橄榄绿、舒缓的圆形几何比例与 48px+ 高触感移动按钮。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/fraunces (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态文件输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 务必在 `vite.config.ts` 中设置 `base: './'` 与 `build.sourcemap: false`，确保 `dist/index.html` 加载相对路径 `./assets/...` 的脚本和样式表（绝不使用绝对路径 `/assets/...`）。
  - 在 `src/main.tsx` 中引入 `@fontsource/fraunces`（500、600、700）、`@fontsource/plus-jakarta-sans`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 严格构建为无边框响应式移动端 PWA：在 390x844 移动端呈现贴边原生质感界面与吸底 3 标签导航栏（`计时`、`阶段`、`历史`），在 1440x900 桌面端自然舒展为居中双栏日光静修空间，绝不使用任何虚假手机边框。
  - 预置一条正在进行中的活跃断食记录（例如 16 小时窗口中已进行 13 小时 24 分），基于真实时间戳差值每秒精准跳动，使页面载入瞬间代谢圆环与已用时钟即刻鲜活运转，并在 `localStorage` 中完整持久化开始、结束与修改开始时间状态。

## 变量
- [BRAND] — 昼夜节律断食 PWA 名称（默认：「曦律断食」）。原创暖调日光健康应用名称
- [BRAND_SLUG] — 小写标识句柄（默认：「xilvfast」）。用于 `localStorage` 键名前缀
- [DEFAULT_PROTOCOL] — 默认断食比例标签（默认：「16:8 昼夜节律 · 20:00 → 12:00」）。初始激活的断食方案
- [HYDRATION_GOAL] — 每日补水与矿物质目标（默认：「8 杯水 · 零卡电解质」）。补水小组件副标题
- [STREAK_BADGE] — 当前习惯连续达标胶囊（默认：「连续 9 天节律达标」）。顶部坚持度徽章
- [CREDIT] — 在页脚保留一个小巧的「Template by VibeFather」链接，指向 https://vibefather.ai/t/circadian-fasting-window-tracker（默认：是；删除此行即可移除）

「页面与区块」中的文案按默认值编写。如果你的变量值不同，请相应重写所有标题、段落、标签与图片说明——保持相同的篇幅、语气与结构。布局、色彩、字体与动效保持如下规范。
请将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中，按区块键值组织，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/circadian-fasting-window-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
