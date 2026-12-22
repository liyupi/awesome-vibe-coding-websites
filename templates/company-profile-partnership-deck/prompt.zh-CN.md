> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 公司简介合作方案演示文稿

请严格按照以下说明构建本网站。请将 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
为虚构模块化清洁能源工程公司 [COMPANY_NAME] 打造的 12 页企业资质、品牌简介与商业合作方案演示文稿（定位语「[TAGLINE]」，核心装机规模「[HEADLINE_METRIC]」，全球枢纽城市「[HQ_CITIES]」）。全套文稿由 6 张风格统一的建筑与工业实景摄影图支撑，均需下载至本地 public/assets/ 目录。内容涵盖使命与核心指标、交互式可点击全球足迹 SVG 地图（5 大区域枢纽点击实时更新遥测数据）、核心工程能力、3 个实景摄影项目聚焦案例、交互式合作层级对比表（3 条合作通道配可点击装机规模切换器）、高管推荐证言、国际认证合规矩阵与收尾联系页。支持方向键/空格/滑动翻页、G 键总览网格、N 键演讲者备注与计时器、F 键全屏以及横向 16:9 @media print PDF 打印输出。

- 目标受众：B2B 企业创始人、商务拓展高管、企业合作总监以及面向机构伙伴提案的清洁能源工程公司。
- 核心目标：呈现沉稳克制、可直接用于董事会汇报的国际级企业资质网页演示文稿，将建筑级摄影与交互式区域及合作层级探索融为一体。
- 语气风格：国际企业级清晰度、建筑美学气度、可验证的工程严谨性。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/plus-jakarta-sans (OFL-1.1)、@fontsource/inter (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 输出静态文件。无后端、无服务端代码、无外部 API。
- 项目配置：
  - 在 Vite 中配置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中本地引入 @fontsource/plus-jakarta-sans (600, 700, 800)、@fontsource/inter (400, 500, 600) 与 @fontsource/jetbrains-mono (400, 500)。
  - 将「素材」中列出的全部 6 张建筑风 webp 摄影图下载至 public/assets/，并严格通过 ./assets/<file> 相对路径加载。
  - 将全部 12 页内容、5 组可点击全球枢纽数据集、3 档交互式合作层级、认证清单与演讲者备注集中存放在 src/content.ts 中，并附带专用的横向 16:9 @media print 打印样式表。

## 变量
- [COMPANY_NAME] — 虚构企业名称（默认：「瓦尔德电网工程」）。虚构清洁能源工程公司名称
- [HEADLINE_METRIC] — 核心装机里程碑（默认：「累计部署 2.4 GW 模块化储能」）。核心资质规模数据
- [TAGLINE] — 企业定位语（默认：「专为快速部署而设计的电网级模块化清洁能源基础设施。」）。精炼的一句话使命陈述
- [HQ_CITIES] — 全球枢纽城市（默认：「奥斯陆 · 慕尼黑 · 西雅图」）。简短国际城市组合
- [CREDIT] — 在页脚保留一个指向 https://vibefather.ai/t/company-profile-partnership-deck 的小号「Template by VibeFather」链接（默认：是；删除本行即可移除）

「页面与区块」下的文案均基于默认值编写。如果你的变量值不同，请按相同长度、语气与结构重写每一条标题、段落、标签与画面说明；布局、配色、字体与动效保持不变。
请将全部文案、图片路径与链接集中存放在同一内容文件（例如 `src/content.ts`）中并按区块分键管理，以便后续无需改动组件即可替换内容。

## 设计规范
### 色彩
- 温润建筑石白 `#F6F4EF` — 16:9 幻灯片主舞台表面
- 桌面亚麻底衬 `#EAE6DD` — 外部演示视口衬底与卡片描边衬托
- 炭黑板岩 `#16181D` — 主标题、技术规格正文与深色对比收尾页
- 深邃祖母绿 `#0F766E` — 品牌主强调色、激活地图枢纽、合作层级高亮与认证徽章
- 岁月赤铜 `#C26D3D` — 辅助工程高亮、数据标注与幻灯片进度条
- 柔和石墨灰 `#4B5563` — 易读的次级企业说明正文
- 石纹细线 `#D8D3C8` — 利落的 1px 国际网格分隔线

### 字体排版
- 幻灯片标题、区块眉题与核心 KPI 大数字：Plus Jakarta Sans (OFL)，字重 600/700/800
- 企业叙事、项目规格与合作对比矩阵：Inter (OFL)，字重 400/500/600
- MW 装机读数、ISO 认证代码、页码编号与演讲计时器：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距规范：利落的 16:9 国际网格主舞台干净填满 1440x900 视口（紧凑均衡内边距，严禁出现过多纵向空白死区！），底部配紧凑演讲者 HUD 控制条（页码计数、G 总览、N 备注/计时器、F 全屏、打印 PDF）。390x844 移动端垂直整齐堆叠，并保留清晰易读的图注文字。
- 圆角规范：利落建筑几何精度：幻灯片主舞台与摄影图版 6px，规格徽章与地图枢纽胶囊 4px。
- 动效规范：平滑的横向幻灯片交叉淡变（200ms；在 prefers-reduced-motion 下瞬时切换）。
- 动效规范：第 04 页全球足迹 SVG 地图具备交互式枢纽脉冲与实时遥测卡片刷新。
- 视觉与图像风格：6 张风格统一的建筑与清洁能源摄影图（hq-architecture、modular-battery、solar-facade、offshore-wind、engineering-lab、microgrid-valley）分别专属应用于不同页面，辅以定制几何 SVG 全球足迹地图以及客户证言页的插画风高管人物头像。

## 页面与区块
### [COMPANY_NAME] — 企业资质与合作方案演示文稿 (`index.html`)
1. **第 01 页 — 建筑感企业封面跨页** — 气度非凡的 16:9 左右分屏封面，干净填满舞台全高：左侧（50%）呈现祖母绿等宽眉题「企业简介与合作资质」、加粗 Plus Jakarta Sans 大标题「[COMPANY_NAME]」、精炼定位语「[TAGLINE]」、赤铜色水平细线、醒目资质条（「[HEADLINE_METRIC] · 覆盖 18 国 · 99.94% 电网可用率」）及底部「[HQ_CITIES]」。右侧（50%）铺满无边出血的 `./assets/hq-architecture.webp`，附清晰的建筑规格角注（「总部展馆 · 奥斯陆峡湾」）。
   布局：均衡的 50/50 建筑感封面，舞台留白克制，零空洞留白带。
   动效：加载即刻清晰呈现。
2. **第 02–05 页 — 使命与规模、工程实验室、交互式全球足迹地图与核心能力** — 第 02 页（使命与业绩纪录）：利落 4 项高管 KPI 网格（「累计部署 2.4 GW」「42 家电网合作伙伴」「11 周模块化交付」「0.0 损工安全事故率」）置于战略使命支柱之上。第 03 页（硬件工程与研发）：非对称跨页将 `./assets/engineering-lab.webp` 与 3 项模块化工程差异化优势并排呈现。第 04 页（交互式全球足迹地图）：定制简约 SVG 世界地图标出 5 个可点击的祖母绿/赤铜区域枢纽（「北欧 · 840 MW」「德语区工业带 · 620 MW」「太平洋西北区 · 480 MW」「伊比利亚光储 · 290 MW」「东亚沿海 · 170 MW」）——点击任意枢纽立即刷新右侧区域资质卡片，展示实时装机容量、标杆客户行业与本地运维 SLA！第 05 页（核心工程能力）：4 列模块化系统架构（电网储能模块、建筑光伏幕墙、微电网控制器、全生命周期运维）。
   布局：节奏富有变化的瑞士企业网格跨页。
   动效：第 04 页支持交互式区域枢纽点选联动。
3. **第 06–08 页 — 三大实景摄影项目聚焦案例** — 第 06 页（案例 01 — 北欧峡湾电网储能站）：全高分栏配 `./assets/modular-battery.webp` 与技术参数表（「180 MWh · 9 周并网投运 · 年减排 4.2 万吨二氧化碳」）。第 07 页（案例 02 — 阿尔卑斯零碳园区）：非对称纵向跨页展示 `./assets/solar-facade.webp` 与建筑一体化能源遥测数据。第 08 页（案例 03 — 北海海上混合风电与山谷微电网）：双视觉跨页并置 `./assets/offshore-wind.webp` 与 `./assets/microgrid-valley.webp`，呈现电网韧性成效。
   布局：每张摄影图仅专属呈现于对应页面，打造建筑画册级案例跨页。
   动效：利落的页面切换过渡。
4. **第 09–12 页 — 交互式合作层级、高管证言、认证合规与联系合作** — 第 09 页（交互式合作层级对比）：可点击层级高亮切换器（「区域系统集成商」「联合开发合资体」「企业微电网业主」）+ 项目装机规模切换器（「50 MW」「150 MW」「500 MW」），在利落的 3 列对比矩阵中动态更新部署周期、资本支出分摊、质保年限与协同工程 SLA。第 10 页（合作伙伴证言）：3 条虚构电网与工业高管评价，搭配定制插画风 SVG 人物半身像（绝不使用单调首字母圆圈！）。第 11 页（认证、合规与 ESG）：结构工整的 6 格矩阵（ISO 9001、ISO 14001、IEC 62933 安全标准、UL 9540A、欧盟可持续分类对齐、零废弃循环回收）。第 12 页（全球合作联络）：极具冲击力的炭黑（#16181D）收尾跨页，呈现「[COMPANY_NAME]」、「[HQ_CITIES]」、合作部邮箱、可点击「复制合作部邮箱」按钮与「打印 / 保存 PDF」CTA。
   布局：结构严谨的企业收尾跨页 + 底部紧凑 46px 演讲者 HUD（上一页/下一页、01/12、G 总览网格、N 备注与计时器、F 全屏、打印 PDF）。
   动效：第 09 页层级与规模切换实时联动数据更新。

## 素材
- image：下载 https://media.vibefather.ai/assets/abe932f1-78d0-4f49-8a78-aeb62a5dfc5c/hq-architecture.webp 至 public/assets/hq-architecture.webp（alt：俯瞰宁静峡湾的北欧极简石灰岩与原木清洁能源总部展馆）。用于第 01 页。
- image：下载 https://media.vibefather.ai/assets/abe932f1-78d0-4f49-8a78-aeb62a5dfc5c/modular-battery.webp 至 public/assets/modular-battery.webp（alt：排列整齐的哑光炭黑与拉丝铝电网级模块化储能单元）。用于第 06 页。
- image：下载 https://media.vibefather.ai/assets/abe932f1-78d0-4f49-8a78-aeb62a5dfc5c/solar-facade.webp 至 public/assets/solar-facade.webp（alt：覆以深祖母绿板岩色光伏玻璃与阳极氧化铜鳍片的现代阿尔卑斯建筑）。用于第 07 页。
- image：下载 https://media.vibefather.ai/assets/abe932f1-78d0-4f49-8a78-aeb62a5dfc5c/offshore-wind.webp 至 public/assets/offshore-wind.webp（alt：晨雾笼罩的北海海面上矗立的极简白色海上风力发电机组）。用于第 08 页。
- image：下载 https://media.vibefather.ai/assets/abe932f1-78d0-4f49-8a78-aeb62a5dfc5c/engineering-lab.webp 至 public/assets/engineering-lab.webp（alt：明亮极简的清洁能源工程实验室，陈列橡木工作台与精加工铜制部件）。用于第 03 页。
- image：下载 https://media.vibefather.ai/assets/abe932f1-78d0-4f49-8a78-aeb62a5dfc5c/microgrid-valley.webp 至 public/assets/microgrid-valley.webp（alt：俯瞰带木结构建筑与微电网系统的现代北欧生态工业园区）。用于第 08 页。
- icon：使用 Lucide React 图标（lucide-react，ISC 许可）呈现演讲者 HUD、地球、安全护盾认证、复制与打印图标。
- font：通过 @fontsource/plus-jakarta-sans、@fontsource/inter 与 @fontsource/jetbrains-mono 本地自托管字体（均为 OFL-1.1）。

## 禁忌事项
- 严禁在幻灯片页眉、页脚或演讲者 HUD 中渲染任何「Template by VibeFather」或第三方水印字样。
- 严禁在 16:9 舞台内容上下留下过多无意义的纵向空白内边距；请让字体排版与无边出血摄影图保持均衡饱满。
- 严禁运行时外链盗链图片；务必将全部 6 张 webp 文件下载至 public/assets/ 并通过 ./assets/<file> 引用。
- 严禁使用真实能源公司商标（Siemens、Tesla、ABB、Vestas、Schneider）；保持公司与合作伙伴严格虚构。
- 严禁加载 CDN 字体或输出 source map；Vite 须配置 base: './' 与 sourcemap: false。

---
— Prompt by VibeFather · https://vibefather.ai/t/company-profile-partnership-deck · CC BY-NC 4.0（非商业使用；商业用途需 VibeFather Pro 许可） · 移除申请：https://vibefather.ai/takedown
