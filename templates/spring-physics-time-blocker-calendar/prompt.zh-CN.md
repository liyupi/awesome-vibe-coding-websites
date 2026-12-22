> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 弹簧物理时间块日历

请严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND]（[WORKSPACE_NAME]）打造的触感精密仪器级时间块日历应用。在 1440x900 视口首屏即刻进入一个已预填真实示例数据的鲜活工作区（绝不空白加载）：(1) 精密 56px 顶部仪器栏：配备几何网格徽标 + [BRAND]、日视图 / 5 日周视图分段切换、精力模式筛选胶囊（全部 / 深度工作 / 协同沟通 / 事务运维 / 休整恢复）、实时“每日专注仪”胶囊（如 `4.5h / 6h 深度工作 · 75%`，配动态进度条）、Web Audio 棘轮刻度音效开关（在首次用户手势后，通过原生 Web Audio API 合成细腻的 15 分钟吸附机械咔哒声与任务完成柔和提示音，零外部音频文件），以及“+ 快速建块”与“重置演示”按钮；(2) 左侧任务收件箱与精力平衡侧栏（桌面端 310px，390px 移动端切换为抽屉/标签页）：内置快速添加输入框与 7 项贴近现实的虚构待排程任务，标明预估耗时（30m-90m）与精力标签——每一项均可直接拖拽放入任意时间格，或一键快捷排程；底部附紧凑的精力分配 SVG 环形图；(3) 主交互式弹簧时间块网格（07:00-20:00，按 15 分钟刻度利落吸附）：预置贴近日常的虚构单日/整周时间块（绝不出现真实公历年份——采用简洁的周一至周五标签与“今日”等相对标识），支持在空白时段按住拖拽新建、拖拽移动时间块、拖拽底部边缘调整时长并实时浮现吸附时间徽章、点击弹出内联检视/编辑浮层（修改标题、精力色标、勾选完成、删除或退回收件箱），以及当时间块重叠时顺滑的弹簧重排过渡；(4) 所有时间块、收件箱任务、视图偏好与音效开关均干净地持久化至 `localStorage`。

- 受众：知识工作者、独立创始人、设计师、工程师，以及追求愉悦触感体验的深度工作实践者。
- 目标：交付一款真正顺手、触感解压的时间块日历应用，让每一次拖拽、15 分钟刻度吸附、拉长缩放与任务落位都清脆跟手且即时保存。
- 调性：富有触感、沉静克制、精密打磨——宛如瑞士制表棘轮刻度与深度专注心流的优雅融合。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/instrument-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 `vite.config.ts` 中设置 `base: './'` 与 `build: { sourcemap: false }`。
  - 在 `src/main.tsx` 中引入 @fontsource/instrument-sans (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 在 `src/lib/detentAudio.ts` 中使用原生 Web Audio API 合成清脆的 15 分钟吸附刻度声、落位沉稳闷响与完成勾选铃音——零外部音频文件，仅在用户首次手势后激活，并在顶栏提供清晰的静音开关。
  - 将预置工作日日程块、收件箱任务与 4 类色标精力模式集中维护在 `src/content.ts` 中，并将所有变更干净地持久化到 `localStorage`。

## 变量
- [BRAND] — 时间块日历应用名（默认：“节律刻”）。虚构的触感日历品牌名称
- [WORKSPACE_NAME] — 默认用户工作区标签（默认：“产品设计冲刺”）。简短的工作区语境标签
- [USER_NAME] — 默认个人资料姓名（默认：“林含光”）。虚构的创作者姓名
- [FOCUS_TARGET_HOURS] — 每日深度工作目标时长（默认：“6.0”）。专注仪对应的目标小时数值
- [CREDIT] — 在页脚保留一个低调的“Template by VibeFather”链接指向 https://vibefather.ai/t/spring-physics-time-blocker-calendar（默认：保留；删除本行即可移除）

“页面与区块”下的文案均按默认值编写。如果你的变量值不同，请围绕你的设定重写每一处标题、段落、标签与配图——保持相近篇幅、语气与结构。布局、配色、字体与动效保持如下规范。
请将所有文案、图片路径与链接集中存放在同一个内容文件中（例如 `src/content.ts`），按区块键名索引，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/spring-physics-time-blocker-calendar?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
