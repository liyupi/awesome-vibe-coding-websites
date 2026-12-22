> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 3D 住宅太阳能屋顶规划器

请严格按照以下说明构建本网站。请将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为 [BRAND] 打造一款制作极致精良、高转化率的 Three.js 3D 住宅光伏与户用储能屋顶规划器，预载示例建筑「[SITE_LABEL]」（纬度气候区「[LATITUDE_ZONE]」，计价币种 [CURRENCY]）。整体采用日光通透的建筑雪花石膏白（`#F5F6F3`）、鼠尾草灰石面板（`#ECEEE9`）、深板岩墨色（`#141A21`）、光伏丰收琥珀金（`#D97706`）、清洁能源祖母绿（`#059669`）与电费单板岩灰，将交互式 Three.js 建筑住宅模型与真实太阳几何学及 25 年 ROI 测算物理融为一体：（1）4 套建筑住宅与屋面拓扑预设（`现代双坡人字顶住宅`、`错层单坡建筑宅邸`、`地中海四坡别墅`、`双翼庭院住宅`），支持实时调节屋面倾角（`15°–45°`）、建筑方位角（`0°–360°`，围绕清晰可见的北/东/南/西罗盘环旋转建筑！）、遮挡物开关（`烟囱`、`屋顶天窗`、`遮荫橡树`）以及利落的深色板岩/直立锁边金属屋面纹理；（2）**交互式 3D 屋顶光伏组件阵列**——直接点击屋面任意槽位即可增减单片 440W 全黑单晶硅光伏板（精细绘制金属银色电池片栅线与阳极氧化安装导轨！），支持一键 **`⚡ 自动排布最大阵列`** 或 **`仅排布无遮荫区域`**，并可切换**太阳辐照度热力图叠加层**，按余弦入射角与树荫遮挡系数实时着色渲染各屋面与组件！（3）**真实 3D 天球太阳轨迹弧与 12 个月阴影投射**——拖动**太阳时刻（`06:00–19:30`）**与**季节/月份（`冬至` / `春秋分` / `夏至` 或 `第 1–12 月`）**，观察发光 3D 太阳光球沿半透明天穹轨道弧平稳滑行，烟囱与遮荫大树投下的真实方向阴影实时掠过光伏阵列！（4）**真实发电量与 25 年业主财务引擎**——支持交互式调节家庭月均电费（`$80–$650`）、电价费率（`$/kWh`）、电价年通胀率（`%/年`）、户用储能电池组容量（`0 / 13.5 / 27 / 40.5 kWh`，并在建筑车库外墙上直观渲染出利落的壁挂式储能电池模块！）以及全款 vs 光伏贷款切换，实时驱动 5 项核心决策 KPI（`装机容量 kW`、`年发电量 kWh`、`用电自给抵消率 %`、`预计回本年限`、`25 年累计净收益 $`）+ 两张清晰的交互式 SVG 图表（**月度光伏发电量 vs 家庭用电负荷**与 **25 年累计现金流与回本曲线**）+ 停电应急备电时长读数！以及（5）真正的离线导出能力（2x 俯视带标注方案 PNG、2D 屋面排布图 `.svg`、JSON 项目存档/载入以及 `@media print` 业主光伏方案 PDF）。

- 目标受众：分布式光伏安装服务商、清洁能源 SaaS 初创团队、户用能源建筑师、房地产开发商以及注重低碳节能的住宅业主。
- 核心目标：打造一款极具获客转化力的清洁科技 3D 规划工作台，将触感建筑之美、真实季节阴影物理与一目了然的 25 年收益账单完美结合。
- 语气风格：北欧清洁科技建筑美学：明朗通透的日光感、值得信赖的能源测算精度、零浮夸噱头。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：three (MIT)、lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 vite.config.ts 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地打包纯拉丁字体 @fontsource/space-grotesk (500, 600, 700)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 架构 14 个以上模块化 TypeScript 文件，分布于 src/engine/（solarModel.ts；sunPhysics.ts 按纬度/年内天数/时刻计算的真实太阳赤纬、高度角与方位角方程 + 屋面余弦入射系数 + 几何树荫/烟囱遮挡折损模型；financeEngine.ts 计算 12 个月 kWh 发电量、储能容量提升的自发自用率 %、停电备电小时数、税前/净系统造价、回本年份及计入 0.5%/年组件衰减的 25 年累计净节省；materialsPbr.ts 程序化单晶硅电池片栅线、板岩屋瓦与温润木饰面 CanvasTextures；scene3d.ts Three.js 景观台座上的现代建筑住宅、罗盘环、可见外墙挂装电池组、可点击屋顶组件网格、发光 3D 天球太阳轨迹弧与太阳球、投射 PCFSoftShadowMap 阴影的遮荫大树以及航拍 3/4、屋顶俯视、低角度日照轨、街景等机位预设）、src/presets/（homes.ts 含 4 套完整建筑住宅预设）、src/store/（solarStore.ts 支持 50 步撤销/重做）、src/components/（TopBar.tsx、Viewport3D.tsx、RoofControlRail.tsx、YieldRoiDeck.tsx、ProposalReportView.tsx）与 src/exporters/（exportSolar.ts）。
  - 打开页面即直接呈现明媚阳光下的「现代双坡人字顶住宅」，屋面已预装 22 块清晰单晶硅光伏板，空中悬浮半透明金色 3D 太阳轨迹弧，草坪上投下柔和的上午树影，顶部/侧栏的装机容量 / 年发电量 / 25 年净收益 KPI 清晰可辨。
  - 完整实现离线导出：2x 航拍方案 PNG（附清晰标题与 kW / 回本年限 / 25 年收益页脚）、2D 屋面阵列 `.svg`、JSON 存档/载入，以及 `@media print` 业主光储方案 PDF。
  - 在 Playwright 中针对 1440x900、1920x1080、390x844 移动端及 prefers-reduced-motion 全面验证 4 套住宅风格切换、点击增删光伏板、一键自动排布、拖动太阳时刻与季节、辐照度热力图、电池容量切换及各项导出，确保零控制台报错。

## 变量
- [BRAND] — 光伏规划平台名称（默认：「曦顶光能」）。虚构住宅光伏规划品牌
- [SITE_LABEL] — 默认住宅名称（默认：「山脊现代人字顶住宅」）。初始加载的住宅与屋顶预设
- [LATITUDE_ZONE] — 纬度气候标识（默认：「北纬 37.8° · 温带日照区」）。纬度与太阳气候带标签
- [CURRENCY] — ROI 计价币种代码（默认：「USD」）。25 年财务测算所用币种代码
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/3d-residential-solar-roof-planner 的小号「Template by VibeFather」链接（默认：是；删除本行即可移除）

「页面与区块」下的文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一条标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将全部文案、图片路径与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需改动组件即可替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/3d-residential-solar-roof-planner?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
