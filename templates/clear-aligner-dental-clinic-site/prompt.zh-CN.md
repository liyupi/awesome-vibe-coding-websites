> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 隐形矫治口腔诊所官网

请严格按照下方规范构建此网站。将 [VARIABLES] 替换为你自己的内容，其余设计、交互与工程约束均保持不变。

## 简介
这是一套面向 [CITY] 精品美学齿科与隐形矫治旗舰诊所 [BRAND] 的高转化品牌官网。整体将轻透日光磨砂质感与克制医疗奢雅融为一体，并内置高度实用的临床交互工具：基于纯代码 SVG/Canvas 绘制的第 1 周至第 24 周牙齿排齐进度模拟器、透明三档矫治套餐对比卡、0% 年化月供分期计算器、持证正畸医师团队展示、带交互式 SVG 社区交通图的门店定位器、临床常见问题手风琴，以及将数据持久化至 localStorage 的 3D 口扫面诊即时预约弹窗。全站严禁出现任何公历年份或具体日期。

- 受众：注重审美与临床可靠性的都市成年人及职场人士，希望在预约前直观预览每周矫治变化、透明算清无隐藏技工费的月供方案，并在数秒内约好免费 3D 口扫检查。
- 目标：通过透明定价、可拖拽的排齐过程可视化与顺滑的 3D 口扫预约体验，建立温和笃定的专业信任。
- 语气：宁静、具备临床权威感、令人安心且富于建筑精致感——如同一间洒满自然光的私人正畸美学诊室，把每一步原理讲清讲透，杜绝焦虑营销话术。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/cormorant-garamond (OFL-1.1)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 静态产物输出至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }，确保全部静态资源通过相对路径加载且不生成任何 source map。
  - 在 src/main.tsx 中直接引入 @fontsource/cormorant-garamond（500、600、700）、@fontsource/plus-jakarta-sans（400、500、600、700）与 @fontsource/jetbrains-mono（400、500、600）。
  - 将品牌信息、矫治病例档案、三档套餐价格、分期规则、医师简介、门店坐标、临床 FAQ 与相对预约时段集中存放在 src/content.ts 中，修改变量即可同步刷新全站。
  - 在以 [BRAND] 派生的命名空间下，将已预约的 3D 口扫凭证与分期测算参数持久化保存至 localStorage，刷新后可直接查看或改约。
  - 全部轻透磨砂表面均须满足 WCAG AA 对比度标准，统一配 1px #D7E0E6 细边框与 >=44px 触控热区，并完整支持 prefers-reduced-motion，在减弱动态效果时平滑暂停自动演进与首屏光学扫描光束。

## 变量
- [BRAND] — 诊所品牌名（默认值：「曜然齿科美学诊室」）。虚构的精品美学口腔或隐形矫治诊所名称（严禁使用真实商标）。
- [CITY] — 所在城市（默认值：「杭州」）。显示在门店定位器与首屏信任眉标中的城市名称。
- [FLAGSHIP_TIER] — 主推矫治方案（默认值：「臻选全口定制」）。价格表与分期计算器中重点推荐的全口隐形矫治套餐名。
- [MONTHLY_START] — 月供起价标识（默认值：「¥640/月起」）。首屏与价格引导语中的 0% 年化免息月供亮点。
- [SCAN_DURATION] — 免费口扫权益标签（默认值：「15 分钟 3D 光学口扫」）。描述免费到院数字化初诊评估的简短标签。
- [CREDIT] — 在页脚保留一行小巧的 "Template by VibeFather" 链接指向 https://vibefather.ai/t/clear-aligner-dental-clinic-site（默认开启；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。当你修改变量值时，请按相同字数篇幅、克制语气与信息结构同步改写全部标题、段落、标签与方案数字；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接按区块键名集中存放在单个内容文件（如 `src/content.ts`）中，便于后续无需改动组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/clear-aligner-dental-clinic-site?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
