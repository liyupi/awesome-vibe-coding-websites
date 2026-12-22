> **简体中文提示词**：与英文原版 1:1 对应，可直接复制到 Cursor、Claude Code、Codex、Trae 等 AI 编程工具生成中文网站。
> 在线 Demo 由英文原版 [prompt.md](prompt.md) 生成，如需 100% 复刻英文原版请使用 `prompt.md`；`[VARIABLES]`、代码、命令、包名、色值和字体名保持英文原样。
> 独立中文配色与设计系统规范：[DESIGN.zh-CN.md](DESIGN.zh-CN.md)

# 年度绩效晋升演示文稿

严格按照以下说明构建此网站。将其中的 [VARIABLES] 替换为你自己的内容，其余部分保持不变。

## 简介
面向 [CANDIDATE_NAME]（在 [COMPANY_NAME] 任职的虚构 [CURRENT_ROLE]，正申报晋升 [TARGET_LEVEL]）打造的利落现代产品工艺风 11 页 16:9 年度绩效评审与资深主任工程师晋升答辩材料。视觉采用明亮的建筑纸白（#FBFBF9）、纯白卡片面（#FFFFFF）、深石墨墨色（#141518）、精密钴蓝（#2563EB）与翡翠增量徽章色（#059669），结合 Space Grotesk + DM Sans + JetBrains Mono 打造清晰锐利的排版层次。内容流畅贯穿 11 页高信噪比 16:9 评审委员会幻灯片：（01）晋升材料封面（[CANDIDATE_NAME]、[CURRENT_ROLE] → [TARGET_LEVEL]、[COMPANY_NAME]、考核周期胶囊标签，不含具体日历年份）；（02）周期成果一览 Bento 影响力计分卡（4 项超大号可验证 KPI：-64% 结算 p99 延迟、年度云成本节省 $420K、99.99% 支付可用性、指导培养 5 位工程师）；（03）旗舰项目 #1——分布式账本缓存架构（清晰呈现问题 → 架构决策 → SVG 架构示意图 → 量化成果）；（04）旗舰项目 #2——零停机多区域容灾切换与成本调优；（05）标志性交互页——工程影响力与胜任力浏览器（按晋升维度筛选已交付项目：全部 / 架构设计 / 系统可靠性 / 辅导培养 / 商业影响，并可切换优化前 vs 优化后 SVG 基准对比柱状图，精确检视 p99 毫秒延迟、月度成本与故障率变化）；（06）跨团队技术领导力与 RFC 提案履历（主导撰写 6 篇 RFC 并获 4 个研发小队采纳）；（07）导师辅导、招聘面试环与新人入职效能倍增；（08）同侪与跨职能干系人背书（来自资深主任产品经理、首席工程师与工程经理的 3 段凝练实名引述）；（09）坦诚的成长复盘与工程经验教训；（10）下一周期主任级职责范围与多季度路线图（下一半年度 / 远期展望 +1，不含具体日历年份）；（11）评审委员会附录、文档索引与联系方式（[CANDIDATE_EMAIL]），附带打印为 PDF 按钮。完整的演讲者人机交互支持：方向键/空格键/Home/End 键翻页、触控滑动、底部进度条、G 键总览网格、N 键演讲者备注 + 实时计时器、F 键全屏，以及清晰的 @media print 16:9 横向 PDF 导出。

- 受众：正在准备年度绩效回顾或晋升答辩材料的高级软件工程师、主任级候选人、工程经理、产品经理及设计师。
- 目标：为忙碌的科技从业者提供一套开箱即用、可快速定制且符合评审委员会标准的晋升演示文稿，以清晰锐利的商业价值与架构杠杆呈现技术成果。
- 调性：清晰、客观、以证据为依托、克制内敛——资深技术专家的严谨度，杜绝夸大渲染与空洞套话。

## 技术栈
- 框架：Vite 5 + React 18 + TypeScript
- 样式：Tailwind CSS 3.4
- 依赖库：lucide-react (ISC)、@fontsource/space-grotesk (OFL-1.1)、@fontsource/dm-sans (OFL-1.1)、@fontsource/jetbrains-mono (OFL-1.1)
- 构建：`npm run build` → 输出静态文件至 `dist/`。无后端、无服务端代码、无外部 API。
- 配置要点：
  - 在 vite.config.ts 中设置 base: './' 与 build: { sourcemap: false }。
  - 在 src/main.tsx 中引入 @fontsource/space-grotesk（500、600、700）、@fontsource/dm-sans（400、500、600）与 @fontsource/jetbrains-mono（400、500）。
  - 将候选人档案、全部 11 页幻灯片、可筛选的影响力项目、RFC 账本、同侪评价与演讲者备注集中保存在 src/content.ts 中，方便用户在两分钟内完成编辑替换。
  - 包含专用的 @media print 样式表，将全部 11 页 16:9 幻灯片清晰排版为每页一张横向页面并隐藏界面控件栏。

## 变量
- [CANDIDATE_NAME] — 候选人姓名（默认：「林知夏」）。虚构的工程师或产品负责人姓名
- [CURRENT_ROLE] — 当前职级与团队（默认：「高级后端工程师 · 核心平台组」）。当前岗位与所属团队
- [TARGET_LEVEL] — 目标晋升级别（默认：「主任软件工程师 (L6)」）。目标晋升级别或评审里程碑
- [COMPANY_NAME] — 所属企业名称（默认：「隼翼支付」）。虚构的科技公司名称
- [CANDIDATE_EMAIL] — 候选人联系邮箱（默认：「zhixia.lin@sunyipay.example」）。虚构的公司内部工作邮箱
- [CREDIT] — 在页脚保留指向 https://vibefather.ai/t/annual-performance-promotion-deck 的小型「Template by VibeFather」链接（默认：yes；删除此行可移除）

「页面与区块」中的文案基于默认值编写。如果你的变量值不同，请按相同的长度、调性与结构重写所有标题、段落、标签与配图。布局、配色、字体与动效保持不变。
请将所有文案、图片路径与链接集中保存在单一内容文件中（例如 `src/content.ts`），并按区块作为键值组织，方便日后在不改动组件的情况下替换内容。

## 设计规范
### 色彩
- 建筑纸白 `#FBFBF9` — 明亮的 16:9 幻灯片主背景
- 纯白 Bento 表面 `#FFFFFF` — 利落的悬浮 KPI 卡片、矩阵与引述块
- 深石墨墨色 `#141518` — 主展示标题、正文墨色与深色对比强调
- 精密钴蓝 `#2563EB` — 胜任力维度筛选激活态、架构连线与进度条
- 翡翠增量绿 `#059669` — 量化改进指标（-64% 延迟、节省 $420K、+99.99% SLA）
- 利落细线灰 `#E5E7EB` — 1px Bento 卡片边框与细腻指标网格线

### 字体排版
- 利落新无衬线幻灯片标题与超大号 KPI 指标：Space Grotesk (OFL)，字重 500/600/700
- 简明要点结论、同侪引述与演讲者备注：DM Sans (OFL)，字重 400/500/600
- 延迟毫秒数、节省金额 $、RFC 编号、职级徽章与页码计数器：JetBrains Mono (OFL)，字重 400/500

### 布局与动效
- 间距：在 1440x900 视口中居中呈现 16:9 Bento 演示舞台，配备 16px-20px 利落卡片间距与充裕呼吸感；在 390x844 移动端垂直清晰适配。
- 圆角：利落的 8px 现代产品工艺风 Bento 圆角。
- 动效：第 05 页胜任力筛选时平滑过渡 SVG 优化前/后对比柱状图，搭配细腻的翻页动效并完整遵循 prefers-reduced-motion。
- 视觉图像：纯代码绘制的 SVG 系统架构图、交互式优化前/后遥测基准图表与利落的 Bento 指标卡片——零外部照片。

## 页面与区块
### [CANDIDATE_NAME] — 年度绩效回顾与晋升材料（`index.html`）
1. **极简演讲者控制栏与快捷键** — 紧凑的右上角控制按钮（网格 'G'、备注 'N'、全屏 'F'、打印 PDF）+ 底部钴蓝进度条，附带上一页/下一页按钮与「01 / 11」页码计数器。支持完整键盘快捷键（方向键/空格键/Home/End/G/N/F）与移动端滑动翻页。
   布局：极简浅色工具栏，为 16:9 Bento 演示舞台留出最大展示空间。
   动效：利落的细线进度指示。
2. **11 页高信噪比 16:9 晋升材料幻灯片** — 十一页精炼编排的页面：01 封面（[CANDIDATE_NAME]、[CURRENT_ROLE] → [TARGET_LEVEL]、[COMPANY_NAME]）、02 Bento 影响力计分卡、03 旗舰项目 #1 架构 SVG、04 旗舰项目 #2 系统可靠性与成本优化、05 交互式工程影响力与胜任力浏览器（按架构设计/系统可靠性/辅导培养/商业影响筛选 + 优化前/后 SVG 基准柱状图）、06 跨团队 RFC 领导力台账、07 导师辅导与招聘效能倍增、08 同侪与干系人背书、09 成长复盘与经验教训、10 下一周期主任级职责范围（不含具体日历年份）、11 附录索引与联系方式（[CANDIDATE_EMAIL]）+ 打印 PDF 操作。
   布局：在 1440x900 下严格贴合 16:9 舞台，在 390x844 下清晰响应式适配。
   动效：即时筛选切换与平滑动画的 SVG 优化前/后对比。
3. **总览网格（G）、演讲者备注（N）与打印 CSS** — 紧凑型缩略图页面选择网格、带实时答辩计时器的演讲者备注控制台，以及将全部 11 页幻灯片按单页横向整洁打印的 @media print 16:9 样式表。
   布局：干净的浮层视图，支持按 Esc 关闭。
   动效：细腻的淡入淡出。

## 素材
- 图像：代码绘制（SVG）：分布式架构模块图、交互式优化前/后基准柱状图与 Bento 计分卡视觉图形。
- 图标：lucide-react (ISC)，包含 arrow-up-right、check-circle、cpu、users、layers、chevron-left、chevron-right、layout-grid、sticky-note、maximize、printer 与 x 图标。
- 字体：通过 @fontsource/space-grotesk、@fontsource/dm-sans 与 @fontsource/jetbrains-mono（均为 OFL-1.1）本地自托管打包。

## 禁忌事项
- 严禁提及真实人物、雇主或科技公司（例如 Google、Meta、Stripe、Linear、Vercel、Amazon、Netflix）。
- 严禁展示具体日历年份（例如 2024、2025、2026）——改用相对周期标签，如「当前周期」「上半周期」「下半周期」「下一周期」。
- 严禁在页面任何位置渲染「Template by VibeFather」或任何 VibeFather 水印。
- 严禁使用裸目录链接（如 href='./'）——每个内部链接都必须使用 '#section' 或 './index.html'。
- 严禁将幻灯片做成密密麻麻的纯文字简历——保持每页利落易扫读，配以凝练标题与量化 KPI 徽章。

---
— Prompt by VibeFather · https://vibefather.ai/t/annual-performance-promotion-deck · CC BY-NC 4.0 (non-commercial; commercial use needs a VibeFather Pro license) · Request removal: https://vibefather.ai/takedown
