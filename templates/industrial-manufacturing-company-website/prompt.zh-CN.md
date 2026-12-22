> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 工业制造公司网站

请严格按照以下说明构建本网站。将 [VARIABLES] 替换为你自己的值；其余所有内容保持不变。

## 简介
为 [BRAND] 构建单页企业网站——这是一家由 [FOUNDER] 在 [CITY] 创立、拥有 [EXPERIENCE] 来图加工经验的精密机加工与钣金制造车间。页面集中呈现带真实公差与材料的加工能力、设备清单表、服务行业、检测导向的品质体系、配零件实拍图的案例研究、带模拟附件上传筹码与批量阶梯的询价（RFQ）表单、附透明计算规则的交期与单价区间估算器，以及车间招聘区块。整体采用机加工钢灰基调，辅以电光蓝与警示黄细节点缀；搭配无人物正脸的利落零件、机床与整洁车间实拍图。所有机床、零件、客户与价格均为虚构示例数据。

- 目标受众：主要面向寻找机加工或钣金制造供应商的结构设计工程师、采购专员与生产经理——他们在拨打电话前，会先快速扫视公差、材料与产能。次要受众：钣金厂、模具厂及各类来图加工的 B2B 制造车间。
- 核心目标：推动访客从「他们能否做到我的公差」迈向提交 RFQ：一屏内用数据证明实力，用估算器解答「多久能交、大概多少钱」，再让 RFQ 表单成为整页路径最短的转化出口。
- 语气风格：车间实干派表达：短促的陈述句、处处见数据、零营销浮夸词。读起来宛如经验老道的报价工程师在工单间隙亲笔写就。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、vite (MIT)、typescript (Apache-2.0)、tailwindcss (MIT)、motion (MIT)、lucide-react (ISC)、@fontsource/archivo (OFL-1.1)、@fontsource/ibm-plex-mono (OFL-1.1)
- 构建：`npm run build` → 在 `dist/` 中输出静态文件。无后端、无服务端代码、无外部 API。
- 配置与架构：
  - 创建一个 Vite 6 + React 18 + TypeScript 项目，设置 base './'、build.outDir 'dist'、build.sourcemap: false。无路由、无后端、无服务端代码。
  - 安装 Tailwind CSS 3.4 及 PostCSS 与 Autoprefixer。将下方精确色板扩展至主题，设置 fontFamily.display 为 'Archivo'、fontFamily.mono 为 'IBM Plex Mono'；全部规格参数、公差、价格与表格数值均采用 IBM Plex Mono 渲染。
  - 在 src/main.tsx 中通过 @fontsource/archivo 与 @fontsource/ibm-plex-mono 自托管 Archivo（字重 500、600、700）与 IBM Plex Mono（字重 400、500）。严禁从 CDN 加载字体。
  - 使用来自 'motion/react' 的 Motion（motion、useInView、useReducedMotion）实现入场显现与估算器数字过渡；所有动画均受 useReducedMotion() 门控。
  - 将全部文案与数据集中存放在 src/content.ts 中：品牌文案、首屏内容、能力卡片（工艺、公差、表面处理、材料）、设备行（机床、行程、主轴/公差、备注）、服务行业、品质条目、案例研究、估算器配置（各工艺基础天数、批量阶梯加天数、表面处理加天数、材料价格系数与基准单价）、招聘岗位与 RFQ 选项。当变量变更时，在此处同步改写依赖文案，并从 [BRAND] 与 [PHONE] 派生存储键名与 tel: 链接，确保不留任何默认品牌残余。
  - 交期估算器精确计算公式：工作日 = 工艺基准天数（CNC 铣削 3、CNC 车削 2、钣金焊接 4、仅表面处理 1）+ 批量阶梯天数（1 件 → 0、10 件 → 2、50 件 → 5、250 件 → 9、1,000 件 → 14）+ 表面处理加天数（机加工本色 0、喷砂 2、钝化 3、阳极氧化 4）；预算单价区间 = 按数量基准单价（1 件 → $185、10 件 → $52、50 件 → $31、250 件 → $19.50、1,000 件 → $14）× 材料系数（ABS 0.8、6061 铝合金 1.0、304 不锈钢 1.35、Gr5 钛合金 1.9），按 ±15% 区间四舍五入至整美元展示；输出区逐条列出所有生效规则（如「CNC 铣削基准 3 天」「250 件批量阶梯 +9 天」「阳极氧化 +4 天」）并附免责声明「仅为排产估算——提交图纸发起 RFQ 后返回正式报价。」将输入条件持久化到 localStorage 的 [BRAND_SLUG]-estimate 键下。
  - 仅在深色首屏与估算器区块以 CSS 背景绘制克制的蓝图网格（24px 间距的 1px 细线，约 3% 透明度）；警示黄仅用于区块标题顶部的 4px 斜纹细条与「最常询价」标签，严禁大面积铺底。
  - RFQ 文件上传采用如实模拟方案：带 Upload 图标的虚线拖放筹码，点击后附加上固定的示例附件筹码「bracket-rev3.step · 2.4 MB」（右侧带 X 可移除），并配 12px 说明「演示附件——不会上传任何文件。」严禁使用会发送数据或提交 FormData 的真实上传交互。
  - 仅使用以下 lucide-react 图标：Phone、Upload、FileText、Ruler、Layers、Cog、ScanLine、Wrench、Factory、ClipboardCheck、CheckCircle2、ShieldCheck、ChevronRight、ArrowRight、Menu、X、Clock、Users、MapPin、Gauge、Package。
  - 将估算器输入与 RFQ 提交记录持久化到以 [BRAND_SLUG] 为命名空间的 localStorage 中；恢复 JSON 时须校验格式，遇到异常数据静默恢复默认值。
  - 构建前将「素材」中列出的六张生成摄影图下载至指定 public 路径。在项目根目录创建 ASSETS.md，列出每个文件的路径、来源 URL、作者或生成器与许可证。
  - 只需简洁的 `<title>[BRAND]</title>` 与 favicon（钢灰方底配电光蓝十字准星标记）；不添加 meta 描述、Open Graph 标签、JSON-LD 或站点地图。

## 变量
- [BRAND] — 车间名称（默认：「海沃森精密制造」）。虚构的制造车间名；由代码派生十字准星标识。
- [CITY] — 所在城市（默认：「海布鲁克」）。车间所在地，出现在首屏、页脚与招聘文案中。
- [FOUNDER] — 创始人（默认：「英格丽·海沃森」）。虚构的工厂负责人，出现在首屏与品质文案中。
- [PHONE] — 报价电话（默认：「(555) 771-3460」）。报价台直线电话，以纯数字生成 tel: 链接。
- [EXPERIENCE] — 从业年限（默认：「26 年」）。如「26 年」之类的简洁短语，用于首屏与统计数据。
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」署名链接，指向 https://vibefather.ai/t/industrial-manufacturing-company-website（默认：yes；删除此行即可移除）

「页面与区块」中的文案均按默认值编写。如果你的变量值不同，请按相同长度、语气和结构改写每一处标题、段落、标签与图片说明。布局、配色、字体与动效保持原样。
将所有文案、图片路径和链接集中存放在同一个内容文件（例如 `src/content.ts`）中并按区块索引，方便日后直接替换内容而无需修改组件。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/industrial-manufacturing-company-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
