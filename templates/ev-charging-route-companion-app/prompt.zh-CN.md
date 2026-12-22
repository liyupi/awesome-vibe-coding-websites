> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 电动汽车充电路线伴侣 App

严格按照以下说明构建该网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 搭配 [VEHICLE_MODEL] 打造一款利落响应的移动优先电动汽车充电站搜索与长途续航规划 PWA。关键要求：严禁在应用外围绘制任何假手机边框或设备样机——浏览器视口本身就是应用（<768px 移动端采用固定 4 标签底部栏，触控热区 >=44px：「地图」「充电」「行程」「车辆」；>=768px 桌面端采用 236px 左侧栏 + 地图与详情分栏工作区）。采用纯粹北欧座舱配色：石板沥青黑（#0C1116）、座舱仪表灰（#141B23）、充能脉冲翡翠绿（#10B981）、超充极速青（#38BDF8）、低电量琥珀橙（#F59E0B）与锐利纯白文字（#F8FAFC）。加载时即预置丰富的充电网络数据（绝不为空白状态）：（1）「地图」标签页：风格化交互式 SVG 高速走廊与快充地图，标注 8 座虚构充电枢纽（如「海湾超充枢纽 350kW」「山脊广场 250kW」「松峰服务区 150kW」），支持按最低功率（全部 / 150kW+ / 350kW 超充）与接口类型（NACS / CCS / Type 2）筛选——点击任意站点标点滑出实时站点详情抽屉，显示空闲车位（`6 / 8 空闲`）、电价（`¥1.45/kWh`）、配套设施（咖啡、洗手间、遮雨棚）及「在此开始充电」快捷入口；（2）「充电」标签页（真实可交互）：实时模拟快充控制台，配备动态环形 SoC 电量仪表、实时 kW 功率衰减 SVG 曲线（峰值 240kW → 过 80% 后平稳回落）、已充入电量 kWh、已充时长（分钟）、实时预估费用、「开始/停止充电」按钮，以及可调节的充电上限滑块（70%-100%）；（3）「行程」标签页：交互式长途续航与补能停靠规划器，调节出发电量 SoC %、环境温度（-5°C 至 30°C 低温续航衰减系数）与高速走廊路线即可实时重算抵达剩余电量 % 及最优快充停靠时长；（4）「车辆」标签页：电池容量（78 kWh）、能耗效率（Wh/km）、首选充电接口与家用谷电电价设置，可靠持久化至 localStorage。

- 目标受众：纯电车主、电动出行创业公司、充电网络运营商以及汽车座舱 HMI 设计师。
- 核心目标：交付一款沉稳、车规级、无假边框的电动车伴侣 PWA，将交互式 SVG 快充地图、实时充电曲线仪表与低温路线规划融为一体。
- 语气风格：车规级利落、静谧、可靠、高信息清晰度——现代纯电数字仪表盘般的从容质感。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 生成静态文件。无后端、无服务端代码、无外部 API。
- 配置要求：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）与 @fontsource/jetbrains-mono（500、600、700）。
  - 在 src/content.ts 中集中存放 8 座高速走廊快充枢纽、3 条多停靠点高速路线、kW 功率衰减曲线点位及车辆预设；将充电上限、车辆电池档案与收藏站点可靠持久化至 localStorage。

## 变量
- [BRAND] — 电动车伴侣应用名称（默认：「电途 VoltRoute」）。虚构的电动车充电与路线伴侣应用名称
- [VEHICLE_MODEL] — 默认车型档案名称（默认：「北境 E-400 长续航版」）。虚构的纯电动车型名称
- [CORRIDOR_REGION] — 默认高速网络走廊名称（默认：「海滨高速超充走廊」）。虚构的高速充电走廊名称
- [BATTERY_KWH] — 可用电池包容量（默认：「82 kWh」）。默认可用电池容量
- [CREDIT] — 在页脚保留一个低调的「Template by VibeFather」链接，指向 https://vibefather.ai/t/ev-charging-route-companion-app（默认：开启；删除本行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一处标题、段落、标签与视觉内容。布局、配色、字体与动效保持不变。
将所有文案、图片路径与链接集中存放在单个内容文件（例如 `src/content.ts`）中并按区块索引，便于后续无需修改组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ev-charging-route-companion-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
