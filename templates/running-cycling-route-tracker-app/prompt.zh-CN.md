> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 跑步骑行路线追踪应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款充满动感、响应式、移动优先的户外跑步与骑行活动追踪 PWA，面向 [BRAND]（[ATHLETE_NAME]）。关键要求：绝不要在应用周围绘制虚假的手机外框或边框——视口本身就是实时应用（<768px 移动端使用固定的 4 标签底部栏，触控目标 >=44px：Feed、Record、Routes、Stats；>=768px 桌面端使用 236px 左侧栏 + 分屏地图/遥测工作区）。高能量运动遥测配色：越野黑曜石（trail obsidian， #0D1117）、地形炭灰（topo charcoal， #151B23）、动感越野橙（kinetic trail orange， #FF5A1F）、心肺霓虹青柠（cardio neon lime， #A3E635）、海拔冰青（altitude ice cyan， #38BDF8）以及清晰白色墨（crisp white ink， #F8FAFC）。加载时预填充真实感的虚构训练记录（绝不为空）：(1) Feed 标签页：5 条真实感的已记录跑步与骑行（例如 'Marin Ridge Tempo 10K'、'Harbor Loop Recovery Ride'、'Pine Crest Hill Repeats'——不含日历年，使用 'This Morning'、'Yesterday'、'3d ago'），每条显示迷你 SVG 路线轨迹、距离 km、配速 min/km、爬升 m，并可点击查看 Split & Elevation Drawer；(2) Record 标签页（真正可交互）：实时模拟 GPS 活动记录器，带 Run / Ride 运动切换器、可选路线课程、Start / Pause / Finish & Save 控件，驱动真实跳动的时长、模拟实时距离 km、当前配速、步频 spm，以及一个沿详细多等高线 SVG 地形轨迹地图前进的动画发光信标——点击 'Finish & Save' 会将新训练直接前插到 Feed 并更新 localStorage 中的 Stats；(3) Routes 标签页：5 条精选本地跑步与骑行路线，可按 Road / Trail / Gravel 筛选，带风格化 SVG 地图 + 交互式 Elevation Profile Chart 显示爬坡坡度 %；(4) Stats 标签页：每周训练负荷 SVG 柱状图（Mon-Sun km）、个人纪录奖牌（5K、10K、Half、Longest Ride），以及鞋/自行车装备里程追踪器，带可视化磨损条（例如 'CloudTrail 2 · 418 / 600 km'）外加持久化在 localStorage 中的 '+ Add Gear' 模态框。

- 受众：跑步者、骑行者、耐力教练，以及寻求充满活力、响应式、零边框户外遥测 PWA 的健身应用制作者。
- 目标：交付一款触感真实、可实时记录的跑步与骑行追踪 PWA，具备风格化地形 SVG 路线地图、海拔图表，以及跨桌面端和移动端的干净 localStorage 持久化。
- 语气：充满活力、清晰、运动感、数据清晰——在 Web 上呈现精准 GPS 运动手表的清晰度。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → 静态文件输出到 `dist/`。无后端、无服务端代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（500、600、700）。
  - 将初始训练、5 条风格化 SVG 地形路线路径 + 海拔数组、PR 徽章和鞋/自行车装备记录集中到 src/content.ts 中；将记录的训练和装备里程持久化到 localStorage。

## 变量
- [BRAND] — 活动追踪应用名称（默认：“Strideline”）。虚构的户外跑步与骑行应用名称
- [ATHLETE_NAME] — 默认运动员资料名称（默认：“Sora Lind”）。虚构的运动员姓名
- [HOME_TRAILS] — 默认步道区域标签（默认：“Pacific Headlands · Coastal Loops”）。虚构的本地跑步/骑行区域
- [WEEKLY_GOAL_KM] — 每周距离目标（默认：“55 km”）。在 Stats 中显示的每周里程目标
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/running-cycling-route-tracker-app（默认：是；删除此行即可移除）

Pages & Sections 下的文案是按默认值编写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/running-cycling-route-tracker-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
