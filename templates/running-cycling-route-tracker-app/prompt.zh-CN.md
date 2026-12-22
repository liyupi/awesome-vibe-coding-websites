> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 跑步骑行路线追踪 App

请严格按照以下说明构建此网站。用你的内容替换 [VARIABLES]，其余部分保持不变。

## 简介
面向 [BRAND]（[ATHLETE_NAME]）打造的高动能、响应式移动优先户外跑步与骑行运动追踪 PWA 应用。关键要求：绝不在应用外围绘制任何虚假手机边框或外壳——浏览器视口本身就是实时运行的应用界面（`<768px` 移动端采用固定底部 4 标签栏，触控热区 `>=44px`：动态、记录、路线、统计；`>=768px` 桌面端采用 236px 左侧导航栏 + 分屏地图/遥测工作区）。采用高能运动遥测配色体系：山径曜石黑（#0D1117）、等高线炭灰（#151B23）、动能越野橙（#FF5A1F）、心肺霓虹青柠（#A3E635）、海拔冰青蓝（#38BDF8）与纯净亮白墨色（#F8FAFC）。加载时即预填充写实虚构运动记录（绝不留空）：（1）动态页：5 条真实感跑步与骑行记录（如「海岸岭 10K 节奏跑」、「港湾环线恢复骑行」、「松峰坡道间歇训练」——零日历年份，使用「今晨」、「昨天」、「3 天前」），每条均展示迷你 SVG 轨迹缩略图、距离 km、配速 min/km、累计爬升 m，并支持点击展开分段配速与海拔详情抽屉；（2）记录页（真正可交互）：实时模拟 GPS 运动记录仪，支持跑步 / 骑行项目切换、路线选择、开始 / 暂停 / 结束并保存控制，驱动真实跳动的计时器、实时模拟里程 km、当前配速、步频 spm，以及一枚沿精细多层等高线 SVG 地形路线图行进的发光定位信标——点击「结束并保存」后直接将新运动置顶写入动态页并更新 localStorage 中的统计数据；（3）路线页：5 条精选本地跑步与骑行路线，支持按公路 / 越野 / 砾石筛选，并配有风格化 SVG 地图与显示坡度百分比的交互式海拔剖面图；（4）统计页：周训练量 SVG 柱状图（周一至周日 km）、个人最佳纪录勋章（5K、10K、半马、最长骑行），以及带磨损进度条的跑鞋/单车装备里程追踪器（如「云径 2 代 · 418 / 600 km」）和持久化至 localStorage 的「+ 添加装备」弹窗。

- 受众：跑者、骑行爱好者、耐力教练以及需要一款高动能、响应式、无伪边框户外遥测 PWA 的运动应用开发者。
- 目标：交付一款手感利落、支持实时记录的跑步与骑行追踪 PWA，集成风格化等高线 SVG 路线图、海拔剖面图以及跨桌面与移动端的本地 localStorage 持久化体验。
- 调性：充满动能、利落、硬核运动风、数据清晰——将专业 GPS 运动腕表的精准可读性带到 Web 端。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）与 @fontsource/jetbrains-mono（500、600、700）。
  - 在 src/content.ts 中集中管理起始运动记录、5 条风格化 SVG 地形路线坐标与海拔数组、个人最佳勋章及跑鞋/单车装备里程数据，并将新记录的运动与装备里程持久化至 localStorage。

## 变量
- [BRAND] — 运动追踪应用名称（默认值：「步迹线」）。虚构的户外跑步与骑行应用名称
- [ATHLETE_NAME] — 默认运动者姓名（默认值：「林朔」）。虚构的运动者档案名
- [HOME_TRAILS] — 默认常驻路线区域标签（默认值：「沧海岬角 · 海岸环线」）。虚构的本地跑步/骑行片区
- [WEEKLY_GOAL_KM] — 每周里程目标（默认值：「55 km」）。在统计页显示的周训练量目标
- [CREDIT] — 在页脚保留一个轻巧的「Template by VibeFather」链接指向 https://vibefather.ai/t/running-cycling-route-tracker-app（默认值：yes；删除此行即可移除）

「页面与区块」中的文案基于默认值撰写。如果你的变量值不同，请按相同的篇幅、语气与结构重写每一条标题、段落、标签和配图说明；布局、色彩、字体和动效保持不变。
将所有文案、图片路径和链接统一存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，以便后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/running-cycling-route-tracker-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
