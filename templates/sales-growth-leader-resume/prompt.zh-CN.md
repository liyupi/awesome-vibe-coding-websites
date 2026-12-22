> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 销售增长负责人简历

请严格按照以下规范构建本网站。请将所有 [VARIABLES] 替换为你自己的内容；其余部分保持不变。

## 简介
一款利落的编辑风双模式销售与增长负责人在线简历，支持在「高管作品集模式」（GTM 业务赛道筛选、内联 SVG ARR 增长曲线与 8 季度业绩达成率图表、可展开的标杆大单打法手册）与「ATS 友好打印模式」（严格的 @media print PDF 排版）之间即时切换，并内置一键「复制邮箱」与「复制 Markdown 简历」操作。

- 受众：正在评估或展示成熟营收增长领导力的创始人、CEO、高管猎头以及 GTM 负责人。
- 目标：以沉稳的出版级质感呈现可量化的商业带队战绩与可复用的企业级 GTM 打法手册，同时确保 100% 兼容 ATS 简历解析与打印清晰度。
- 调性：高管风范、商业敏锐、干脆利落且数据扎实——呈现具体的 ARR 营收数据与留存率，杜绝空洞的销售套话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC), @fontsource/fraunces (OFL-1.1), @fontsource/inter (OFL-1.1), @fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - npm install

## 变量
- [CANDIDATE_NAME] — 高管全名（默认：「林舒然」）。虚构的销售副总裁或增长负责人姓名
- [HEADLINE] — 高管定位标语（默认：「全球销售副总裁 · 企业级 B2B 与 PLG 增购扩张」）。凝练的 GTM 领导力定位
- [LOCATION] — 所在地与差旅范围（默认：「上海 · 支持全球差旅」）。常驻城市与覆盖区域
- [EMAIL] — 直连邮箱（默认：「shuran@linshuran-gtm.com」）。虚构的联系邮箱
- [ARR_HEADLINE] — 代表性 ARR 里程碑（默认：「1800 万 → 6400 万美元 ARR」）。页头展示的核心营收规模跃升数据
- [CREDIT] — 在页脚保留一个轻量的「Template by VibeFather」链接，指向 https://vibefather.ai/t/sales-growth-leader-resume（默认：保留；删除此行即可移除）

「页面与区块」中的文案均按上述默认值编写。如果你的变量值不同，请按相同的篇幅、调性与结构重写所有标题、段落、标签与画面文案。布局、色彩、字体与动效须严格保持一致。
请将所有文案、图片路径和链接集中存放在同一个内容文件中（例如 `src/content.ts`），按区块键值组织，以便后续无需修改组件代码即可替换内容。

## 设计规范
### 色彩
- 编辑石纸底 `#F6F5F1` — 柔和温润的文档纸张外围底色
- 简历纯白纸 `#FFFFFF` — 利落的高管简历正文纸面
- 炭墨深黑 `#121417` — 主标题、核心数据与 ATS 打印墨色
- 板岩正文灰 `#4B5563` — 履历成就要点与大单复盘摘要
- 营收祖母绿 `#0F6B4E` — 超额达成柱条、NDR 净金额留存高亮及激活筛选胶囊
- 海军蓝点缀 `#1E3A5F` — 高管分割线、ARR 增长柱条与次级标签

### 字体排版
- 高管姓名与主要编辑风板块标题：Fraunces (OFL)，字重 500/600
- 业绩要点、标杆交易故事与模式切换控件：Inter (OFL)，字重 400/500/600
- ARR 营收数字、业绩达成率（138%）、ACV 客单价与在职时长标记：JetBrains Mono (OFL)，字重 400/500/600

### 布局与动效
- 间距规范：桌面端采用精致的 max-w-4xl 居中简历纸面，配利落 1px 分隔线（#E5E2DA），并通过干净的 @media print 样式隐藏所有交互工具栏。
- 圆角规范：4px-6px 精致编辑风按钮与指标卡片。
- 动效：「高管作品集模式」下平滑的 GTM 赛道筛选高亮与可展开的企业大单案例抽屉
- 动效：「ATS 友好打印模式」下零冗余动效干扰
- 图像风格：纯粹的排版与内联 SVG 商业数据图表展示：连续 8 季度业绩达成率对比 100% 目标柱状图、ARR 增长轨迹迷你图以及简洁几何字母徽标。零外部人像照片。

## 页面与区块
### 林舒然 — 销售副总裁与增长负责人简历（`index.html`）
1. **吸顶双模式操作栏（打印时隐藏）** — 分段开关支持在「高管作品集模式」与「ATS 友好打印模式」间即时切换，提供快捷操作（`复制邮箱`、`复制 Markdown 简历`、`打印 / 导出 PDF`），并在作品集模式下启用 GTM 赛道筛选胶囊（`全部`、`企业级直销`、`PLG 增购扩张`、`渠道与生态合作`、`RevOps 营收运营`）。
   布局：紧凑的 56px 顶部工具栏，在 @media print 打印样式中完整隐藏。
2. **高管抬头与 4 项核心商业记分牌** — 呈现 [CANDIDATE_NAME]、[HEADLINE]、[LOCATION]、可点击的 [EMAIL]、高管简介，以及高对比度 4 列商业记分牌（[ARR_HEADLINE]、「连续 8 季度平均达成率 138%」、「124% 净金额留存率 NDR」、「42 人全球 GTM 团队」）；在作品集模式下还附带交互式内联 SVG「连续 8 季度业绩达成率 vs 100% 目标」图表。
   布局：均衡的编辑风页头下方承接 4 格利落 KPI 记分牌与横向 SVG 达成率图表。
3. **领导履历时间线与可展开标杆大单打法手册** — 展示在三家虚构 B2B 软件企业的管理履历（青岚云科技 全球销售副总裁、北极星数据 企业级销售总监、子午线运维 企业级大客户经理），使用相对在职时长（「现任 · 3 年」、「前任 · 3.5 年」、「前任 · 2.5 年」——绝无公历年份）。每段履历附带可筛选的 GTM 领域标签、扎实量化业绩要点（ACV 提升、成单周期缩短、多年期大客户签约），并在作品集模式下提供可展开的「查看标杆大单打法手册」抽屉，拆解合同金额、内部推手策略与增购扩张路径。
   布局：作品集模式下为双栏高管版式，切换至打印模式后严格收敛为单栏 ATS 层级结构。
4. **GTM 方法论、创业顾问履历与教育背景** — 结构化呈现核心能力矩阵（MEDDPICC 企业级商机评估、多年期价值签约、PLG 转企业级大单闭环、董事会级商机管道预测）、初创公司 GTM 顾问经历，以及教育背景（太平洋海岸大学 经济学学士——虚构高校，绝无公历年份）。
   布局：作品集模式下为清爽双列网格，打印模式下为线性 ATS 块状排版。

## 素材
- font：在 src/main.tsx 中通过 npm 导入自托管的 @fontsource/fraunces、@fontsource/inter 与 @fontsource/jetbrains-mono
- icon：使用 lucide-react 图标库中的 Printer、Copy、Check、TrendingUp、Briefcase、ChevronDown、Mail、MapPin 与 Award

## 禁忌事项
- 务必在 vite.config.ts 中设置 base: './'，确保 dist/index.html 使用相对路径 ./assets/... 加载脚本与样式表（绝不使用绝对路径 /assets/...）。
- 绝不提及真实 B2B SaaS 雇主、院校或真实人物（不得出现 Salesforce、HubSpot、Snowflake、Stripe、Datadog、Gong、Harvard、Wharton）。
- 绝不在履历起止时间、毕业日期或页脚中出现具体公历年份（请使用「现任 · 3 年」、「前任 · 3.5 年」、「Q1..Q8」）。
- 绝不允许「ATS 友好打印模式」在打印时残留交互筛选栏或出现多栏裁切——必须配备干净的 @media print 样式表。
- 绝不加载外部字体或 CDN 脚本。

---
— Prompt by VibeFather · https://vibefather.ai/t/sales-growth-leader-resume · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
