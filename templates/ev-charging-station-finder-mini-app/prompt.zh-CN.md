> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文项目。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 新能源超充站查找小程序

严格按照以下规范构建此网站。将文中的 [VARIABLES] 替换为你的实际内容，其余布局、配色、字体、动效与交互结构保持不变。

## 简介
为位于 [CITY] 的新能源超充网络 [BRAND] 构建一款可直接投入生产的深色未来感充电站查找、车位预约与实时充电遥测小程序应用。整个浏览器视口本身就是跨全断点的响应式座舱应用（移动端底部标签栏、平板与桌面端自适应左侧导航栏加全高分屏地图与遥测面板——严禁绘制假手机边框）。全站采用 100% 程序化绘制的 SVG/Canvas 矢量地图与仪表图形（零外部图片与地图瓦片）：包含带实时 350kW/150kW 空闲桩位标点的交互式城市矢量充电地图、逐枪车位矩阵与锁位预约、24 小时峰谷平电价费用估算器、模拟扫码即充实时座舱（含动态径向 SVG SOC 电量弧形仪表与实时 kW 充电功率曲线）、结合车辆电池物理模型的城际走廊续航防焦虑补能规划器、持久化充电账单历史、带显眼静音开关的可选 Web Audio 仪表提示音，以及全部集中在单文件 `src/content.ts` 并支持完整 `localStorage` 本地持久化的架构。

- 目标受众：日常新能源车主、关注城际长途续航余量的出行用户，以及需要轻量级移动优先车主端 Web App 的超充运营商与出行初创团队。
- 核心目标：让车主在矢量城市地图上瞬间锁定高功率空闲快充枪、插枪前直观对比谷电节省金额、一键锁位保留车位、在模拟充电过程中实时监控 SOC 与 kW 功率衰减曲线、规划零焦虑高速补能站点，并随时查看和导出分项充电账单。
- 视觉与文案气质：沉稳、超高可读性、精密车规级仪表美学——克制的曜石深空玻璃表面叠加冷冽电光青与动能青柠遥测数据。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建命令：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 初始化配置：
  - 在 `vite.config.ts` 中配置 `base: './'` 与 `build: { sourcemap: false }`，确保静态包可在任意子路径独立运行且绝不输出 sourcemap。
  - 在 `src/main.tsx` 中引入自托管字重的 `@fontsource/space-grotesk`、`@fontsource/inter` 与 `@fontsource/jetbrains-mono`，并在 `tailwind.config.js` 中映射 `font-display`、`font-sans` 与 `font-mono`。
  - 将全部虚构网络品牌文案、[CITY] 站点列表、矢量地图坐标、各枪位状态、24 小时峰谷电价表、虚构纯电车型电池功率曲线、高速走廊线路与预置历史账单集中定义在单一强类型 `src/content.ts` 文件中。
  - 实现与 `window.location.hash` 同步的 Hash 路由（`#/`、`#/charge`、`#/route`、`#/history`），确保无服务端环境下深链访问与浏览器历史回退均可靠生效。
  - 在基于 `[BRAND]` 派生的版本化 `localStorage` 键下持久化当前锁位预约、进行中/暂停充电会话、目标充电上限 SOC、当前选中车型、收藏站点、已完成充电账单及音效静音偏好，首次加载始终预填充真实生动的默认数据。
  - 编写确定性物理计算模块（`src/lib/chargingModel.ts`），模拟真实的 800V/400V 直流快充 kW 功率随 SOC 变化曲线（快速爬坡、峰值平台、65% SOC 后平滑衰减）、峰/平/谷电价分时费用估算以及高速走廊补能站点与续航余量计算。
  - 编写轻量级 Web Audio API 合成器（`src/lib/sound.ts`），合成清脆克制的座舱轻击声、锁位确认提示音及充电完成和弦；仅在首次用户交互后启动，在顶栏/左侧导航提供常驻显眼的静音/开启开关，并严格遵守 `prefers-reduced-motion`。

## 变量
- [BRAND] — 超充网络品牌名（默认：「伏脉能源」）。展示于字标、站点卡片与账单中的虚构新能源超充网络品牌名
- [CITY] — 所在都市圈名（默认：「海湾新城」）。用于矢量城市充电地图与城际走廊规划器的虚构都市区名称
- [VEHICLE_NAME] — 默认纯电车型名（默认：「凌风 E-GT 800V」）。展示于座舱顶栏与路线规划器中的虚构默认纯电车型名称
- [FLAGSHIP_HUB] — 旗舰 350kW 超充站名（默认：「海湾港超充枢纽」）。地图默认选中与实时充电会话关联的旗舰 350kW 充电枢纽名称
- [CURRENCY] — 货币符号（默认：「¥」）。渲染在度电单价、预计充电费用与历史账单金额前的货币前缀
- [CREDIT] — 在页脚/侧栏底部保留小号「Template by VibeFather」署名链接指向 https://vibefather.ai/t/ev-charging-station-finder-mini-app（默认保留；删除本行即可移除）

以下「页面与区块」中的示例文案按默认变量编写。当你替换变量值时，请同步改写每一处标题、段落、标签与图示说明，保持相同的篇幅、气质与结构；布局、配色、字体与动效严格按规范执行。
请将全部文案、坐标配置与链接集中保存在单一内容文件（例如 `src/content.ts`）中并按区块键值组织，方便后续无需改动组件代码即可一键换皮。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/ev-charging-station-finder-mini-app?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
