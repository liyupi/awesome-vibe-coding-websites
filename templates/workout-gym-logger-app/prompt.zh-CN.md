> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 健身训练记录 App

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值，其余部分保持不变。

## 简介
一款暗色高能、移动优先的响应式力量训练与健身房记录 PWA（[BRAND]），服务训练者 [ATHLETE_NAME] 执行「[PROGRAM_NAME]」训练计划。移动端（<768px）采用底部四标签导航栏（今日、计划、动作库、进度）搭配悬浮组间休息计时胶囊；桌面端自适应展开为左侧导航栏与双栏训练记录及实时遥测工作台。绝不绘制虚假手机外壳。

- 受众：记录训练组数、组间歇、个人纪录（PR）与周训练总容量的力量训练者、健身爱好者及私教学员。
- 目标：提供一款健身房现场零阻力记录工具，支持一键打卡勾组、自动启动组间歇倒计时、实时 PR 突破识别及基于 `localStorage` 持久化的可视化进度追踪。
- 调性：专注干练、富有运动张力、高对比利落感，拒绝冗余废话或医疗宣称。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL)、@fontsource/inter (OFL)、@fontsource/jetbrains-mono (OFL)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中本地导入 `@fontsource/space-grotesk`（500、600、700）、`@fontsource/inter`（400、500、600、700）与 `@fontsource/jetbrains-mono`（400、500、600）。
  - 在 `src/data/workoutSeed.ts` 中预置四分化推/拉/腿训练计划、带 SVG 动作规范图的动作库及 3 周历史训练记录；将当前训练会话、自定义组数、PR 纪录与已完成训练持久化至 `localStorage`。
  - 当悬浮组间休息计时器归零（`00:00`）时，通过 Web Audio API 合成可选提示音（零外部音频文件）。
  - 严禁绘制虚假手机边框；实现真正的三断点响应式布局（`<768px` 移动端底部标签栏，`>=768px` 桌面端左侧边栏 + 分屏面板）。

## 变量
- [BRAND] — 训练记录应用名称（默认：「电擎举铁」）。虚构的力量训练记录 PWA 名称
- [ATHLETE_NAME] — 训练者档案姓名（默认：「陈砺锋」）。虚构的健身训练者姓名
- [PROGRAM_NAME] — 当前执行分化计划（默认：「4 天推 / 拉 / 腿分化」）。预置训练计划名称
- [UNIT_LABEL] — 负重单位（默认：「kg」）。默认重量单位（lbs 或 kg）
- [WEEKLY_GOAL] — 每周打卡目标（默认：「每周 4 练」）。展示于进度与今日训练视图
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/workout-gym-logger-app（默认：是；删除此行即可移除）

「页面与区块」中的文案均针对默认值编写。如果你替换了变量值，请同步重写所有标题、段落、标签与配图，保持相同的篇幅、语气与结构。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中存放在单个内容文件中（例如 `src/content.ts`），按区块键名索引，方便日后直接替换内容而无需改动组件代码。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/workout-gym-logger-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
