> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 社区银行网站

请严格按照以下规范构建该网站。将 [VARIABLES] 替换为你的实际内容，其余部分保持不变。

## 简介
为服务 [CITY] 已达 [EXPERIENCE]、由行长 [FOUNDER] 领衔的社区银行 [BRAND] 打造的单页官网。整页围绕个人金融、企业服务与信贷业务展开，核心内嵌两款真实可用的测算工具：附带代码绘制摊还曲线的贷款计算器，以及支持综合年化利率与到期日历计算的阶梯大额存单（CD）配置器。此外还包含示例利率表、带营业时间的风格化网点与 ATM 地图、五步转户清单与反诈安全中心。所有利率均为附带声明的示例数据；网站绝不提及真实金融机构，绝不宣称任何存款保险背书，也绝不提供理财建议。全部网点、ATM 与数值均为虚构。

- 目标受众：主要面向在本地社区机构与大型银行 App 之间权衡的 [CITY] 周边家庭与小微企业——他们希望利率透明可见、门口就有可走进咨询的实体网点，且开户流程无任何诱导陷阱。次要受众：希望复用这两款测算工具的信用社与地方信贷机构。
- 核心目标：打消访客「本地银行到底有没有竞争力」的疑虑，促成一次真实的面对面沟通：先亮出清晰数字（公开示例利率与可见算式的测算工具），再证实网点触手可及，将换卡转户拆解为五条轻松可勾选的步骤，最后提供简短的回电预约表单。
- 语气风格：平实、从容的资深银行家口吻——如同可靠的分行经理坐在办公桌对面为你娓娓道来各项数字。客观说明而非推销建议，自信沉稳而绝不浮躁。

## 技术栈
- 框架：Vite 6 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：react (MIT)、react-dom (MIT)、vite (MIT)、typescript (Apache-2.0)、tailwindcss (MIT)、motion (MIT)、lucide-react (ISC)、@fontsource/lora (OFL-1.1)、@fontsource/public-sans (OFL-1.1)
- 构建：`npm run build` → 生成静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 工程配置：
  - 创建 Vite 6 + React 18 + TypeScript 项目，配置 `base: './'`、`build.outDir: 'dist'`、`build.sourcemap: false`。无路由、无后端、无服务端代码。
  - 通过 PostCSS 与 Autoprefixer 安装 Tailwind CSS 3.4，在主题中精确扩展下方色板，并设置 `fontFamily.display` 为 `'Lora'`、`fontFamily.body` 为 `'Public Sans'`。
  - 通过 `@fontsource/lora` 与 `@fontsource/public-sans` 自托管 Lora 字重 600/700 与 Public Sans 字重 400/500/600/700，于 `src/main.tsx` 导入。严禁从 CDN 加载字体。
  - 使用来自 `'motion/react'` 的 Motion（`motion`、`useInView`、`useReducedMotion`）实现入场与数字缓动；所有动画均受 `useReducedMotion()` 开关控制。
  - 将全部文案与数据集中存放于 `src/content.ts`：品牌文本、首屏文案、服务清单、利率表行项（产品、期限、示例年化 APY、备注）、计算器默认参数、阶梯存单各档利率、网点与 ATM 及营业时间、转户清单步骤、安全贴士、统计数据与表单选项。变量值变更时，同步改写依赖文案，并由 [BRAND] 与 [PHONE] 动态派生本地存储键名与 `tel:` 拨号链接，杜绝默认品牌残留。
  - 贷款计算器精确公式：月供 `monthly = P × r(1+r)^n ÷ ((1+r)^n − 1)`，其中 `r = rate ÷ 1200`、`n = term`（月数）；交互控件：金额滑块 `$5,000–$600,000`（默认按揭款 `$320,000`）、利率滑块 `3.0%–9.0%` 步进 `0.05`（默认 `6.40%`）、期限胶囊 `120 / 180 / 240 / 360` 个月（默认 `360`）；输出结果：月供金额、累计利息、还款总额，均四舍五入至整美元；图表为手写 SVG 双序列时间轴图——剩余本金折线与累计利息面积，按 24 个等距采样点实时重算，并以 250ms 路径过渡重绘；附注「仅作示例测算，不构成授信要约。」
  - 阶梯存单（CD）配置器精确公式：存款输入 `$5,000–$500,000` 步进 `$1,000`（默认 `$25,000`），等额拆分为四档——12 个月 `4.00%` APY、24 个月 `3.85%`、36 个月 `3.70%`、60 个月 `3.55%`；每档到期本息 = `share × (1 + APY ÷ 12) ^ months`；综合年化 `blended APY` = 按各档份额加权的平均年化（等额拆分即算术平均）；输出结果：综合年化 APY、四档明细行（期限、APY、分配本金、到期价值）、四档全部满期总价值，以及滚动到期提示「每 12 个月有一笔到期——将到期款项续存为新的 60 个月存单，即可让阶梯持续运转」；输入值持久化至 `localStorage` 键 `[BRAND_SLUG]-ladder`。
  - 网点地图以纸白面板上的风格化内联 SVG 绘制：简化街道网格、蜿蜒河道曲线、三枚黄铜芯墨绿网点标针（标注网点名称）与六枚黄铜 ATM 圆点；顶部筛选胶囊（全部 / 仅网点 / 仅 ATM）控制标记显隐；地图旁列出各网点营业时间；附带示例说明「此处营业时间仅供模板演示——节假日安排以网点公告为准。」不使用真实地图瓦片，不涉及真实地理坐标。
  - 五步转户清单支持实时勾选交互：五条步骤（「在线或到店开立 [BRAND] 账户 — 仅需 15 分钟」、「变更工资直发账户（我们为你备妥交予人事部门的表单）」、「将账单代缴与自动扣款指向新账户」、「保留旧账户两周，待未入账支票与刷卡消费结清」、「正式注销旧账户并索取书面销户回执」），勾选状态持久化至 `localStorage` 键 `[BRAND_SLUG]-switch`，并实时更新「已完成 3 / 5」进度胶囊。
  - 仅限使用以下 `lucide-react` 图标：`Phone`、`Landmark`、`PiggyBank`、`Briefcase`、`Home`、`Car`、`ShieldCheck`、`Lock`、`AlertTriangle`、`CheckCircle2`、`MapPin`、`Clock`、`ChevronRight`、`ArrowRight`、`Menu`、`X`、`Calculator`、`TrendingUp`、`Users`、`FileCheck`。
  - 将阶梯存单输入、转户清单勾选状态与联系表单草稿以 `[BRAND_SLUG]` 命名空间持久化至 `localStorage`；读取还原时须校验 JSON 结构，遇畸形数据静默恢复默认。
  - 构建前将「素材」章节列出的五张生成照片下载至指定的 `public/` 路径，并在项目根目录创建 `ASSETS.md`，逐一记录每个文件的路径、来源 URL、作者或生成工具及许可证。
  - 仅需包含 [BRAND] 的简洁 `<title>` 与网站图标（墨绿方形配黄铜币徽标）即可；不添加 meta 描述、Open Graph 标签、JSON-LD 或 sitemap。

## 变量
- [BRAND] — 银行名称（默认："安麓社区银行"）。虚构银行名称；代码中据此派生黄铜币品牌徽标。
- [CITY] — 所在城镇（默认："清溪镇"）。银行总部所在城镇，出现在首屏、网点列表、地图标签与页脚。
- [FOUNDER] — 行长姓名（默认："林慧芳"）。虚构银行行长姓名，出现在首屏与关于我们文案中。
- [PHONE] — 联系电话（默认："0555-664-1000"）。网点专线；`tel:` 链接仅保留纯数字。
- [EXPERIENCE] — 服务年限（默认："93 年"）。如「93 年」般的简明短语，用于首屏与统计文案。
- [CREDIT] — 在页脚保留一行小字「Template by VibeFather」并链接至 https://vibefather.ai/t/community-bank-website（默认：是；删除本行即可移除）

以下「页面与区块」中的文案均基于默认值编写。如果你的变量值不同，请按新设定改写每一处标题、段落、标签与图片说明——保持相近篇幅、语气与结构。布局、色彩、字体与动效规范保持不变。
请将全部文案、图片路径与链接集中存放于单一内容文件（例如 `src/content.ts`），按区块键名组织，方便后续在不改动组件代码的前提下替换内容。

---
这是 VibeFather Pro 模板公开预览的部分。完整中文/英文提示词（设计细节、完整页面区块、动效与素材指令）及工程源码仅对 Pro 会员开放：https://vibefather.ai/zh/templates/community-bank-website?utm_source=github&utm_medium=readme&utm_campaign=awesome-vibe-coding-websites&utm_content=pro-prompt-zh
