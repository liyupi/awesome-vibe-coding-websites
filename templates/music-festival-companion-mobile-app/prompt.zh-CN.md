> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 音乐节伴侣移动应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一个响应式、零边框、移动优先的 [BRAND] 配套 Web 应用，地点位于 [FEST_CITY]。参与者可以浏览横跨 4 个不同舞台（由 [STAGE_PRIMARY] 和 [STAGE_SECONDARY] 领衔）的丰富 3 天日程，将艺人加星收藏到持久化的 My Lineup 时间表中，并获得实时重叠/冲突提醒，探索带有步行时间估算的交互式 SVG Festival Grounds Map，并查看实时演出更新——所有这些都通过零后端在本地持久化。

- 受众：在拥挤的多舞台场地中用手机导航的音乐节参与者（以及在桌面/平板上查看日程的规划者）。
- 目标：通过亚秒级舞台筛选、适合拇指操作的移动导航和可靠的离线优先日程状态，消除错过压轴艺人和日程冲突的问题。
- 基调：电光感、夜行性、高对比度且极其易读——专为户外单拇指使用而设计。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react (ISC)、@fontsource/syne (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build.sourcemap: false，以便 dist/index.html 始终输出相对的 ./assets/... 路径
  - 在 src/main.tsx 中导入 @fontsource/syne（600、700、800）、@fontsource/inter（400、500、600、700）和 @fontsource/jetbrains-mono（500、600）
  - 将所有虚构艺术家、3 天演出时段、4 个舞台、SVG 地图坐标、餐饮/饮水设施和实时提醒保留在 src/content.ts 中，并将 localStorage 读写辅助函数隔离在 src/storage.ts 中
  - 切勿将应用包裹在模拟手机边框或设备框架中——浏览器视口就是完整应用，覆盖 390px 移动端（底部标签栏）和 1440px 桌面端（左侧导航栏 + 宽敞的分屏工作区）

## 变量
- [BRAND] — 音乐节名称（默认："Solstice Sound"）。虚构的音乐节品牌
- [FEST_CITY] — 场地与城市标签（默认："Red Mesa Amphitheater · Santa Fe"）。应用页眉中的位置胶囊标签
- [STAGE_PRIMARY] — 主舞台名称（默认："Helios Mainstage"）。日程和地图中最大的舞台
- [STAGE_SECONDARY] — 第二电子/独立舞台（默认："Mirage Dome"）。次要舞台名称
- [PASS_TIER] — 参会者腕带徽章（默认："3-Day Weekend Pass"）。显示在腕带/通行证标签页上
- [CREDIT] — 在页脚保留一个小型 "Template by VibeFather" 链接，指向 https://vibefather.ai/t/music-festival-companion-mobile-app（默认：是；删除此行即可移除）

页面与区块下的文案是按默认值撰写的。如果你的值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便之后无需改动组件即可替换内容。

## 设计
### 颜色
- Midnight Stage `#0B091A` — 主全出血应用画布背景
- Amplifier Plum `#16132B` — 抬升的艺人卡片、日程区块和底部面板表面
- Border Violet `#2A254B` — 1px 分隔线、非活动标签和时间表网格线
- Acid Lime `#C8FF2E` — 主操作强调色、活动标签高亮、已保存的 My Lineup 爱心和实时脉冲
- Hot Coral `#FF4D6D` — 次要音乐节强调色、冲突警告徽章和头条艺人高亮
- Stage Cyan `#38BDF8` — 补水站、次要舞台标签颜色和地图步行路径
- Pure Chalk `#F8FAFC` — 高对比度主艺人标题和演出时间
- Lavender Fog `#A5A3C2` — 流派子标签、时长和次要元数据

### 字体排印
- 音乐节字标、舞台标题和头条艺人名称：Syne (OFL)，字重 600/700/800
- 正文 UI、艺人简介和筛选器：Inter (OFL)，字重 400/500/600/700
- 演出时间戳、步行 ETA 和实时倒计时：JetBrains Mono (OFL)，字重 500/600

### 布局与动效
- 间距：真正的 3 断点响应式布局：<768px 全视口移动外壳，带粘性顶部日期/舞台条和 64px 固定底部标签栏（>=44px 点击目标）；>=768px 持久 240px 左侧导航栏 + 宽敞的双列日程与检查器桌面工作区。
- 圆角：12px 触感艺人卡片、16px 底部面板/抽屉和 999px 筛选胶囊。
- 动效：Heart / Add-to-Lineup 按钮和活动标签切换上清脆的 180ms 弹簧式按压反馈
- 动效：'Playing Now' 演出集上微妙的脉动 Acid Lime 实时圆点（在 prefers-reduced-motion 下为静态圆点）
- 动效：点击任意艺人卡片时，移动端平滑底部面板上滑（桌面端右侧面板详情显现）
- 图像：每位艺人定制的几何 SVG 生成式舞台海报艺术徽章（独特的颜色编码黑胶/波形徽章）加上交互式多层 SVG Festival Grounds Map — 零外部图库 URL。

## 页面与区块
### [BRAND] — 音乐节伴侣（`index.html`）
1. **自适应应用导航（移动端底部标签栏 / 桌面端左侧导航栏）** — 4 个主要目的地：1) 日程（完整多舞台阵容），2) 我的阵容（个性化保存的日程，带徽章计数 + 冲突检测横幅），3) 地图（交互式 SVG 音乐节场地地图），4) 信息与通行证（实时提醒、离线状态切换，以及显示 [PASS_TIER] 的数字腕带二维码模拟）。页头显示 [BRAND] 声波徽标、[FEST_CITY]，以及实时“离线缓存就绪”绿色指示器。
   布局：在 <768px 移动端为固定 4 标签底部导航栏；在 >=768px 平板/桌面端为简洁的 240px 垂直左侧导航栏，无任何虚假设备边框。
2. **视图 1 — 多舞台时间表与艺人详情检查器** — 预置 24 组原创虚构的独立、合成器浪潮、爵士融合和电子艺人，分布于第 1 天（周五）、第 2 天（周六）和第 3 天（周日）的 4 个颜色编码舞台（[STAGE_PRIMARY]、[STAGE_SECONDARY]、Canyon Acoustic Grove、Afterhours Warehouse）。包含日期选择胶囊按钮、舞台筛选标签、搜索输入框、顶部“正在演出”精选直播横幅，以及可即时将艺人切换至“我的阵容”的心形按钮。点击艺人会打开丰富的详情抽屉（移动端为底部面板 / 桌面端为侧边面板），显示演出时间、舞台步行预计到达时间、流派标签、简介、相似艺人，以及持久化在 localStorage 中的“提前 15 分钟提醒”开关。
   布局：在丰富的直播卡片列表（移动端）上方为水平可滚动的舞台/日期筛选条，或在桌面端为 7/5 日程加直播检查器分栏。
3. **视图 2 — 我的阵容与自动演出冲突检测器** — 首次加载时预置 6 个已保存演出（包括 1 对故意重叠的冲突，以便访客立即看到功能效果！）。显示醒目的 Hot Coral（热珊瑚色）“检测到 1 个日程冲突”提醒横幅，突出显示重叠时间，并提供一键“保留演出 A” / “保留演出 B” / “拆分半场演出”解决操作，另附按时间顺序排列的个人行程，显示连续舞台之间的步行时间，以及“重置演示阵容”按钮。
   布局：按时间顺序排列的垂直行程时间线，带颜色编码舞台轨道、步行连接胶囊按钮和冲突解决卡片。
4. **视图 3 — 交互式 SVG 音乐节场地地图** — [BRAND] 场地的详细矢量地图，显示全部 4 个颜色编码舞台、免费补水站、美食广场、医疗帐篷、周边商品馆、储物柜和主入口，由虚线步行路径连接。包含类别筛选标签（“全部”、“舞台”、“饮水”、“美食”、“安全”）、缩放控制（1x / 1.4x），以及可点击的地图图钉，点击后打开紧凑信息卡，显示当前演出艺人、人群密度条和从主入口步行分钟数。
   布局：全出血交互式地图视口，带浮动筛选标签、缩放控制和选中图钉底部详情卡。
5. **视图 4 — 实时提醒、腕带通行证与音乐节实用工具** — 显示 4 条真实感带时间戳的音乐节提醒（舞台天气更新、[STAGE_SECONDARY] 的惊喜嘉宾演出、接驳车循环频率、补水提醒），一张交互式数字腕带通行证卡，显示 [BRAND]、[PASS_TIER] 和清晰的程序化 SVG 二维码（带“点击增亮”屏幕增强开关），以及一条保存到 localStorage 的交互式紧急 / 集合点图钉备注。
   布局：桌面端 2 列 / 移动端单列实用工具网格，带高对比度通行证卡和提醒信息流。

## 资产
- 字体：通过 @fontsource/syne、@fontsource/inter 和 @fontsource/jetbrains-mono 自托管
- 图标：lucide-react（ISC 许可证），用于底部标签、心形/冲突图标、地图图钉、音频指示器和腕带控件
- 图像：定制的内联 SVG 交互式音乐节场地地图、程序化生成的二维码腕带图形，以及几何风格的艺术家波形徽标

## 不要做
- 始终在 vite.config.ts 中设置 base: './'，以便 dist/index.html 加载相对的 ./assets/... 脚本和样式表（绝不要使用绝对的 /assets/...）。
- 绝不要在应用周围绘制假的手机边框、iPhone 刘海或设备样机外框——视口本身就是应用。
- 不要后端、外部 API、CDN 脚本或 Google Fonts 链接——将所有阵容收藏、提醒和笔记干净地持久化到 localStorage 中。
- 生产构建中不要 source maps（build.sourcemap: false），并保持 dist/ 在 20 MB 以下。
- 绝不要使用真实节日或真实音乐人（不要 Coachella、Glastonbury、Tomorrowland、Lollapalooza、Bonnaroo、Burning Man、真实乐队名）。
- 绝不要在任何日期、通行证或页脚中显示具体日历年（使用 'Day 1 · Fri'、'Day 2 · Sat'、'Day 3 · Sun'）。
- 绝不要在首次访问时渲染空的 My Lineup；预先填充逼真的已保存集合，包括一个可解决的冲突，在 390x844 移动端上零水平溢出且零控制台错误。

---
— Prompt by VibeFather · https://vibefather.ai/t/music-festival-companion-mobile-app · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
