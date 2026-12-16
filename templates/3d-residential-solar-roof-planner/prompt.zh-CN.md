> **参考译文**，帮助理解这份提示词。在线 Demo 由英文原版生成，复制到 AI 编程工具时请用 [prompt.md](prompt.md)。
> `[VARIABLES]`、代码、命令、包名、色值和字体名保留英文原文。

# 3D 住宅太阳能屋顶规划器

请完全按照以下描述构建此网站。将 [VARIABLES] 替换为你自己的值；其余内容保持不变。

## 简介
为 [BRAND] 构建一个极致打磨、高转化率的 Three.js 3D 住宅太阳能与家用电池屋顶规划器，预加载 '[SITE_LABEL]'（'[LATITUDE_ZONE]'，[CURRENCY]）。采用清爽的日照建筑雪花石膏（`#F5F6F3`）、鼠尾草石色面板（`#ECEEE9`）、深板岩墨色（`#141A21`）、太阳能收获金（`#D97706`）、清洁能源翡翠绿（`#059669`）以及公用事业账单板岩色，它将交互式 Three.js 建筑住宅与真实的太阳能几何及 25 年 ROI 物理模型融合在一起：(1) 4 种建筑住宅与屋顶拓扑（`Modern Gable Residence`、`Split-Shed Architectural Home`、`Mediterranean Hip Villa`、`Twin-Wing Courtyard House`），可编辑屋顶坡度（`15°–45°`）、建筑罗盘方位角（`0°–360°`，相对于可见的北/东/南/西罗盘环旋转房屋！）、遮挡物开关（`Chimney`、`Skylights`、`Shade Oak Tree`），以及利落的深板岩/直立锁边屋顶纹理；(2) **交互式 3D 屋顶太阳能电池板阵列** — 直接点击任意屋顶槽位即可添加/移除单块 440W 全黑单晶硅电池板（渲染有清晰的金属银色电池网格线与阳极氧化安装导轨！），点击 **`⚡ Auto-Pack Max Array`** 或 **`Optimize Unshaded Only`**，并切换 **Solar Irradiance Heatmap Overlay**，按余弦入射角 + 树木遮阴系数为屋顶平面与电池板着色！；(3) **真实 3D 天体太阳轨迹弧线与 12 个月阴影投射** — 拖动 **Solar Hour（`06:00–19:30`）** 和 **Season/Month（`Winter Solstice` / `Equinox` / `Summer Solstice` 或 `Month 1–12`）**，观看发光的 3D 太阳球体沿半透明天穹弧线运行，同时来自烟囱和遮阴树的真实方向性阴影扫过太阳能阵列！；(4) **真实的能源与 25 年房主财务引擎** — 交互式家庭月度公用事业账单（`$80–$650`）、电费费率（`$/kWh`）、公用事业通胀（`%/yr`）、家用电池组（`0 / 13.5 / 27 / 40.5 kWh`，以利落的壁挂式电池模块形式清晰渲染在外部车库墙上！），以及现金 vs 太阳能贷款切换，动态驱动 5 项高管 KPI（`System Size kW`、`Annual Generation kWh`、`Energy Offset %`、`Estimated Payback Yr`、`25-Year Net Savings $`）+ 两张清晰的交互式 SVG 图表（**Monthly Solar Yield vs Household Load** 和 **25-Year Cumulative Cashflow & Break-Even Curve**）+ 停电备用小时数读数！；以及 (5) 真正的离线导出（2x 航拍标注提案 PNG、2D 屋顶布局 `.svg`、JSON 项目保存/加载，以及 `@media print` 房主太阳能提案 PDF）。

- 受众：太阳能安装公司、清洁技术 SaaS 初创企业、家庭能源建筑师、房地产开发商以及具有环保意识的房主。
- 目标：交付一个明确以线索转化为导向的清洁技术 3D 工作台，融合触感建筑美学、真实季节性阴影物理以及清晰透彻的 25 年节省计算。
- 基调：北欧清洁技术建筑风格：日照般的清晰感、可信赖的能源计算、零喧闹噱头。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 库：three（MIT）、lucide-react（ISC）、@fontsource/space-grotesk（OFL-1.1）、@fontsource/inter（OFL-1.1）、@fontsource/jetbrains-mono（OFL-1.1）
- 构建：`npm run build` → `dist/` 中的静态文件。无后端、无服务器代码、无外部 API。
- 设置：
  - 配置 vite.config.ts，设置 base: './' 和 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字符的 @fontsource/space-grotesk（500、600、700）、@fontsource/inter（400、500、600）和 @fontsource/jetbrains-mono（400、500）。
  - 在 src/engine/ 下构建 14+ 个模块化 TypeScript 文件（solarModel.ts、sunPhysics.ts 真实太阳赤纬、按纬度/年积日/小时计算的太阳高度角与方位角方程 + 屋顶平面余弦入射因子 + 几何树木/烟囱阴影损失模型，financeEngine.ts 计算 12 个月 kWh 发电量、由电池 kWh 提升的自发自用率 %、停电备用小时数、系统总成本/净成本、回本年份及 25 年累计节省（按每年 0.5% 组件衰减），materialsPbr.ts 程序化单晶硅太阳能电池栅格、板岩屋顶与暖色木材壁板 CanvasTextures，scene3d.ts Three.js 现代建筑住宅置于景观基座上，带罗盘环、可见的外墙挂载电池组、可点击的屋顶面板网格、发光的 3D 天体太阳弧线与球体、投下 PCFSoftShadowMap 阴影的遮荫树及相机预设 Aerial 3/4、Roof Top、Sun-Path Low、Street View），src/presets/（homes.ts 包含 4 套完整建筑住宅），src/store/（solarStore.ts 带 50 步撤销/重做），src/components/（TopBar.tsx、Viewport3D.tsx、RoofControlRail.tsx、YieldRoiDeck.tsx、ProposalReportView.tsx），以及 src/exporters/（exportSolar.ts）。
  - 直接打开即进入阳光照射的 Modern Gable Residence，已安装 22 块清晰的单晶硅屋顶面板，头顶可见半透明金色 3D 太阳轨迹弧线，草坪上投下柔和的近午树影，系统容量 / 年 kWh / 25 年节省 KPI 条立即清晰可读。
  - 实现完整的离线导出：2x Aerial Proposal PNG（带清晰的标题及 kW / Payback / 25Y Savings 页脚）、2D Roof Array `.svg`、JSON 保存/加载，以及 `@media print` Homeowner Solar & Battery Proposal PDF。
  - 在 Playwright 中于 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 下，对全部 4 种房屋风格进行全面验证，点击屋顶面板开/关、Auto-Pack、拖动 Solar Hour & Season、Irradiance Heatmap、电池容量配置及导出，控制台零错误。

## 变量
- [BRAND] — 太阳能平台名称（默认：“HelioRoof”）。虚构的住宅太阳能规划品牌
- [SITE_LABEL] — 默认住宅标题（默认：“Hillcrest Modern Gable”）。初始加载的住宅与屋顶预设
- [LATITUDE_ZONE] — 太阳能气候纬度徽章（默认：“37.8° N · Temperate Sun”）。纬度与日照气候带标签
- [CURRENCY] — ROI 货币代码（默认：“USD”）。用于 25 年财务模型的货币代码
- [CREDIT] — 在页脚保留一个小型“Template by VibeFather”链接，指向 https://vibefather.ai/t/3d-residential-solar-roof-planner（默认：是；删除此行即可移除）

“页面与区块”下的文案是按默认值撰写的。如果你的取值不同，请为它们重写每一个标题、段落、标签和图片——保持相同的长度、语气和结构。布局、颜色、字体和动效保持所述不变。
将所有文案、图片路径和链接放在一个内容文件中（例如 `src/content.ts`），按区块作为键，以便日后无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开的部分。页面区块、布局、动效和素材说明仅对 Pro 会员开放：https://vibefather.ai/templates/3d-residential-solar-roof-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
