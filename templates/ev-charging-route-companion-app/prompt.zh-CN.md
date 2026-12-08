> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 电动汽车充电路线伴侣应用

完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
一款为 [BRAND] 搭配 [VEHICLE_MODEL] 打造的清爽、响应式、移动优先的电动汽车充电站查找与公路旅行续航规划 PWA。关键要求：绝不要在应用周围绘制虚假的手机边框或设备样机——浏览器视口本身就是应用（<768px 移动端使用固定的 4 标签底部栏，触控目标 >=44px：地图（Map）、充电（Charge）、行程（Trips）、车辆（Vehicle）；>=768px 桌面端使用 236px 左侧栏 + 分屏地图/检查器工作区）。干净的斯堪的纳维亚座舱配色：石板沥青（slate asphalt，`#0C1116`）、座舱面板（cockpit panel，`#141B23`）、电力翠绿（electric charge emerald，`#10B981`）、超快青蓝（ultra-fast cyan，`#38BDF8`）、低电量琥珀（low-battery amber，`#F59E0B`）和清爽白墨（crisp white ink，`#F8FAFC`）。加载时预填充丰富的电动汽车网络数据（绝不为空）：(1) 地图标签页（Map Tab）：风格化的交互式 SVG 高速公路走廊与快充地图，展示 8 个虚构充电枢纽（例如 Coastal Hub 350kW、Ridge Plaza 250kW、Pinecrest Rest 150kW），可按最低 kW（全部 / 150kW+ / 350kW Ultra）和连接器（NACS / CCS / Type 2）筛选——点击任意图钉会打开实时站点详情抽屉（Station Detail Drawer），显示空闲车位（`6 / 8 Free`）、kWh 费率（`$0.41/kWh`）、设施（Coffee、Restroom、Canopy）以及 'Start Charge Here' 快捷入口；(2) 充电标签页（Charge Tab）（真正可交互）：实时模拟快充会话控制台，包含动画圆形 SoC % 仪表、实时 kW 功率衰减 SVG 曲线（峰值 240kW -> 在 80% 之后干净地衰减）、已添加 kWh、已用分钟数、实时预估费用 $、开始/停止充电按钮，以及可调节的充电上限滑块（70%-100%）；(3) 行程标签页（Trips Tab）：交互式公路旅行续航与停靠规划器，调整起始 SoC %、外部温度（-5°C 至 30°C 寒冷天气续航系数）和路线走廊后，会干净地重新计算到达电量 % 和最优快充停靠时长；(4) 车辆标签页（Vehicle Tab）：电池容量（78 kWh）、效率（Wh/km）、首选连接器和家庭谷时电价设置，干净地持久化在 localStorage 中。

- 受众：电动汽车驾驶者、电动出行初创公司、充电网络运营商和汽车 HMI 设计师。
- 目标：交付一款平静、汽车级、零边框的电动汽车伴侣 PWA，集成交互式 SVG 快充地图、实时充电曲线仪表和寒冷天气路线规划器。
- 语气：汽车级利落、宁静、可信、高清晰度——现代电动汽车仪表盘的沉稳气质。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 在 vite.config.ts 中设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中导入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（500、600、700）。
  - 将 8 个走廊快速充电枢纽、3 条多站点高速公路路线、kW 衰减曲线点和车辆预设集中到 src/content.ts 中；将充电限制、车辆电池配置文件和收藏站点持久化到 localStorage 中。

## 变量
- [BRAND] — 电动汽车伴侣应用名称（默认：“VoltRoute”）。虚构的电动汽车充电与路线伴侣应用名称
- [VEHICLE_MODEL] — 默认电动汽车配置名称（默认：“Nordic E-400 Long Range”）。虚构的电动汽车车型名称
- [CORRIDOR_REGION] — 默认高速公路网络标签（默认：“Pacific Coast Corridor”）。虚构的高速公路充电走廊
- [BATTERY_KWH] — 可用电池组容量（默认：“82 kWh”）。默认可用电池容量
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/ev-charging-route-companion-app（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/ev-charging-route-companion-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
