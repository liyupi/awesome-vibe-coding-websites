> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 网约车与顺风拼车移动应用

请严格按照以下规范构建该网站。将所有 [VARIABLES] 替换为你自己的业务数值，其余设计与架构细节保持不变。

## 简介
面向 [BRAND] 在 [CITY_ZONE] 运营的城市网约车与共享拼车移动优先应用。在移动端（<=640px）下 100% 贴边全屏运行且零横向溢出，在桌面端（1440x900）下则呈现于带有实时场景调度控制台的现代建筑感移动视口展台之中。核心内置 100% 纯代码绘制的交互式 SVG 城市街道地图（带动态巡游周边车辆与荧光祖母绿路线折线）、起终点快捷预设、可展开的纯电经济 / 舒适专车 / 共享拼车价格与到达时间对比底部抽屉、带动态驶近车辆的实时接驾追踪视图，以及交互式行程安全共享开关。

- 目标受众：习惯在手机端快速对比实时纯电专车与同城顺风拼车的日常通勤族、轨道接驳乘客与低碳出行用户。
- 核心目标：让乘客两步选定起终点、清晰透明地对比纯电经济、舒适与拼车价目及 ETA、在利落矢量地图上追踪驶近司机，并通过 localStorage 持久化开启实时行程安全共享。
- 风格基调：极致清晰、沉静克制的黑白曜石实用主义，配以凌厉精准的排版、顺滑物理反馈与令人信赖的安全交互工学。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出纯静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 环境配置：
  - 在 vite.config.ts 中设置 base: './' 与 build.sourcemap: false，确保静态 CDN 子路径部署时所有资源均按相对路径解析且不输出 source map。
  - 在 src/main.tsx 中本地引入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600、700）与 @fontsource/jetbrains-mono（500、600），禁止使用任何外部字体链接。
  - 将全部品牌变量、矢量地图路网几何、片区地标、路线预设折线、车型计费规则、虚构司机与纯电车队资料、通勤拼车走廊及历史相对行程回执集中存放在 src/content.ts 中。
  - 使用基于品牌 slug 命名的 localStorage 键持久化当前行程状态、所选预设路线、行程安全共享开关、快捷消息记录、常用地点与已完成行程回执，并在桌面展台控制栏提供「重置演示状态」按钮。
  - 采用与移动端底部 4 栏导航同步的 Hash 客户端路由（#/、#/trip、#/carpool、#/activity），确保所有标签页无需服务端路由即可离线流畅切换。

## 变量
- [BRAND] — 城市出行应用品牌名（默认值：「轻轨智行」）。虚构的城市网约车与纯电拼车品牌名称。
- [CITY_ZONE] — 运营城市片区（默认值：「海湾核心都会区」）。显示在地图顶栏与拼车走廊卡片上的虚构运营片区。
- [PRIMARY_CTA] — 确认叫车按钮文案（默认值：「确认呼叫车辆」）。位于车型比价底部抽屉中的曜石黑主行动按钮。
- [DEFAULT_PICKUP] — 默认上车地标（默认值：「雪松寓所 · 松林大道 412 号」）。显示在顶部上车点胶囊中的虚构默认出发地。
- [SAFETY_CONTACT] — 默认紧急安全联系人（默认值：「林清岚」）。开启行程安全共享后展示的虚构可信联系人姓名。
- [CREDIT] — 在页脚保留一行小号 "Template by VibeFather" 链接指向 https://vibefather.ai/t/ride-hailing-carpool-mobile-app（默认保留；删除本行即可移除）

下方「页面与区块」中的示例文案均基于默认值编写。当你替换变量值时，请按相同长度、语气与结构重写全部标题、正文、标签与地图地标语境；布局、配色、字体与动效规范保持不变。
请将全部文案、图片路径与链接按区块键名集中存放在单个内容文件（如 `src/content.ts`）中，方便后续无需改动组件即可快速替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ride-hailing-carpool-mobile-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
