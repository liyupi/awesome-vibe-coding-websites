> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 杠铃力量超负荷举重追踪器

严格按照以下说明构建此网站。将 [VARIABLES] 替换为你自己的值；其余部分保持不变。

## 简介
一款为 [BRAND] 打造的零边框离线优先力量训练与杠铃配重 PWA（“[SESSION_TAG]”，默认单位“[UNIT_DEFAULT]”，当前训练分化“[ATHLETE_SPLIT]”）。提供全屏贴边移动端人体工学体验（无虚假手机边框）、实时可视化杠铃配重加载、Web Audio 组间休息计时器，以及基于 localStorage 持久化的个人纪录（PR）追踪。

- 目标受众：力量举选手、杠铃力量训练者、增肌训练者以及希望拥有纯净、无广告、即开即用的离线训练记录与配重计算器的健身人群。
- 目标：消除健身房现场的操作摩擦——一眼查看上次训练的精确重量与次数，1 秒确认杠铃杆两侧应装哪些标准赛级杠铃片，单手大拇指一键勾选完成组，无需切出应用即可听到清脆的组间休息提示音。
- 语气与调性：精密校准的运动器械质感——利落的滚花深碳黑表面、高对比度清晰等宽数字、荧光青柠色完成反馈，彻底摒弃臃肿的社交噪音。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 始终在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，使 dist/index.html 加载相对路径的 ./assets/... 脚本与样式表（绝不使用绝对路径 /assets/...）。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600, 700) 和 @fontsource/jetbrains-mono (400, 500, 600)。
  - 渲染真正的零边框贴边响应式 PWA 应用外壳（移动端居中 max-w-md 单栏或平板/桌面端清爽双栏视图，绝不套用虚假的 iPhone 刘海、听筒开槽或手机硬件样机外框）。
  - 将所有训练组数据、自定义动作、单位偏好（kg/lb）及个人纪录持久化保存至 localStorage，支持一键 JSON 导出/重置，并使用 Web Audio API 原生合成组间休息倒计时结束提示音。

## 变量
- [BRAND] — 力量追踪 PWA 名称（默认：“铁架力量”）。虚构的杠铃力量训练应用名
- [UNIT_DEFAULT] — 默认重量单位（kg 或 lb）（默认：“kg”）。可在应用内自由切换 kg 与 lb
- [SESSION_TAG] — 当前中周期训练阶段徽章（默认：“中周期 02 · 第 6 周”）。不含具体公历年份的阶段/周数徽章
- [ATHLETE_SPLIT] — 默认激活的训练分化方案（默认：“下肢力量 — 深蹲与罗马尼亚硬拉”）。预加载的初始训练模板
- [CREDIT] — 在页脚保留一个精巧的“Template by VibeFather”链接指向 https://vibefather.ai/t/barbell-strength-overload-lift-tracker（默认：yes；删除此行即可移除）

以下「页面与区块」中的文案均针对默认值编写。如果你的变量值不同，请按相同的长度、调性与结构改写每一处标题、段落、标签与配图。布局、色彩、字体与动效保持原样。
将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），按区块键值索引，以便后续替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/barbell-strength-overload-lift-tracker?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
